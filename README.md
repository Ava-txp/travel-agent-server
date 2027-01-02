# travel-server

基于 **Express + TypeScript + LangChain** 的旅行推荐后端。对接兼容 OpenAI 协议的大模型（默认硅基流动），使用 **SQLite** 持久化用户、会话、行程与上传图片，并为前端提供行程规划、流式 AI 对话与多模态场景识别能力。

## 功能概览

- **行程推荐**：按城市、预算、天数生成规划并落库，支持「规划记录」查询
- **流式 AI 对话**：TravelAgent + 工具调用 + 本地 RAG 知识库，SSE 流式返回
- **多模态场景**：识景点指示牌、门票/行程单、菜单（Vision 分类与抽取）
- **账号体系**：手机号 / 邮箱注册登录，JWT 鉴权；匿名 `X-Client-Id` 数据可在登录后合并
- **会话管理**：对话创建、重命名、置顶、删除与详情查询
- **图片上传**：JPEG / PNG / WebP，单文件最大 5MB

## 技术栈

| 类别 | 选型 |
|------|------|
| 运行时 | Node.js、Express、TypeScript |
| AI | LangChain、`@langchain/openai`（SiliconFlow 等） |
| 存储 | better-sqlite3 |
| 认证 | JWT、bcryptjs |
| 上传 | multer、image-size |

## 目录结构

```
src/
  agent/         # TravelAgent、工具、场景识别、系统提示词
  db/            # SQLite：用户 / 会话 / 规划 / 上传
  rag/           # 本地知识库检索
  routes/        # auth、travel、recommend（流式规划）
  service/       # 业务编排、LLM、recommendStream
  middleware/    # JWT 鉴权、统一 errorHandler
  utils/         # SSE、上下文窗口、plan JSON 解析、LLM 错误
  index.ts       # 入口
data/
  knowledge/     # RAG 文档（按城市 Markdown）
  uploads/       # 上传图片文件（运行时）
  chat.db        # 用户 / 会话 / 消息 / 上传元数据（WAL）
  plans.db       # 行程规划记录（WAL）
evals/           # Agent 评测用例
scripts/         # 评测脚本
Dockerfile       # 多阶段构建；entrypoint 首次 seed 知识库
```

持久化约定（对照 `src/db/*`）：`chat.db` 由 `userStore` / `chatStore` / `uploadStore` 共用；`plans.db` 独立；均开启 `journal_mode=WAL` 与 `foreign_keys=ON`。Docker 把 `/app/data` 挂卷即可一并持久化库与上传。

**路径解析自 `process.cwd()`**：`chat.db` / `plans.db` / `data/uploads` / `data/knowledge`、评测 JSON，以及 `dotenv` 读取的 `.env`（`import "dotenv/config"`），均相对**进程当前工作目录**，不是包目录或 `__dirname`。须在仓库根（或镜像 `WORKDIR /app`）启动。从其它 cwd 跑时：若环境里也没有模型变量，会在 import `TravelService` 时因缺 `MODEL_PROVIDER` 直接退出；即便手动 export 了模型变量，仍会新建空库、读不到知识库。Docker 用 `--env-file` / Compose `env_file` 注入时不依赖镜像内 `.env`。

**连接与部署**：`userStore` / `chatStore` / `uploadStore` 各自 `new Database(chat.db)`（三句柄同库），`planStore` 另开 `plans.db`。WAL 下**单 Node 进程**并发读写没问题；不要多副本 / 多进程挂同一 data 卷一起写，否则易锁冲突或损坏。

**轻量迁移**：无独立 migration 工具。`chatStore` 启动时用 `PRAGMA table_info` 检测缺列并 `ALTER TABLE` 补齐（`conversations.pinned` / `user_id`，`messages.attachments_json` / `scene_hint`）。旧 volume 升级只需拉新镜像并启动进程。

**WAL 备份注意**：运行中还会出现同目录 sidecar `*.db-wal` / `*.db-shm`。只拷贝主 `.db` 可能丢未 checkpoint 的写入。安全做法：停进程后拷贝整组文件，或先对连接执行 `PRAGMA wal_checkpoint(TRUNCATE)` 再备份主库。

## 流程图

### 系统架构

```mermaid
flowchart TB
  Client[前端 / H5] -->|HTTP / SSE| API[Express API]

  API --> Auth["/api/auth<br/>注册 · 登录 · JWT"]
  API --> Travel["/api/travel<br/>推荐 · 对话 · 会话 · 规划 · 上传"]

  Auth --> UserDB[(userStore)]
  Travel --> ChatDB[(chatStore)]
  Travel --> PlanDB[(planStore)]
  Travel --> UploadDB[(uploadStore)]
  Travel --> Service[travelService]

  Service --> Agent[TravelAgent]
  Agent --> LLM[主模型 / Vision 模型]
  Agent --> Tools[工具层]
  Agent --> RAG[knowledgeBase]
  Tools --> ExtAPI[天气 · 地理编码等外网 API]
  RAG --> Knowledge[(data/knowledge)]
  UploadDB --> Files[(data/uploads)]
```

### 流式对话 `/api/travel/chat`

```mermaid
flowchart TD
  A[收到 chat 请求] --> B{校验 X-Client-Id<br/>message / attachments}
  B -->|无效| E400[400/404]
  B -->|有效| C[解析定位 · 附件 · sceneHint]
  C --> D[加载或创建会话]
  D --> F[写入用户消息]
  F --> G[组装历史 / 图片 data URL]
  G --> H[SSE 流式响应开始]
  H --> I[TravelAgent.chat]

  I --> J{有定位且无城市?}
  J -->|是| K[逆地理编码]
  J -->|否| L
  K --> L{有图片?}

  L -->|是| M{ENABLE_SCENE_PIPELINE?}
  M -->|是| N[Vision 场景分类 + 抽取]
  M -->|否| O[注入 sceneHint 大纲]
  N --> P[RAG 检索]
  O --> P
  L -->|否| P

  P --> Q{有图且走 Vision 直答?}
  Q -->|是| R[Vision 模型流式回答]
  Q -->|否| S[主模型 + bindTools]

  S --> T{需要调用工具?}
  T -->|是| U[执行工具 · 写回消息]
  U --> V{未达最大轮次?}
  V -->|是| S
  V -->|否| W[流式输出最终回答]
  T -->|否| W
  R --> X[落库助手消息]
  W --> X
  X --> Y[SSE end + conversationId]
```

### 登录合并匿名数据

```mermaid
flowchart LR
  A[匿名使用<br/>X-Client-Id] --> B[(会话 / 规划<br/>挂在 clientId)]
  C[注册或登录<br/>附带 clientId] --> E[merge 匿名会话与规划<br/>归属到 userId]
  B --> E
  E --> D[签发 JWT]
  D --> F[后续请求<br/>Bearer + X-Client-Id]
```

顺序与代码一致（`issueAuthResponse`）：**先 merge，再 `signAccessToken`**。缺 `JWT_SECRET` 时签名抛错 → 500，但注册路径上 `createUser` 与（若带了 `clientId`）匿名合并**已经落库**——重试同账号会 409；同设备再看匿名切片会像「会话/规划丢了」。登录路径同理：校验通过后也会先 merge 再签名。

合并范围仅限 **会话**（`mergeAnonymousConversations`）与 **规划**（`mergeAnonymousPlans`）。上传附件不合并：匿名期 `user_id IS NULL` 的图片登录后仍属匿名 owner，续聊引用旧 `attachments[].id` 会 `Invalid attachment`，需重新上传。

## 快速开始

### 1. 环境要求

- Node.js **22.14+**（本地）。`better-sqlite3@13` 需要 Node-API 10：Node 18/20 以及 22.0–22.13 在首次 `new Database()`（store import）时会直接段错误（exit 139），没有 JS 堆栈。`@langchain/*` 亦要求 Node 20+
- Docker 当前 Dockerfile 仍是 `node:20-bookworm-slim`，与锁文件中的 `better-sqlite3@13.0.3` **不兼容**；在改镜像前不要按 Node 20 部署
- npm
- 启动前须配齐 `MODEL_PROVIDER` 与 `${PROVIDER}_API_KEY` / `_BASE_URL` / `_MODEL`：`travelService` 在 **import 时** `new TravelService()`，缺项会抛错，进程到不了 `listen`。本地变量默认来自 **cwd 下的 `.env`**

### 2. 安装与配置

```bash
cp .env.example .env
npm install
```

在 `.env` 中至少配置：

| 变量 | 说明 |
|------|------|
| `PORT` | 服务端口；`Number(process.env.PORT) \|\| 5000`。非数字 / `"0"` → 静默回落 `5000`；`5000.5` / 负数等非法端口会在 `app.listen` 抛 `ERR_SOCKET_BAD_PORT`。`HEALTHCHECK` 独立读 `PORT\|\|5000`，坏值可能让探针与真实监听脱节 |
| `MODEL_PROVIDER` | 模型提供方前缀，如 `SILICONFLOW`。**原样**拼 `${PROVIDER}_API_KEY` / `_BASE_URL` / `_MODEL`：无 `trim`、不折叠大小写；`siliconflow` / `SILICONFLOW `（尾空格）会查错键并在 import 时抛 `Missing LLM config for provider: …`（对比 `JWT_SECRET` 会 trim） |
| `SILICONFLOW_API_KEY` | API Key（**也不 trim**；见下方） |
| `SILICONFLOW_BASE_URL` | 兼容 OpenAI 的 Base URL（不 trim） |
| `SILICONFLOW_MODEL` | 主对话模型（不 trim） |
| `SILICONFLOW_VISION_MODEL` | 多模态 / Vision 模型（需支持视觉；见下方解析顺序；不 trim） |
| `JWT_SECRET` | JWT 签名密钥（未设置时 auth 路由不可用） |
| `JWT_EXPIRES_IN` | Token 有效期，默认 `7d`。**必须带单位**（`s`/`m`/`h`/`d`）；写成 `7` 会被 `jsonwebtoken`/`ms` 当成 **7 毫秒**，签发后立刻过期 |

Vision 模型解析顺序（`initVisionLLM`）：`${MODEL_PROVIDER}_VISION_MODEL` → 通用 `VISION_MODEL` → 回退 `${MODEL_PROVIDER}_MODEL`（未配 VL 时与主模型相同，有图对话会退化）。

**`${PROVIDER}_API_KEY` / `_BASE_URL` / `_MODEL` / `*_VISION_MODEL` / `VISION_MODEL` 都不 trim**：缺键或空串会在 import 时抛错；但 `"   "` 在 JS 为真值，**能通过** `if (!apiKey \|\| !baseURL \|\| !model)`，进程起来、heartbeat 仍可 200，随后 LLM 调用才失败。空白 `*_VISION_MODEL` 还会挡住回退到 `VISION_MODEL` / 主模型（`\|\|` 链把空格当已配置）。配完 `.env` 先看对话/规划是否真能出字，勿只信探活。

可选：

- `FORCE_TEXT_CHAT_WITH_IMAGES=1`：有图时强制走主模型**纯文本**路径——`HumanMessage` 只有文字，**不把 `imageDataUrls` 交给主模型**（像素只可能经场景管线进文字上下文；默认则把原图交给 Vision 流式直答，不绑工具）。判定为 **`=== "1"`**（与 `EVAL_DRY_TOOLS` 同形）；写成 `true` / `yes` / `1 ` 等会**静默保持默认**（仍走 Vision 直答）
- `ENABLE_SCENE_PIPELINE=1`：有图时先跑 Vision「分类 + 抽取」；默认关闭，直接把原图交给 Vision 模型回答。同样 **`=== "1"`** 才开启；其它真值写法无效
- `NOMINATIM_USER_AGENT`：Nominatim 回退请求的 User-Agent（默认 `travel-recommend-h5/1.0`）
- `VISION_MODEL`：跨 provider 的 Vision 模型名（仅当未设 `${PROVIDER}_VISION_MODEL` 时生效）

### 3. 启动

```bash
npm run dev          # 开发：tsx watch
npm run build        # 编译到 dist/
npm start            # 生产：node dist/index.js
```

默认地址：`http://localhost:5000`

### 4. 评测

```bash
npm run eval                         # package.json 固定 EVAL_DRY_TOOLS=1：工具打桩，无需外网天气/地理 API
EVAL_DRY_TOOLS=0 npx tsx scripts/run-eval.ts   # 真实调用工具（需外网）
```

- 用例：`evals/travel-agent.eval.json`
- 脚本：`scripts/run-eval.ts` → 调 `travelService.chat`，汇总 pass/fail；任一例失败则 `exitCode=1`
- 仍需要可用的主模型配置（`.env` 中 `MODEL_PROVIDER` / API Key 等）
- `EVAL_DRY_TOOLS`：脚本内 `!== "0"` 即打桩。**`npm run eval` 在脚本串里写死了 `EVAL_DRY_TOOLS=1`**，会覆盖外层 `EVAL_DRY_TOOLS=0 npm run eval`；要打真实工具请直接跑 `EVAL_DRY_TOOLS=0 npx tsx scripts/run-eval.ts`
- **勿写入服务进程 `.env`**：`TravelAgent` 在路由未传 `dryTools` 时默认读 `process.env.EVAL_DRY_TOOLS === "1"`，会把线上/本地 `/chat` 的天气与地理工具打成桩；评测只在 eval 命令里设该变量即可
- **勿在生产镜像里跑评测**：Dockerfile 只拷 `src` + `data/knowledge`；运行时无 `evals/`、`scripts/`，且 `npm prune --omit=dev` 去掉 `tsx`。在仓库根、带 `.env` 的开发环境执行；知识库 seed 与评测用例是两条路径

用例字段（`EvalCase`）：

| 字段 | 含义 |
|------|------|
| `id` / `query` | 用例名与用户问题 |
| `expectTools` | 必须全部出现在 `toolTrace`；`[]` 表示期望尽量无工具（软约束，除非另有 `forbidTools`） |
| `expectToolsAny` | 至少命中其一 |
| `acceptRagWithoutTools` | 与 `expectToolsAny` 联用：RAG 已命中时可豁免「必须调工具」 |
| `forbidTools` | 出现即失败 |
| `expectKeywordsAny` | 回答文本至少命中一个关键词 |
| `requireRag` | 为 `true` 时 `retrieveKnowledge(query, topK=3)` 必须有命中 |

## 数据归属（Owner）

旅行域多数 REST / 上传 / 对话接口经 `optionalAuth` + `resolveOwner`（`src/routes/travel.ts`）：

| 请求头 | 作用 |
|--------|------|
| `X-Client-Id`（必填） | 匿名设备标识；缺则 400 |
| `Authorization: Bearer`（可选） | 合法 JWT 时 `userId` 写入 owner |

查询规则（`chatStore` / `planStore` / `uploadStore`）：**有 `userId` 按用户查；否则按 `clientId` 且 `(user_id IS NULL OR user_id = '')`**。当前写入用 `NULL`；空字符串是兼容旧行。手工查库不要只写 `IS NULL`。登录/注册若 body 带 `clientId`，会把该匿名会话与规划 `UPDATE` 到正式 `user_id`（返回 `mergedConversations` / `mergedPlans`）。

**`X-Client-Id` / 登录 `clientId` 是能力，不是证明**：任意非空字符串即可当 owner 键；服务端**不**校验该值是否来自本机、是否与历史请求一致。登录/注册 body 的 `clientId` 合并也**不**对照请求头 `X-Client-Id`、不要求证明曾持有该匿名身份——知道对方匿名 id 就能把其会话/规划 merge 到自己账号。上传 UUID 不透明可防随便猜文件；`clientId` 本身无此类不透明性，勿把它当密钥。

**过期 / 错误 Bearer 的切片后果**：旅行域 `optionalAuth` 对无效 Token **不 401**，`resolveOwner.userId` 变为 `null`，同一 `X-Client-Id` 也会改查「匿名切片」（`user_id IS NULL OR ''`）。登录合并后的会话/规划/上传会**看起来像空列表**；新写入则落成匿名行。密钥轮换或 Token 过期时若前端未清会话，易误判为「数据丢了」——先核 `/api/auth/me` 是否仍 200。**对已打开的登录会话发 `/chat`**：带过期 Bearer + 登录态 `conversationId` 时，匿名切片里找不到该会话 → **HTTP 404 `Conversation not found`**（发生在开 SSE 之前；前端 SSE 路径通常**不会**因此清 Token）。同一切片错位也会让登录态附件 id 变成 `Invalid attachment`。

**缺 `Bearer ` 前缀 ≠ 过期 Token**：`readBearer` 只认 `Authorization: Bearer <jwt>`（大小写不敏感）。写成 `Authorization: <jwt>` 等于没带 Token——`/me` 为 **401 `Unauthorized`**（不是 `Invalid or expired token`）；旅行域不 401，按匿名切片读写。可用 `/me` 文案区分「没加 Bearer」和「Token 无效」。

例外：`POST /recommend` 不强制 `X-Client-Id`；有则落库并在 `done` 带 `id`，无则只流式返回不持久化。请求头经 `?.trim()` 后为空（缺头、或全空白）都当作「无 owner」——**不 400**，流式成功但 `done` 无 `id`。这与其它旅行 REST（`requireClientId` 对空白 trim 后 400）不对称。

### 鉴权中间件与 JWT

| 中间件 | 行为 |
|--------|------|
| `optionalAuth` | 有合法 Bearer 则挂 `req.user`；无效 / 缺省继续匿名（不 401）。**只** `verifyAccessToken`，**不**查库确认用户是否仍存在 |
| `requireAuth` | 缺 Token → `401 Unauthorized`；无效/过期 → `401 Invalid or expired token` |

JWT（`src/utils/jwt.ts`）：payload 为 `{ sub: userId, account }`；校验后挂到中间件的 `AuthUser` 仅 `{ id, account }`（无 nickname）。`JWT_EXPIRES_IN` 默认 `7d`，整串原样传给 `jwt.sign({ expiresIn })`——**无单位的纯数字按毫秒计**（`7` → ttl 0，`iat === exp`，随后 `jwt.verify` 立刻 `TokenExpiredError`）。表现：登录/注册仍 200 并返回 Token，但 `/me` 马上 401 `Invalid or expired token`，旅行域按匿名切片读写。未设 `JWT_SECRET` 时：`signAccessToken` **抛错**（登录/注册不可用）；`verifyAccessToken` 的 `catch` 吞掉 `getJwtSecret` 抛错后返回 `null`（表现为匿名或 `requireAuth` 401，而不是校验路径再抛一次）。旅行域走 `optionalAuth`；仅 `GET /api/auth/me` 强制 `requireAuth`。登录/注册/`/me` 响应里的 `user` 才是完整公开资料 `{ id, account, nickname, createdAt }`——勿把 JWT claims 与 API `user` 混为一谈。

应用层**没有**通用限流中间件：注册 / 登录 / 上传 / chat REST 不设 QPS 门槛；仅 `/recommend` 把上游 LLM **429** 映射为 SSE `RATE_LIMITED`（见下文）。需要防刷时靠网关 / 反代，勿以为业务代码已限流。

### 统一错误处理

`src/middleware/errorHandler.ts` 挂在全部路由之后：

| 来源 | 客户端看到 |
|------|------------|
| `throw new HttpError(status, message)` | `{ status:"error", message }`，HTTP = status |
| Express / 中间件可暴露 4xx（`expose === true`） | 同上，原样 message |
| 其它未捕获异常 | 打日志；`500` + `服务异常，请稍后重试` |
| 已开始写响应（如 SSE） | 无法改状态码，仅 `res.end()` 断开 |

异步 handler 须包 `asyncHandler`，否则 Express 4 不会把 Promise reject 交给错误中间件。业务可预期错误优先在路由内直接 `res.status(4xx)`，与 `HttpError` 二选一即可。

**现状**：`/api/auth/*` 已包 `asyncHandler`；旅行域 `/chat`、`/location/reverse` 等是裸 `async`，靠路由内 `try/catch`。改 `/chat` 时注意：开 SSE 之前的 DB / 读附件逻辑若不包进 `try` 且抛错，会变成 unhandledRejection（请求挂起），不会进 `errorHandler`。

### 调试日志残留（运维）

生产日志里仍会见到下列 **`console.log` / `console.error`**（非结构化、默认全开）：

| 位置 | 内容 | 注意 |
|------|------|------|
| `routes/travel.ts` `/chat` | `message` + 用户原文、`conversationId`、`userId`、`location`、附件 id、`sceneHint` | **含用户输入 / 坐标**；排障有用，也有隐私与噪音风险 |
| 同上 abort 路径 | `client disconnected…` / `chat stopped early, partial response kept on client` | 文案写「client」，但非空助手文本仍可能已落库 |
| `contextWindow.ts` | 每轮 `[contextWindow] in≈…/… hist … kept=… dropped=… summarized=…` | 长对话高频；可对照 `done.usage` |
| `travelService` / `travelAgent` | `initLLM` / `initVisionLLM`、Vision 路径、`tool_call` 名与参数、abort partial 长度 | 启动与工具轮噪音；工具 args 可能含城市/坐标 |
| `errorHandler` | `unhandled error` + 堆栈 | 预期的兜底 |

上线若要降噪或脱敏，优先改 `/chat` 入口那条与 `[contextWindow]`；不要误当成「已关 debug」。

## API 一览

### 通用

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/` | 纯文本 `Hello World`（**不是**健康检查） |
| `GET` | `/api/heartbeat` | `{ status, timestamp }`（探活 / Docker `HEALTHCHECK`） |

### 认证 `/api/auth`

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/register` | 注册；body: `account`, `password`, 可选 `nickname` / `clientId` |
| `POST` | `/login` | 登录；可带 `clientId` 合并匿名数据 |
| `GET` | `/me` | 当前用户（需 Bearer Token） |
| `POST` | `/logout` | 登出（服务端无状态；客户端丢弃 Token 即可） |

约束：`account` 为大陆手机号（`1` + 10 位）或邮箱；邮箱存小写（`normalizeAccount` 会 **trim**）；密码 ≥ 6 位；**密码不做 trim**——首尾空格计入长度并原样进 `bcrypt.hashSync` / `compareSync`（注册带空格、登录不带 → 401 `账号或密码错误`，与「账号不存在」同文案）。另：**bcryptjs 只吃前 72 UTF-8 字节**——更长密码无 400，超长后缀被静默截断；前 72 字节相同的两串密码会互相通过 `compareSync`（中文按字节计，约 24 个汉字后即撞限）。可选 `clientId` **会 trim**：空白串等同未传，不 merge（与密码不 trim、账号会 trim 并列）。昵称可选、最长 20：超长 **静默** `trim().slice(0, 20)`（**不** 400；按 JS UTF-16 长度切，emoji 可能被劈开）；缺省按手机后四位或邮箱前缀生成。密码哈希为 **bcryptjs、`BCRYPT_ROUNDS = 10`**（`src/routes/auth.ts`）；未设 `JWT_SECRET` 时鉴权路由不可用。Body 解析支持 `application/json` 与 `application/x-www-form-urlencoded`（见 `src/index.ts`）；二者均走 Express/body-parser **默认 `limit: 100kb`**（未在代码里改大）。超限会抛 `PayloadTooLargeError`（HTTP **413**，`expose === true`），由 `errorHandler` 原样回 `{ status:"error", message }`；畸形 JSON 同理多为 **400**。大图上传不走 JSON body（multipart + multer），不受这 100kb 限制。

`POST /register` / `POST /login` 成功（`issueAuthResponse`，HTTP 200）：

```json
{
  "status": "ok",
  "data": {
    "token": "<jwt>",
    "user": { "id": "...", "account": "...", "nickname": "...", "createdAt": 0 },
    "mergedConversations": 0,
    "mergedPlans": 0
  }
}
```

有 `clientId` 时先 `mergeAnonymousConversations` / `mergeAnonymousPlans`，再签发 JWT；两计数字段为本次合并条数（无 `clientId` 则为 `0`）。**不合并 uploads**。`user` 不含密码哈希。

| 场景 | HTTP | `message` |
|------|------|-----------|
| 账号非法（注册） | 400 | `请输入有效的手机号或邮箱` |
| 密码 < 6（注册） | 400 | `密码至少 6 位` |
| 账号或密码格式不对（登录） | 400 | `账号或密码格式不正确` |
| 账号已存在 | 409 | `该账号已注册` |
| 账号不存在或密码错 | 401 | `账号或密码错误`（同一文案，防枚举） |
| `/me` 用户已删 | 401 | `用户不存在` |

`GET /me` 成功：`{ status: "ok", data: { id, account, nickname, createdAt } }`。`POST /logout`：`{ status: "ok" }`（`optionalAuth`，不强制登录）。

**`/me` 与旅行域对「已删用户」不一致**：`/me` 会 `getPublicUserById` 并在无行时 401；`optionalAuth` **不**做该库查——未过期 JWT 在用户行被手工删掉后，旅行 API 仍按 `req.user.id` 读写直到 Token 过期。排障「`/me` 说用户不存在，但对话/规划还在写」先核用户表与 JWT `sub`。

### 旅行 `/api/travel`

多数接口需要请求头 **`X-Client-Id`**。登录后可额外携带：

```http
Authorization: Bearer <token>
```

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/recommend` | **SSE** 行程规划（body: `city`, `budget`, `days`） |
| `POST` | `/chat` | **SSE** 流式对话（`message`、`conversationId`、`location`、`attachments`、`sceneHint`） |
| `GET` | `/conversations` | 会话列表 |
| `POST` | `/conversations` | 新建会话 |
| `GET` | `/conversations/:id` | 会话详情（含消息） |
| `PATCH` | `/conversations/:id` | 重命名 / 置顶 |
| `DELETE` | `/conversations/:id` | 删除会话 |
| `GET` | `/plans` | 规划记录列表 |
| `GET` | `/plans/:id` | 规划详情 |
| `DELETE` | `/plans/:id` | 删除规划 |
| `POST` | `/uploads/image` | 上传聊天图片（multipart field: `file`） |
| `GET` | `/uploads/files/:id` | 读取已上传图片 |
| `GET` | `/location/reverse` | 逆地理编码（query: `lat`, `lon`） |

#### 约束

| 接口 | 约束 |
|------|------|
| `/recommend` | 缺 `city`/`budget`/`days`（**含 falsy 数字 `0`**）→ **400 JSON**（尚未进 SSE）。**纯空白 `city: "   "` 是真值**，过门禁并开 SSE，`String(city)` **不 trim** 进提示词（不是 `Missing required fields`）。字符串 `"0"` 同理能过门禁，随后 `Number("0")===0` 再以 SSE `error` 返回天数/预算文案（与 JSON 数字 `0` 不是同一条错误路径）。通过门禁后 `Number(...)`：`days` 不在 1–30 或 `budget` &lt; 100 → **已开 SSE**（先发 `stage:generating`），再以 SSE `error` 返回文案（无 `code`）。**不做** `Number.isInteger` / `Math.floor`：`days: 3.5`（或 `"3.5"`）落在 1–30 内会开流，**请求侧** `Number(days)` 进提示词与范围校验；落库为 `Number(parsed.days) \|\| fallback.days`（**模型 JSON 天数优先**，请求值仅作回落——模型回 `3` 时库里是 `3`，不是请求的 `3.5`）。非数字真值（如 `"abc"`）变成 `NaN`，范围比较不成立，会继续进模型流 |
| `/chat` | `message` 仅当 **`typeof === "string"`** 才 `trim`；非字符串（`123` / 对象）当作 `""`（无附件 → 400；有附件 → 纯图回合）。`message` 与 `attachments` 至少其一；附件 **静默** `.slice(0, 3)`，**不去重**——`[idA,idA,idA,idB]` 会丢掉 `idB` 并重复读 `idA` 最多三次；缺 `id`、或 `type` 既非缺省也非 `"image"` 的项丢弃（不因此 400）；**缺 `type` 但有合法 `id` 会保留**；须属当前 owner；未知 `sceneHint` 静默忽略为 `null`；`location` **仅本轮**（不落库）；`lat`/`lon` **不做** [-90,90]/[-180,180] 校验（与 `/location/reverse` 不同） |
| `/uploads/image` | MIME 白名单是精确的 `image/jpeg` / `image/png` / `image/webp`（`file.mimetype` 小写后 `Set.has`；**不含** `image/jpg`）；单文件 ≤ 5MB；multipart field 名必须为 `file`；`files: 1`（一次一请求一图）。multer 在校验 `X-Client-Id` **之前**执行：字段名不是 `file`、或一次多个文件时，400 的 `message` 多为 multer 原文 `Unexpected field` / `Too many files`（不是 `Missing file field: file`）；缺头但文件本身非法时，也会先报 MIME/体积/字段错误 |
| `/uploads/files/:id` | **无鉴权**；靠 UUID 不透明；按库内 `mime` 设 `Content-Type`；`Cache-Control: public, max-age=31536000, immutable` |
| `/location/reverse` | query `lat`/`lon` 须为有限数字；纬度 ∈ [-90,90]，经度 ∈ [-180,180] |
| `/conversations` PATCH | body 至少含 `title`（string）或 `pinned`（boolean）之一 |

`POST /uploads/image` 成功：`{ status: "ok", data: { id, url, mime, width?, height? } }`，其中 `url` 形如 `/api/travel/uploads/files/<id>`。尺寸解析失败不阻断上传（宽高可缺）。实现为 **multer `memoryStorage`**：整文件先入内存再 `writeFileSync` 落盘——并发大图会抬高 RSS。`GET /uploads/files/:id`：**仅库内无行**时 → 404 JSON `File not found`；有行但磁盘文件缺失时走 `sendFile` → `errorHandler`，多为 **500** `服务异常，请稍后重试`（勿只按 404 查孤儿文件）。聊天引用附件时只传 `{ id, type: "image" }`，由 `getOwnedUpload` 校验归属——**读文件接口本身不校验 owner**。

**无删除上传 API**：`uploadStore` 只有写入/按 id 读取；删会话仅 `DELETE conversations`（消息 `ON DELETE CASCADE`），**不会**删 `uploads` 行或 `data/uploads/*` 文件。磁盘与表会随使用增长，需运维侧按策略清理孤儿文件（或自行补删除接口）。

#### 会话列表与 PATCH

`GET /conversations` 返回当前 owner 的摘要列表，SQL 排序：`pinned DESC, updated_at DESC`。每项含：

| 字段 | 说明 |
|------|------|
| `id` / `title` / `pinned` | 会话标识、标题、是否置顶 |
| `updatedAt` | 毫秒时间戳 |
| `preview` | 最近一条消息：非空文本，否则有附件显示 `[图片]`，否则 `""`；**不截断**（标题有上限，preview 没有）——长回复会让列表 JSON 很大 |

`PATCH /conversations/:id`（`src/routes/travel.ts` + `chatStore`）：

| 字段 | 类型 | 行为 |
|------|------|------|
| `title` | string | trim + 压缩空白；空串 → 400 `Title cannot be empty`；超长时 `slice(0, 40) + "…"`（落库最长 **41** 字符）；**不更新** `updated_at` |
| `pinned` | boolean | `true`/`false` 写入 `pinned` 列（1/0）；**不更新** `updated_at` |

两者都缺 → 400 `Nothing to update`；会话不存在 → 404。成功响应：

```json
{ "status": "ok", "data": { "id": "...", "title": "...", "pinned": true, "updatedAt": 0 } }
```

说明：首轮自动生成标题走 `truncateTitle` 默认上限 **20** 字；手动重命名上限参数为 **40**（超长落库为 40 字 + `…`）。`POST /conversations` 默认标题为「新对话」，响应不含 `pinned`（恒为未置顶）。

`GET /conversations/:id` 详情（`ConversationDetail`）含 `id` / `title` / `createdAt` / `updatedAt` / `messages[]`（`attachments?` / `sceneHint?`），**不含 `pinned`**。`listMessages` **无 `LIMIT`**——整段历史原样返回；`/chat` 的 40 条 / token 窗口只约束送进 LLM 的上下文，**不**裁剪该 REST 载荷（叠加已文档化的未截断 `preview`，长会话列表/详情 JSON 会很大）。

`DELETE /conversations/:id` 成功：`{ status: "ok" }`。消息表对会话外键 **`ON DELETE CASCADE`**，删会话即清其消息。

**首轮标题时序**（`routes/travel.ts` + `summarizeTitle`）：

**「首轮」= 该会话尚无消息**（`listMessages(...).length === 0`），不是「本次 `/chat` 新建的会话」。`POST /conversations` 得到的空会话，即使用户已 `PATCH` 成自定义标题，第一次 `/chat` 仍会立刻 `touchConversation(..., fallbackTitle)` 覆盖；摘要失败时也不会恢复改名前的标题。要保留空会话上的手动标题，需等首条消息落库后再 `PATCH`，或接受首轮会被重写。

1. 即时兜底：有文本 → `truncateTitle(text)`（≤20）；纯图 → `sceneHintTitle(sceneHint)`（`spot_sign`→「景点路牌识别」、`ticket_itinerary`→「门票行程识别」、`food_menu`→「菜单推荐」、其它→「图片咨询」）
2. 写入用户消息后，若有文本则 **fire-and-forget** 调 `travelService.summarizeTitle`（非流式、不阻塞 SSE）；成功再用 `truncateTitle(summary)` 覆盖
3. 摘要失败 / 空结果：保留步骤 1 标题；提示词要求「只输出标题、≤20 字、体现目的地/天数/诉求」
4. **无条件覆盖**：摘要成功时直接 `touchConversation(..., truncateTitle(summary))`，**不检查**期间是否已 `PATCH` 重命名——首轮对话进行中手动改名，仍可能被摘要结果盖掉

#### 逆地理编码 `GET /location/reverse`

实现：`reverseGeocode`（`src/agent/tools.ts`）。需 `X-Client-Id`。

成功 `200`：

```json
{
  "status": "ok",
  "data": {
    "lat": 39.9042,
    "lon": 116.4074,
    "city": "北京",
    "displayName": "..."
  }
}
```

| 步骤 | 说明 |
|------|------|
| 主路径 | BigDataCloud `reverse-geocode-client`，仅 `latitude` / `longitude` / `localityLanguage=zh`——**无 API Key、无相关 env**（client 端点）；502 多半是出站/配额/上游，不是缺本地密钥 |
| 回退 | Nominatim `/reverse`（`zoom=10`，User-Agent 见 `NOMINATIM_USER_AGENT`） |
| 城市归一 | 去掉「市/地区/特别行政区」后缀；若干繁体字转简体；空则 `"当前位置"` |
| 超时 | 外网请求统一 `8000ms`（`FETCH_TIMEOUT_MS`） |
| dryTools | **本路由不传** `dryTools`，始终打外网。桩数据仅在 TravelAgent / eval 传入 `dryTools` 时生效（见「Agent 与工具」） |

错误：

| HTTP | 条件 |
|------|------|
| 400 | 缺/非法 `lat`/`lon`，或越界 |
| 502 | 主路径与 Nominatim 均失败；`message` 多为主路径错误文案 |

国内常见：Nominatim 超时或不可达——属预期，主路径应优先成功；两者都失败时前端应降级为仅用经纬度。

#### 对话请求体 `location`（`POST /chat`）

可选字段；仅当 `lat`/`lon` 均为有限 JSON **`number`**（`typeof === "number"` 且 `Number.isFinite`）时生效，否则**整段丢弃 `location`（含已填的 `city`）且不报错**。实现：`routes/travel.ts` → `TravelAgent`。

| 字段 | 类型 | 说明 |
|------|------|------|
| `lat` / `lon` | number | 必填（否则丢弃整段 `location`）；**不做**纬度/经度范围校验 |
| `accuracy` | number? | 浏览器精度（米）；仅 `typeof === "number"` 时保留（**含 `NaN` / `Infinity`**；与 lat/lon 的 `Number.isFinite` 不同） |
| `city` / `displayName` | string? | 非空 trim 后注入；可由前端逆地理预填 |

**本轮作用域、不落库**：`conversations` / `messages` 表无 lat/lon/city 列；历史进 LLM 时只映射 `role` + `content`（有附件时空文映射为「`[用户上传了图片]`」）。下一轮「附近天气」若客户端不重传 `location`，服务端按**无定位**对话（可能追问城市），不会从 DB 回放上轮坐标。

**与逆地理不对称**：

| 点 | `/location/reverse` | `/chat` `location` |
|----|---------------------|-------------------|
| 数字解析 | query `Number(lat/lon)`，字符串 `"39.9"` 可成功 | 必须 JSON **`number`**；字符串整段丢弃 |
| 范围 | 越界 → 400 `lat/lon out of range` | **不校验**；`lat: 999` 等有限数字仍进 system prompt，并可能触发软逆地理 / 天气工具 |

表单 / urlencoded / 把 GPS 当字符串塞进 JSON 时，易出现「反查正常、对话无定位」。

服务端软失败路径（`travelAgent.ts`）：若只有坐标、没有 `city`，会再调一次 `reverseGeocode`；失败只 `console.warn`，仍用裸坐标继续对话（天气工具等可凭 lat/lon 工作）。前端反查失败同理——可只传坐标。

#### 规划记录 REST

落库：`recommendStream.persistPlan` 在 SSE `done` 且有 owner（`X-Client-Id`）时调用 `planStore.createPlan`；失败只打日志，流式结果仍返回（可能无 `id`）。

| 方法 | 路径 | 成功形状 |
|------|------|----------|
| `GET` | `/plans` | `{ status:"ok", data: PlanSummary[] }`，按 `updated_at DESC` |
| `GET` | `/plans/:id` | `{ status:"ok", data: PlanDetail }`；无权限/不存在 → 404 `Plan not found` |
| `DELETE` | `/plans/:id` | `{ status: "ok" }`（无 `data`，与删会话一致）；未删到 → 404 |

`PlanSummary`（`planStore.ts`）：

| 字段 | 说明 |
|------|------|
| `id` | UUID |
| `city` / `days` / `totalBudget` | 创建时写入；城市空串归一为「未知城市」 |
| `title` | 派生：`{city}行程规划 · {days}天`（非独立列） |
| `createdAt` / `updatedAt` | 毫秒时间戳 |

`PlanDetail` = `PlanSummary` + `plan`（`content` JSON 解析后的完整规划对象；解析失败则为 `{}`）。归属规则与会话相同：有 `userId` 按用户，否则 `client_id` 且 `(user_id IS NULL OR user_id = '')`。

#### SSE 约定

两条流式接口均由 `createStreamResponse`（`src/utils/streamUtils.ts`）初始化，每条事件一行 `data: <json>\n\n`。响应头：

| Header | 值 | 作用 |
|--------|-----|------|
| `Content-Type` | `text/event-stream; charset=utf-8` | SSE |
| `Cache-Control` | `no-cache, no-transform` | 禁缓存 / 防中间层改写 |
| `Connection` | `keep-alive` | 长连接 |
| `X-Accel-Buffering` | `no` | 关 nginx 等反代缓冲，保证实时推送 |

另会尽量 `flushHeaders()`，并在每次 `write` 后调用 `res.flush()`（若存在）。**当前未挂 compression 等缓冲中间件**，该调用是防御性的；真正防缓冲靠上面的响应头与反代配置。客户端已断开（`writableEnded` / `destroyed` / 非 `writable`）时不再写入。

**`/chat` 首包时机（易误判为挂起）**：与 `/recommend` 不同——

1. **开 SSE 之前的读盘（有图）**：在落库与 `prepareChatContext` 之前，路由已对最多 3 张附件 `readUploadAsDataUrl`（`readFileSync` + base64，单张 ≤5MB）。大图会堵住事件循环、拉长首字节，并把约数 MB 的 base64 留给随后的 Vision；排查「带图一直转圈」时不要只看摘要 LLM / 逆地理。
2. **开 SSE 之前的落库**：随后 `createConversation`（若新会话）并 `addMessage` 写入**用户消息**；首条用户消息还会 `void summarizeTitle(...)` 异步改标题。客户端若在摘要阶段就断开，**用户回合（乃至空会话）仍可能已落库**，标题摘要也可能继续跑完。
3. **开 SSE 之前的阻塞**：再 `await prepareChatContext`（默认可触发 `summarizeHistory` 一次非流式 LLM）。长对话且有滑出消息时，**HTTP 响应头都还没发**，客户端/反代可能一直等首字节；此阶段也尚未挂 `AbortController` / `res.on("close")`，断开**不会**取消摘要调用。主模型 / Vision **未配置** `timeout` / `maxRetries`（跟 LangChain/SDK 默认）；`summarizeHistory` 亦无业务超时——上游卡住时客户端会一直等首包（可临时 `CONTEXT_ENABLE_SUMMARY=0`）。工具 HTTP 才有 8s 上限，不要用那个数字去套 LLM。
4. **开 SSE 之后才挂断连监听**：`createStreamResponse` 与 `res.on("close") → AbortController.abort()` 都在上述读盘 / 落库 / `prepareChatContext` **之后**。若客户端在该窗口内已断开，`close` 往往已经触发过，晚挂的监听**不会再火**；随后仍可能跑完整段 LLM，非空助手回复仍可能 `addMessage`。断连取消 LLM **仅在 SSE 已开、监听已挂上之后**成立；勿把「任意时刻断开都会 abort」当成事实。对比：`/recommend` 一进流就挂 `close`（但仍在首个 `stage` 之后）。
5. **开 SSE 之后、首个 `chunk` 之前**：`TravelAgent.chat` 仍可能同步做逆地理（无 `city` 时，超时上限 8s）与可选 Vision 场景管线（`ENABLE_SCENE_PIPELINE=1`），期间**不写任何 SSE 事件**。软逆地理调用 **不传** `AbortSignal`（仅工具内 8s fetch 超时）；客户端断开后场景管线与后续 LLM 流会尊重 `signal` 并 abort，但这次逆地理仍可能再跑满约 8s。
6. **无心跳**：`/recommend` 一进流就发 `stage:generating` 并约每 3s 续发；`/chat` 只有 `chunk` / `done` / `error`，静默等待属预期。排查「对话一直转圈」时先看是否在读图 / 摘要 / 逆地理/管线，再查模型流。

**无 `TIMEOUT` SSE `code`**：`llmErrors.isTimeoutError` 已实现（识别 408/504 与 timeout 文案），但 **chat / recommend 路由均未调用**；超时通常表现为客户端 abort、外网工具抛错原文，或归入通用 `error.message` / `RATE_LIMITED`，不要期待 `code: "TIMEOUT"`。

**`/chat` 中止语义**（SSE 已开且 `close` 监听已挂上时）：客户端断开后 abort LLM；若已有非空助手文本，仍可能 `addMessage` 落库部分回复；响应直接 `end`，**不再发 `done` / `error`**。前端应保留已展示 partial，勿当成协议错误。若断开发生在开 SSE 之前，见上条第 4 点——可能既不 abort，又仍落库完整助手回合。

**隐式新建会话的 `conversationId` 只在成功 `done`**：请求未带 `conversationId` 时，开 SSE 前就会 `createConversation` + 写入用户消息；但响应里的新 id **只**出现在成功 `stream.end({ conversationId, ... })`。abort（`res.end()` 无事件）、SSE `error`、或开 SSE 前断开都**不会**回传该 id。客户端应先 `POST /conversations`，或从 `GET /conversations` 找回刚写入的会话；无 id 时盲目重试会再建一条「只发未回」的对话。

**空串 `conversationId: ""` 当作「未传」**：路由用 `conversationId ? getConversation(...) : null`——空串 falsy，**不会** 404，而是新建会话并写入本轮用户消息（与缺字段同路径）。空白 `" "` 为真值 → 按 id 查找失败 → 404 `Conversation not found`。客户端勿把「清空 id」写成 `""` 还以为是续聊。**非字符串 id 也未校验**：对象 / 布尔等真值会在 `getConversation` 绑参阶段抛错（发生在开 SSE 前、且 `/chat` 是裸 `async` handler）→ 未捕获 rejection / 请求挂起；数字 id 则通常找不到行 → 404。客户端务必传字符串。

**工具出站 HTTP 也不绑聊天 `AbortSignal`**：`src/agent/tools.ts` 的 `fetchJson`（天气 / 地理编码 / 工具内逆地理）自建 8s `AbortController`，并**覆盖**传入的 `signal`。客户端断连后，若模型已进入工具轮，这些外网请求仍可能再跑满约 8s；与软逆地理同类，勿误判为 LLM 未 abort。

**工具轮 SSE**：出现 `tool_call` 后本轮不再向客户端推正文；确认进入工具调用后会 **清空** `fullText` 再跑工具并流式最终答。客户端可能短暂见过工具前 preamble，但 `done`/落库以工具后文本为准。若 `success === false` 且已有助手文本，仍可能先落库再发 SSE `error`（无 `done`）。

历史送入 LLM：空文本但有附件的消息映射为占位串「`[用户上传了图片]`」。**仅本轮** `attachments` 会读盘为 data URL 并作为 Vision 输入；历史即使带图，也只以原文或该占位串进上下文，**不会**再次附上像素。追问旧图细节需重新上传并在本轮 `attachments` 引用。

**纯图默认提示只进 LLM**：`travelAgent` 在本轮 `message` 为空且有图时，把「请结合我上传的图片给出旅游相关建议。」注入本轮 `HumanMessage`；路由落库的用户 `content` 仍是 trim 后的空串。`GET /conversations/:id` 靠 attachments / 列表 `preview` 的 `[图片]` 识别纯图回合，不要期望 DB 里出现那句默认文案。

**助手落库条件**：仅 `result.response?.trim()` 非空才 `addMessage`；空成功路径仍可能 SSE `done`（`content` 可为空串），会话详情则看不到助手行。

**`/recommend` 中止语义**：客户端断开同样 abort；`runRecommendStream` 直接 return，**不发 `done` / `error`，也不落库**（与 chat 不同：规划无 partial 持久化）。已推送的 `meta`/`day`/`budget` 仅存在于当次连接。

**错误形状差异**：`/recommend` 的 SSE `error` 可带 `code` / `retryAfter`；`/chat` 的 `error` **只有** `message` 字符串（不含限流码）。规划限流默认 `retryAfter = 12`（上游未给 `Retry-After` 时，见 `llmErrors.readRetryAfterSec`）。

**`POST /recommend` 事件**（实现：`src/routes/recommend.ts` + `recommendStream.ts`）：

| `type` | 含义 |
|--------|------|
| `stage` | 心跳 / 阶段，内容多为 `"generating"`（约每 3s） |
| `meta` | 部分解析出的 `{ city?, days?, totalBudget? }`；**只发一次**（`sentMeta`）。`extractPlanPartial` 在任一字段先匹配到就推送，后续补齐的天数/预算**不会**再更新 `meta`（常见首包只有 `{ city }`）。`days` / `totalBudget` 用整数正则 `\\d+`：流里出现 `"days": 3.5` / `"totalBudget": 3000.5` 时 meta 会变成 `3` / `3000`，完整浮点以 `done` 为准 |
| `day` | 某一天行程（按 day 号去重推送） |
| `budget` | 预算拆分（`budgetBreakdown` 对象；闭合后**发一次**） |
| `done` | 完整规划 JSON；若带了 `X-Client-Id` 会落库并带上 `id` |
| `error` | 失败；可能含 `code`（`RATE_LIMITED` / `PARSE_FAILED`）与 `retryAfter`（限流缺省 **12** 秒） |

常见 `error.message`（对照 `recommendStream.ts` / `recommend.ts`）：

| 场景 | `code` | `message` |
|------|--------|-----------|
| `days` 不在 1–30 | （无） | `旅行天数需在 1–30 天之间` |
| `budget` &lt; 100 | （无） | `预算需不少于 100 元` |
| JSON 块缺失 / 解析失败 | `PARSE_FAILED` | `规划结果格式无效，请重试` |
| 模型返回 `success:false` | `PARSE_FAILED` | 优先用模型 `message`，否则 `生成旅游规划失败` |
| 上游限流 | `RATE_LIMITED` | `当前规划请求较多，请稍后再试`（`retryAfter` 缺省 12） |

流结束后用 `extractJsonBlock`（`planJson.ts`）抽完整 JSON：优先 ```json / ``` 围栏，否则贪婪匹配首个 `{...}`。模型若输出多段花括号或夹杂解说，易抽错 → `PARSE_FAILED`；提示词侧宜要求单一 fenced JSON。

增量推送条件（`planPartialParse.ts`）：`day` 须同时具备 `day` 数字与 `morning` / `afternoon` / `evening`（且各段 `spot` 非空）才发出；`budget` 在 `budgetBreakdown` 对象完整闭合后发出一次；`meta` 任一 `city`/`days`/`totalBudget` 先到就发，且整场流只发一次——客户端勿用单次 `meta` 当最终天数/预算。`meta` 数字字段只吃整数片段，小数会被截断。

**规划 JSON 字段**（提示词约定：`recommendPrompt.ts`；H5 类型：`TravelPlan`）：

```json
{
  "success": true,
  "city": "城市名",
  "days": 3,
  "totalBudget": 3000,
  "dailyItinerary": [
    {
      "day": 1,
      "date": "第1天",
      "morning": {
        "spot": "景点名",
        "duration": "游览时长",
        "ticket": "门票",
        "transportation": "交通",
        "description": "介绍"
      },
      "afternoon": { "...": "同上" },
      "evening": { "...": "同上" }
    }
  ],
  "budgetBreakdown": {
    "accommodation": 0,
    "food": 0,
    "transportation": 0,
    "tickets": 0,
    "other": 0
  },
  "tips": ["..."],
  "warnings": ["..."]
}
```

| 字段 | 说明 |
|------|------|
| `success` | 仅当 **`success === false`（布尔）** 时 SSE 以 `PARSE_FAILED` 结束，消息取 `message`；缺字段、`"false"` 字符串、或残缺 `dailyItinerary` 仍可能走 `done`（有 `X-Client-Id` 时还会 `persistPlan`）。前端应以行程完整性为准，勿只信 `success` |
| `dailyItinerary[].day` | 按 day 号去重；前端 `mergePlanEvent` 按同号覆盖 |
| `budgetBreakdown` | 五类费用数字；对应 SSE `budget` 事件的 `content` |
| `id` | 仅持久化后出现在 `done`（有 `X-Client-Id` 时） |

**`POST /chat` 事件**：

| `type` | 载荷 |
|--------|------|
| `chunk` | `content`: 增量文本 |
| `done` | `content`: `{ conversationId, content, usage }` |
| `error` | `message`（字符串） |

`done.content.usage`（启发式估算，见 `prepareChatContext` / `tokenCounter.ts`）：

| 字段 | 含义 |
|------|------|
| `estimatedInputTokens` | 本轮估算输入总量（含当前消息） |
| `historyBeforeTokens` | 压缩 / 滑动前历史 token |
| `historyAfterTokens` | 压缩 / 滑动后送入 Agent 的历史 token |
| `keptMessages` | 保留的历史条数 |
| `droppedMessages` | 滑出窗口的条数 |
| `summarized` | 是否对滑出消息做了摘要压缩 |

H5 当前消费 `conversationId` / `content`，不展示 `usage`；字段仍可用于排障与评测。

#### 常见 API 错误（REST，非 SSE）

| 场景 | HTTP | `message` 示例 |
|------|------|----------------|
| 缺 `X-Client-Id` | 400 | `Missing required header: X-Client-Id` |
| `/recommend` 缺字段 | 400 | `Missing required fields`（JSON，未进 SSE） |
| `/chat` 无文无图 | 400 | `Missing required field: message or attachments` |
| 附件非本人 / 不存在 | 400 | `Invalid attachment: <id>`（`getOwnedUpload`） |
| 附件文件读失败 | 500 | `Failed to read attachment` |
| 上传缺 `file` | 400 | `Missing file field: file`（仅 multer 成功且无 buffer 时） |
| 上传字段名不是 `file` / 一次多个文件 | 400 | `Unexpected field` / `Too many files`（multer 原文；发生在 `X-Client-Id` 校验之前） |
| MIME 非 `image/jpeg`\|`png`\|`webp`（含 `image/jpg`） | 400 | `仅支持 JPEG / PNG / WebP 图片` |
| 上传 > 5MB | 400 | `图片过大，最大 5MB` |
| 读上传文件：无 DB 行 | 404 | `File not found`（无鉴权；长缓存，换内容须换新 id） |
| 读上传文件：有行无磁盘文件 | 500 | `服务异常，请稍后重试`（`sendFile` 经 `errorHandler`；volume 恢复后常见） |
| 认证账号非法 / 密码过短 | 400 | 见上方认证错误表 |
| 账号冲突 / 登录失败 | 409 / 401 | `该账号已注册` / `账号或密码错误` |
| 逆地理缺/非法坐标 | 400 | `Missing or invalid query: lat, lon` / `lat/lon out of range` |
| 逆地理上游失败 | 502 | 外网超时或供应商错误原文 |
| PATCH 无有效字段 | 400 | `Nothing to update` |
| PATCH 空标题 | 400 | `Title cannot be empty` |
| 会话 / 规划不存在 | 404 | `Conversation not found` / `Plan not found` |

归属：登录用户按 `user_id`；匿名按 `client_id` 且 `(user_id IS NULL OR user_id = '')`。登录后引用登录前匿名上传的 id 会 `Invalid attachment`。

#### 对话场景 Hint 与 Vision 管线

`sceneHint` 可选值（前端软提示，后端可纠正）：

- `spot_sign` — 景点指示牌
- `ticket_itinerary` — 门票 / 行程单
- `food_menu` — 菜单

默认有图时把原图交给 Vision 模型直答（不绑工具）；设 `FORCE_TEXT_CHAT_WITH_IMAGES=1` 才退回主模型文本路径——此时主模型**看不到像素**（`new HumanMessage(userText)`），只吃 RAG / 定位 / 场景文字；勿误读成「关 Vision 但仍把图塞给主模型」。仅当 `ENABLE_SCENE_PIPELINE=1` 时才走「分类 + 结构化抽取」再注入上下文（`scenes.ts` → `runScenePipeline`）。关闭管线时仍可用 `buildSceneHintContext(sceneHint)` 注入回答大纲。纯图无文字时，用户侧默认填「请结合我上传的图片给出旅游相关建议。」

**`sceneHint` 只在本轮有图时进模型**：`TravelAgent` 仅在 `imageDataUrls.length > 0` 时跑场景管线或 `buildSceneHintContext`。纯文本 `/chat` 即使传合法 `sceneHint`（如 `food_menu`）也不会注入大纲；hint 仍可能写入本条消息的 `scene_hint` 列，但后续轮次从 DB 拉历史时**不回放** `sceneHint`（只映射 `role`/`content`）。

**模型 kwargs（`TravelService`）**：主模型 `initLLM`：`temperature=0.7`，固定 `modelKwargs.enable_thinking = false`。Vision `initVisionLLM`：`temperature=0.2`，**刻意不写** `enable_thinking`——Qwen3-VL 等视觉模型不支持该参数，写入会失败；换 VL 供应商时勿照搬主模型 kwargs。Vision 解析顺序见「快速开始」；未配 VL 时回退主模型名。

**定位进 system prompt**（`buildTravelAgentSystemPrompt`）：有 `location` 时注入城市/坐标，并要求用户说「附近/当前位置」时用坐标调 `get_weather`；无定位时若问当前位置天气再追问城市。

管线步骤：`classifyScene` → 按场景 `extract*` → `contextBlock` 写入 system prompt。分类失败或无图时回退 `sceneHint ?? "unknown"`。**分类只看第一张图**（`imageDataUrls.slice(0, 1)`）；多图时后续张不参与分类。

**分类 JSON**（模型只应输出）：

```json
{ "scene": "spot_sign|ticket_itinerary|food_menu|unknown", "confidence": 0.0 }
```

规则：`confidence` clamp 到 `[0,1]`；若 hint 与分类冲突且分类置信度 `< 0.55`，或分类为 `unknown` 且有 hint，则采纳 hint。

**抽取 JSON**（按场景）：

| 场景 | 关键字段 |
|------|----------|
| `spot_sign` | `placeName` / `placeType` / `visibleText` / `confidence` |
| `ticket_itinerary` | `kind`（`ticket\|itinerary\|mixed\|unknown`）、`title`、`spots[]`、`startDate`/`endDate`、`visitTime`、`ticketType`、`price`、`orderNo`、`notes[]`、`confidence` |
| `food_menu` | `items[{name,price?,category?}]`（抽取最多 **30**）、`avgPriceMin`/`avgPriceMax`、`confidence` |

对外上下文中订单号经 `maskOrderNo` 脱敏（只留后 4 位）。菜单场景会用 `parseBudgetFromText` 从用户本轮文字抽「人均 / 两人 / 预算」金额，写入回答大纲。抽取失败返回低置信度空结构，不中断对话。**注入 prompt 时菜单只取前 20 项**（`data.items.slice(0, 20)`）——21–30 可能已抽出并打日志，但不会进入 LLM 上下文。

## Agent 与工具

对话由 `TravelAgent` 编排（`createTravelTools`），工具结果统一为 JSON 字符串：`{ ok: true, data }` 或 `{ ok: false, tool, error }`。`dryTools` 显式传入，或进程环境 `EVAL_DRY_TOOLS=1`（路由未传时的默认）时，天气与地理走桩数据——**不要把该变量写进服务 `.env`**，否则 `/chat` 会静默打桩而 `GET /location/reverse` 仍打外网。主模型工具轮上限 **`MAX_TOOL_ROUNDS = 3`**，超限后不再绑工具做最终流式回答；Vision 直答路径从不绑定工具。

| 工具 | 参数（Zod） | 行为要点 |
|------|-------------|----------|
| `get_weather` | `city?` string；`lat?`/`lon?` number；`days?` int 1–7（默认 3） | 缺坐标时用 `geocodePlace(city)`；只有坐标时反查城市名。数据源 Open-Meteo；返回 `current` + `daily[]`（气温/天气码文案/降水） |
| `geocode_location` | `query` string（必填） | 地名 → `{ lat, lon, displayName }`。优先 Open-Meteo，失败回退 Nominatim |
| `search_attractions` | `city` string；`keyword?` string | 本地 RAG，`type=attraction`，`topK=4`；无命中带 `note` |
| `search_travel_guides` | `query` string；`city?` string | 本地 RAG，`type=guide`，`topK=4`；另含 `resultsText` 便于拼进提示词 |

地理编码策略与 HTTP 逆地理互补：正向编码偏 Open-Meteo；逆地理偏 BigDataCloud。外网超时均为 8s。

**出站域名（防火墙 / 空气墙放行）**：

| 用途 | Host |
|------|------|
| 逆地理（主） | `api.bigdatacloud.net`（`/data/reverse-geocode-client`） |
| 逆地理 / 正向地理（回退） | `nominatim.openstreetmap.org`（`/reverse`、`/search`） |
| 正向地理 / 天气 | `geocoding-api.open-meteo.com`、`api.open-meteo.com` |
| LLM | `${PROVIDER}_BASE_URL`（默认硅基流动等 OpenAI 兼容端点） |

`dryTools` / `EVAL_DRY_TOOLS=1` 时：`geocodePlace` 对含「北京 / 上海 / 成都 / 杭州 / 东京 / 西安」的查询返回固定坐标，其它查询返回「模拟坐标」；`reverseGeocode` 固定「模拟城市」。评测无网时依赖这些桩，勿把桩坐标当成真实地理结果。

## 知识库（RAG）

路径：`data/knowledge/*.md`。进程**不会**在启动时预加载；首次 `retrieveKnowledge`（对话 RAG 注入或 `search_*` 工具）才调用 `loadKnowledgeChunks()` 读盘，之后进程内缓存。Docker entrypoint 仅负责空 volume 时 seed 文件到磁盘，不触发加载。按 `##` 二级标题切成 chunk；改文件后需重启进程或调用 `loadKnowledgeChunks(true)` 才能看到更新。

仓库内置 seed（与 `extractCityHint` 六城对齐；Docker `knowledge-seed` 同源）：

| 文件 | frontmatter `city` | 主要 tags |
|------|--------------------|-----------|
| `beijing.md` | 北京 | 故宫,长城,颐和园,… |
| `shanghai.md` | 上海 | 外滩,豫园,迪士尼,… |
| `chengdu.md` | 成都 | 大熊猫,宽窄巷子,火锅,… |
| `hangzhou.md` | 杭州 | 西湖,灵隐,宋城,龙井,… |
| `xian.md` | 西安 | 兵马俑,城墙,回民街,… |
| `tokyo.md` | 东京 | 浅草,涩谷,秋叶原,… |

Frontmatter 示例：

```markdown
---
city: 北京
type: both          # attraction | guide | both
tags: 故宫,长城,颐和园
---

# 北京旅游攻略

## 必去景点：故宫博物院
...
## 游玩攻略与交通
...
```

- `type: both` 时，标题含「景点|必去」偏 attraction，「攻略|交通|美食|住宿|游玩」偏 guide
- 检索（`retrieveKnowledge`）：中英 token（汉字串会再切相邻 **bigram**）；传入 `city` 时对「有 `chunk.city` 且与 hint 互不包含」的条目 **硬过滤**（空 `chunk.city` 仍可通过）；`scoreChunk` 打分后 **`score > 0` 才保留**（零分直接丢掉）。system 注入 `topK=3`，工具 `search_*` 用 `topK=4`
- Agent 侧 `extractCityHint` 硬编码城市：北京 / 上海 / 成都 / 杭州 / 东京 / 西安（按列表顺序取**首次命中**，非用户提及顺序）。检索 haystack 是本轮 `message` + **历史 `content` 拼接** + `sceneContext`，不只看本轮——旧轮「北京」仍可能先于本轮「上海」命中，再硬过滤 RAG。**未命中时回落 `location.city`**（含服务端逆地理结果，可能是六城以外或「当前位置」）。hint 非空且与 seed 城市对不上时，有 `chunk.city` 的条目会被硬过滤，system RAG 可能为空；**无定位**则不过滤。`search_*` 工具仍用模型传入的 `city`，与这条自动注入不是同一路径
- 新增城市：在该目录加 Markdown → 本地重启；Docker 需更新镜像或挂载覆盖 volume（空 volume 仅首次从 seed 拷贝）；同时扩展 `extractCityHint` 列表，否则带定位的对话可能检索不到资料

## 上下文窗口（Token 预算）

对话在进入 Agent 前会走 `prepareChatContext`（`src/utils/contextWindow.ts`）。调用点在 `routes/travel.ts` 的 **`createStreamResponse` 之前**：摘要 LLM 会挡住整次 `/chat` 的首字节（见上文「`/chat` 首包时机」）。

1. **条数预截断**：路由侧 `listRecentMessages` 先取最多 **40** 条候选（`Math.max(MAX_CHAT_HISTORY, 40)`；`MAX_CHAT_HISTORY` 常量默认 20）
2. **启发式 Token 估算**（中英混合，见 `src/utils/tokenCounter.ts`；**非 tiktoken**，误差约 ±20%，计费以服务商为准）：
   - 连续 CJK（含扩展区）：约 **1.5 token / 字**
   - 其它（拉丁 / 数字 / 符号）：约 **0.25 token / 字**（≈ 4 chars / token）
   - `estimateMessageTokens` = `estimateTokens(content) + estimateTokens(role) + 4`（role / 分隔符粗开销）
3. **滑动窗口**：从最新消息向前填满输入预算；当前用户消息单独占预算
4. **当前用户消息不截断**：`currentMessageTokens` 只用于算 `historyBudget`；本轮 `text` **原样**传入 Agent（路由不做截断 / 不因超预算 400）。超长本轮会把 `historyBudget` 压成 0（历史被挤掉甚至全摘要），但仍可能撑爆模型上下文——客户端应自行限制正文长度（JSON body 另有 100kb 上限）
5. **摘要压缩**（默认开启）：被滑出的旧消息经 `summarizeHistory` 压成 `【早期对话摘要】` 前置；摘要失败则仅滑动窗口。`summarizeHistory` 把旧对话拼成 transcript 后 **截断至 6000 字符**，提示词要求摘要 ≤200 字、不编造；失败返回 `null`。临时规避首包阻塞可设 `CONTEXT_ENABLE_SUMMARY=0`（仅滑动，不再等摘要 LLM）。关闭判定为 **`=== "0"`**：`false` / `off` / `no` / `0 `（尾空格）都会**静默保持开启**
6. **不计图片**：预算与 `done.usage` 只估算文本（路由传入的当前 `message`），**不含**本轮 Vision data URL。纯图时当前消息文本预算接近 0，历史可占满窗口，随后再叠加最多 3 张图——多模态长对话勿只按 `estimatedInputTokens` 判断是否超窗

输入预算公式：

```text
maxInputTokens = max(512, CONTEXT_MAX_TOKENS - CONTEXT_RESERVE_RESPONSE - CONTEXT_RESERVE_SYSTEM)
historyBudget  = max(0, maxInputTokens - currentMessageTokens)
```

| 环境变量 | 默认 | 含义 |
|----------|------|------|
| `CONTEXT_MAX_TOKENS` | `32000` | 模型上下文总窗口；须有限且 `> 0` 才生效，否则静默回落默认（`0`/`-1`/`abc` 不会关预算） |
| `CONTEXT_RESERVE_RESPONSE` | `2048` | 预留输出；同上，仅有限且 `> 0` 的数生效后 `Math.floor` |
| `CONTEXT_RESERVE_SYSTEM` | `3000` | 预留 system / RAG / 工具 schema；数值规则同上 |
| `CONTEXT_ENABLE_SUMMARY` | 开启（仅精确 `"0"` 关闭） | 是否对滑出消息做 LLM 摘要；与数值项不同——布尔式写法不会关闭 |

SSE `done.content.usage` 带回估算统计（见上文 chat 事件表）。

## Docker

本仓库仅含后端镜像（无 `docker-compose.yml`）。多阶段构建：**当前仍写** `node:20-bookworm-slim`，但锁文件 `better-sqlite3@13.0.3` 要求 Node ≥22——按现 Dockerfile 构建的镜像会在 store import 时 `new Database()` 段错误（exit 139），改镜像前勿按 Node 20 部署。运行时 `NODE_ENV=production`，以 root 启动（命名卷属主兼容）。知识库在镜像内作为 `knowledge-seed`；命名卷首次挂载空的 `/app/data/knowledge` 时，`docker-entrypoint.sh` 会拷贝 seed。

```bash
# 构建
docker build -t travel-server .

# 运行（持久化 SQLite / 上传 / 知识库）
docker run --rm -p 5000:5000 \
  --env-file .env \
  -v travel-server-data:/app/data \
  travel-server
```

`HEALTHCHECK`：间隔 30s / 超时 5s / 启动宽限 15s / 重试 3，探测 `GET /api/heartbeat`（无 JWT、不碰模型）。未设 `JWT_SECRET` 时容器仍可 **healthy**，但注册/登录不可用（启动有 warn）；缺 `MODEL_PROVIDER` / `${PROVIDER}_*` 会在 import 时崩掉、探活失败。不要用 heartbeat 200 判断鉴权或模型已就绪。与前端联调时：H5 镜像的 Nginx 把 `/api/` 反代到主机名 `server:5000`（见 `travel-agent-H5` 的 `nginx.conf`），Compose 中请把本服务命名为 `server`，并为 SSE 关闭缓冲、拉长超时。后端未挂 CORS；浏览器跨域直连会失败，需同源反代。

最小 Compose 示意（服务名必须为 `server`）：

```yaml
services:
  server:
    image: travel-server
    env_file: ./.env
    volumes:
      - travel-server-data:/app/data
  h5:
    image: travel-h5
    ports:
      - "8080:80"
    depends_on:
      - server
volumes:
  travel-server-data:
```

## 故障排查

| 现象 | 排查 |
|------|------|
| 注册 / 登录 500 或不可用 | 未设置 `JWT_SECRET`（启动时会打 warn）；注册已 `createUser`、带 `clientId` 时匿名数据已 merge，再签 Token 才抛——重试同账号 409，匿名侧会像丢数据 |
| 登录 200 但立刻 `/me` 401、旅行域像匿名 | 查 `JWT_EXPIRES_IN`：写成 `7`（无单位）会立刻过期；应如 `7d` / `12h` |
| `GET /` 当健康检查误判 | 预期：返回 `Hello World`；探活用 `/api/heartbeat`（Docker HEALTHCHECK 亦然） |
| 第二轮「附近」像没定位 | 预期：`location` 不落库；客户端每轮须重传坐标/城市 |
| 传了 `sceneHint` 却无场景大纲 | 预期：无附件时 hint 不进模型；历史 `scene_hint` 也不回放 |
| `/chat` 接受了离谱坐标 | 预期：chat 不做 lat/lon 范围校验；越界校验只在 `/location/reverse` |
| 注册偶发偏慢 | 预期：`bcrypt.hashSync` 成本因子 10；勿在热路径再提高 rounds |
| 进程启动即崩、无 listen | 先看退出码：exit 139 / Segmentation fault → Node 须 ≥22.14（Node 20 镜像或旧 22.x 会在 store import 时 `new Database()` 段错误）；否则查 `MODEL_PROVIDER` / `${PROVIDER}_*` 缺项，以及 cwd 是否找到 `.env`。`MODEL_PROVIDER` 须与变量前缀**逐字一致**（含大小写、无首尾空格）。`PORT=5000.5` / 负数 → `ERR_SOCKET_BAD_PORT`；`PORT=abc` 则静默回落 5000 |
| heartbeat 200 但对话/规划全失败 | 查 `${PROVIDER}_API_KEY` / `_BASE_URL` / `_MODEL` 是否含首尾空格或整串空白——不 trim，能过启动校验却调不通模型 |
| `/recommend` 空白城市却开了 SSE | 预期：`"   "` 过门禁；不会 400 `Missing required fields` |
| `/recommend` 带了空白 `X-Client-Id` 却无 `done.id` | 预期：trim 后空 → 当无 owner，不 400、不落库 |
| `/me` 401「用户不存在」但旅行 API 仍 200 | 预期：optionalAuth 不查用户行；未过期 JWT 在删号后仍可写旅行域 |
| 超长密码注册成功、改后缀仍能登 | 预期：bcrypt 72 字节截断；客户端应自限长度 |
| 昵称超 20 未 400 | 预期：静默 `slice(0, 20)`，响应里已是截断值 |
| 重复附件 id 导致后图丢失 / Vision 重复图 | 预期：`.slice(0, 3)` 前不去重 |
| `/chat` `conversationId` 传了对象后请求挂起 | 预期：开 SSE 前绑参抛错 + 裸 async；须传字符串 |
| 会话详情 JSON 极大 | 预期：`GET /conversations/:id` 全量 messages，无 LIMIT |
| 设了 `CONTEXT_ENABLE_SUMMARY=false` 仍卡在摘要 | 预期：仅精确 `"0"` 关闭；其它写法静默保持开启 |
| `/recommend` 接受了 `days: 3.5` | 预期：只做 1–30 范围，不校验整数；请求侧浮点进提示词；落库 `Number(parsed.days) \|\| fallback.days`（模型天数优先） |
| `/chat` 带了 `conversationId: ""` 却新建会话 | 预期：空串 falsy → 走隐式新建；空白 `" "` 才会 404 |
| 规划 `meta` 只有 city、没有天数/预算 | 预期：`meta` 整场只发一次，先到的字段先推；完整值看后续 `day`/`budget`/`done` |
| `meta.days` / `totalBudget` 比 `done` 少小数 | 预期：增量解析用 `\\d+`，`"days": 3.5` → meta=`3`；以 `done` 为准 |
| 纯图回合详情里用户 content 为空 | 预期：默认「请结合我上传的图片…」只进 LLM；DB 空串 + attachments / preview `[图片]` |
| `/chat` 成功 `done` 但详情无助手行 | 预期：仅 trim 非空助手文本才落库；空成功仍可能 `done` |
| `/chat` 纯空白 message 被拒 | 预期：先 `trim`；无附件时 `"   "` → 400 |
| 设了 `CONTEXT_MAX_TOKENS=0` 仍按 32000 | 预期：数值项须有限且 `> 0`，否则静默默认；关摘要用 `CONTEXT_ENABLE_SUMMARY=0` |
| 登录 body `clientId` 全是空格却未合并 | 预期：`clientId` 会 trim，空白等同未传 |
| 空会话改名后，发出第一条消息标题又变了 | 预期：首轮看消息数是否为 0；`POST /conversations` 后的第一次 `/chat` 仍会立刻重写标题 |
| 对话里闪过一段又消失 | 工具轮前 preamble；最终以工具后流式文本 / 落库为准 |
| 多图分类不准 | `classifyScene` 只看第一张；管线抽取可再看多图 |
| 登录后合并计数为 0 | body 未带与匿名期相同的 `clientId`；或匿名侧本无会话/规划 |
| 登录后旧图 Invalid attachment | 上传不参与登录合并；重新上传后再发 |
| 评测大量 FAIL / 退出码 1 | 查模型 Key；`requireRag` 用例需 `data/knowledge` 有内容（内置六城 md）；`npm run eval` 固定 dryTools；真实工具用 `EVAL_DRY_TOOLS=0 npx tsx scripts/run-eval.ts` |
| dryTools 下城市像「模拟城市」/「模拟坐标」 | 预期：无网桩数据；六城有固定坐标，其它 query 走模拟 |
| 本地 `/chat` 天气/地理像桩、但 `/location/reverse` 正常 | 查服务进程是否误设 `EVAL_DRY_TOOLS=1`（`TravelAgent` 默认读该环境变量）；从 `.env` 去掉后重启 |
| 上传图可打开但 chat 报 Invalid attachment | `GET /uploads/files/:id` 不校验归属；chat 引用须属当前 owner |
| `/recommend` 立刻 400 JSON | 缺 `city` / `budget` / `days`（含数字 `0`），尚未进入 SSE |
| `/recommend` 已开流但立刻 SSE error（天数/预算） | 字符串 `"0"` 或数值越界：已过门禁、`stage` 之后才 SSE error；数字 `0` 才是 400；`NaN` 不会触发该 SSE error |
| 反查正常、对话无定位 | `/chat` 的 `lat`/`lon` 必须是 JSON number；字符串会整段丢弃 `location`（`/location/reverse` 则 `Number()` 能吃字符串） |
| `/me` 401 `Unauthorized` 但旅行域像匿名 | 常见是 `Authorization` 缺 `Bearer ` 前缀（等于没带 Token）；过期 Token 文案才是 `Invalid or expired token` |
| 容器 healthy 但登录 500 / 对话不可用 | heartbeat 不验 JWT/模型；查 `JWT_SECRET` 与 `MODEL_PROVIDER` / `${PROVIDER}_*` |
| 在 Docker 里 `npm run eval` 失败 | 预期：镜像无 `evals/`/`scripts/`/`tsx`；在仓库根开发环境跑 |
| 带图 `/chat` 首包极慢 | 开 SSE 前已同步 `readFileSync`+base64；大图先堵事件循环，再叠加摘要/Vision |
| 规划 `RATE_LIMITED` | 上游 LLM 限流；`retryAfter` 缺省 12s，前端倒计时后再试 |
| 规划 `PARSE_FAILED` | 模型输出非预期 JSON；重试或检查主模型是否适合结构化输出 |
| 规划中止后无 `done` 且无记录 | 预期：abort 不落库；仅当次已收事件留在客户端 |
| chat SSE `error` 无限流码 | 预期：chat 只回 `message`；限流码仅 recommend 路径 |
| 有图却走主模型 / 工具 | 默认 Vision 直答；仅 `FORCE_TEXT_CHAT_WITH_IMAGES=1`（精确等于字符串 `"1"`）才强制文本路径；该模式下主模型收不到像素 |
| 设了 FORCE_TEXT / SCENE 却像没生效 | 预期：两旗标均为 `=== "1"`；`true`/`yes`/`on` 静默无效。SCENE 另需可用 Vision 模型 |
| 设了 FORCE_TEXT 仍以为模型能看图 | 预期：主路径只有文字；像素须靠 `ENABLE_SCENE_PIPELINE` 抽成文字，或关掉 FORCE_TEXT 走 Vision |
| 本地库空 / 知识库读不到 / 本地缺模型变量却「明明写了 .env」 | 确认 cwd 为仓库根（`process.cwd()`→`data/*` 与 `.env`）；勿从其它目录直接 `node dist/index.js` |
| 上传 id 能查到行但打开 500 | 预期：DB 有行、磁盘无文件时不是 404；查 `data/uploads` volume 是否丢文件 |
| Vision 初始化失败 / 参数拒识 | 勿给 VL 写 `enable_thinking`（主模型才有 `false`）；核对 `*_VISION_MODEL` 为对话型 VL |
| 有图但像纯文本模型 | 未设 `*_VISION_MODEL`/`VISION_MODEL` 时回退主模型名 |
| 对话中止后无 `done` | 预期：abort 可落库 partial，流直接结束 |
| 断连很早却仍落了完整助手回复 | 预期：`res.on("close")` 在开 SSE **之后**才挂；读图/落库/`prepareChatContext` 窗口内断开不会 abort，LLM 可能跑完并 `addMessage` |
| 会话标题一直是截断原文 | `summarizeTitle` 异步失败或空结果；看服务端日志，不影响对话 |
| 对话无场景抽取 | 默认未开管线；需要时设 `ENABLE_SCENE_PIPELINE=1`（精确 `"1"`）且配置可用的 Vision 模型（`SILICONFLOW_VISION_MODEL`） |
| 管线分类总回退 unknown | 看 Vision 日志 `[scenes] classifyScene failed`；确认 VL 模型可用且返回 JSON |
| `/location/reverse` 502 | BigDataCloud 与 Nominatim 均失败；查出站网络 / 超时（8s）；Nominatim 可用 `NOMINATIM_USER_AGENT` |
| chat 有坐标无城市 | 前端反查失败或未传 `city`；服务端二次逆地理也会 soft-fail，对话仍继续 |
| 规划列表空但刚生成过 | `done` 无 `id`：缺 `X-Client-Id` 或 `persistPlan` 落库异常（看服务端日志） |
| 会话 PATCH 400 | 确认 body 有 `title` 字符串或 `pinned` 布尔；标题勿全空白 |
| 列表排序不符合预期 | 服务端按置顶优先再按 `updated_at`；PATCH 改 `title` / `pinned` 均不刷新 `updated_at` |
| `/me` 401 文案辨析 | 见上方「缺 Bearer 前缀」行；`Invalid or expired token` 另查密钥轮换 / 过期 |
| 登录后会话 / 规划突然变空 | Token 过期或 `JWT_SECRET` 变更后旅行域不 401，静默按匿名切片查；核 `/me` 与本地 Token，重新登录后再看 `user_id` 侧数据 |
| 登录态 `/chat` 突然 404 `Conversation not found` | 过期 Bearer + 登录态 `conversationId`：optionalAuth 变匿名，匿名切片无该会话；发生在开 SSE 前。附件同理会 `Invalid attachment`。SSE 路径通常不清 Token——先核 `/me` |
| 别人的匿名会话被 merge 到我账号 | 预期：body `clientId` 无持有证明、不对照 `X-Client-Id`；勿把 clientId 当密钥泄露 |
| 长对话丢早期细节 | 先 40 条候选再 token 滑动；可调大 `CONTEXT_*` 或确认未关摘要（`CONTEXT_ENABLE_SUMMARY`） |
| `/chat` 长时间无首包 / 无 SSE 事件 | 预期：开流前可能卡在 `prepareChatContext`→`summarizeHistory`；开流后逆地理/场景管线也不发事件，且无 `stage` 心跳（对比 `/recommend`）。可临时 `CONTEXT_ENABLE_SUMMARY=0`，或确认前端已带 `location.city`、未开 `ENABLE_SCENE_PIPELINE` |
| 断连后库里多了用户消息 / 空会话 | 预期：用户消息在开 SSE 前已落库；摘要阶段断开不会回滚。可在会话列表清理，或接受「只发未回」记录 |
| 隐式新建 `/chat` abort/error 后重试又多一条会话 | 预期：新 `conversationId` 只在成功 `done`；abort/`error`/开 SSE 前断开不回传 id。先 `POST /conversations` 或从列表找回，勿无 id 盲目重试 |
| JPEG 上传报「仅支持 JPEG…」 | 预期：白名单是 `image/jpeg` 精确匹配；`image/jpg` 会被拒。核对 `Content-Type` / `file.mimetype` |
| 登录 401「账号或密码错误」但记得密码 | 核密码是否含首尾空格（密码不 trim；账号会 trim） |
| 长本轮把历史挤光 / 模型仍超窗 | 预期：当前用户消息不截断，只压 `historyBudget`；客户端限长，勿只靠服务端滑动 |
| 规划 JSON 无 `success:false` 却像残缺仍 `done` | 预期：仅布尔 `false` 才 `PARSE_FAILED`；缺字段/`"false"` 仍可能落库。前端查 `dailyItinerary` |
| 断连后服务端仍短暂出站逆地理 / 天气 | 预期：软 `reverseGeocode` 与工具 `fetchJson` 均不绑聊天 AbortSignal，最多再耗约 8s；与 LLM abort 独立 |
| 注册/登录被刷却无限流 | 预期：应用层无通用限流；仅 `/recommend` 映射上游 429；需在网关加限流 |
| Docker 知识库为空 | 确认 volume 首次为空从而触发 seed；或手动挂载 `data/knowledge` |
| 带定位后 RAG 变空、无定位反而有结果 | `extractCityHint` 未命中会回落 `location.city`；非六城 /「当前位置」会硬过滤掉有 `chunk.city` 的 seed |
| 本轮改城市，RAG 仍按旧城过滤 | 预期：hint 扫描历史+场景文本；列表顺序首次命中可能是旧轮城市名 |
| 追问「图上写了什么」答不上 | 历史图只进占位串，不重读 Vision；需本轮重新上传 |
| 首轮刚改名又被改回 | 预期：空会话第一次 `/chat` 会立刻用 fallbackTitle 覆盖 PATCH；摘要成功后再无条件覆盖，不看期间 PATCH |
| 多图长对话却仍显示估算未超窗 | 预期：预算不计图片 token；勿只信 `estimatedInputTokens` |
| better-sqlite3 本地编译失败 | 需本机 Python / make / g++；Docker 构建已在 builder 阶段安装 |
| 数据卷丢库 | 确认挂载了 `/app/data`（含 `chat.db` / `plans.db` / `uploads`） |
| 只备份了 `.db` 却丢近期写入 | WAL 开启时须一并备份 `*-wal`/`*-shm`，或先 `wal_checkpoint` / 停进程 |
| `data/uploads` 只增不减 | 预期：无删除上传 API；删会话不级联文件；需运维清理或自研删除 |
| 多副本挂同一 data 卷写坏库 | 预期：单进程设计；`chat.db` 上还有三句柄，勿水平扩展共享卷 |
| 旧库缺 `pinned` / `attachments_json` 列 | 启动时 `chatStore` 会 ALTER 补列；确认进程已成功起来 |
| 上传并发时内存飙升 | multer `memoryStorage` 整图进 RAM；可降并发或改磁盘存储 |
| 规划总 `PARSE_FAILED` 但模型像有 JSON | 看是否无围栏 / 多段 `{}`；`extractJsonBlock` 贪婪匹配易抽错 |
| 前端等 `code: TIMEOUT` | 预期：该 helper 未接线；看 abort / 通用 error / 限流路径 |
| 请求体过大 413 / 畸形 JSON 400 | `express.json` / `urlencoded` 默认 **100kb**；超限或坏 JSON 经 `errorHandler` 暴露 message；大图走 multipart 不受此限 |
| 日志刷屏 `message` / `[contextWindow]` / `tool_call` | 预期：见上文「调试日志残留」；`/chat` 会打印用户原文，生产需脱敏或降级 |
| 日志写 partial kept on client 但库里有半截助手消息 | 预期：abort 路径仍可能 `addMessage`；以库为准，勿只信那句 log |
|
