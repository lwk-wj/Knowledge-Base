# Knowledge Hub Backend 版本演进与改造全流程实战指南

本文档系统性汇总从 **v1 到 v8** 每个版本的**业务定位、架构图解、完整改造流程、核心代码实现步骤与联调测试方法**，作为各阶段版本迭代升级的实战手册。

---

## 目录
- [整体版本演进路线图](#整体版本演进路线图)
- [v1 分支：文档基础 CRUD 与双库分层架构](#v1-分支文档基础-crud-与双库分层架构)
- [v2 分支：多格式统一解析与对象存储引擎](#v2-分支多格式统一解析与对象存储引擎)
- [v3 分支：RabbitMQ 异步解耦与 RAG 向量切片管线](#v3-分支rabbitmq-异步解耦与-rag-向量切片管线)
- [v4 分支：双管线架构——全文检索 (Search) 与索引双向清理](#v4-分支双管线架构全文检索-search-与索引双向清理)
- [v5 分支：三管线架构——LLM 实体关系抽取与 Neo4j 知识图谱 (KG)](#v5-分支三管线架构llm-实体关系抽取与-neo4j-知识图谱-kg)
- [v6 分支：企业级文档状态机与多级审批流 (Review & Status Machine)](#v6-分支企业级文档状态机与多级审批流-review--status-machine)
- [v7 分支：JWT 用户认证与基于角色的权限控制 (RBAC)](#v7-分支jwt-用户认证与基于角色的权限控制-rbac)
- [v8 分支：用户与角色全生命周期管理、Redis 缓存与邮件安全服务](#v8-分支用户与角色全生命周期管理redis-缓存与邮件安全服务)
- [快速联调与测试命令对照表](#快速联调与测试命令对照表)

---

## 整体版本演进路线图

```text
v1: 基础 CRUD (Postgres 元数据 + Mongo 正文 + 雪花 ID)
 └─► v2: 统一文件解析引擎 (PDF/Word/Excel/PPT -> Markdown + RustFS 对象存储)
      └─► v3: 单管线 RAG (RabbitMQ 异步解耦 -> 切片 -> Embedding -> ES kh_chunk)
           └─► v4: 双管线 Search (新增 ES kh_document 全文索引 + 下架/删除双向清理)
                └─► v5: 三管线 KG (接入 Neo4j 图数据库 + LLM 抽取实体关系)
                     └─► v6: 企业级状态机 (Draft -> PendingReview -> Published -> Archived 审批流)
                          └─► v7: 用户认证与 RBAC 鉴权 (JWT 守卫 + 角色隔离 + 身份自动注入)
                               └─► v8: 用户/角色全生命周期管理 + Redis 缓存 + 邮件安全 (User/Role CRUD + 邮箱激活/重置密码)
```

---

## v1 分支：文档基础 CRUD 与双库分层架构

### 1. 核心定位与业务场景
构建 NestJS 后端底座，解决“长文本大字段导致关系型数据库性能下降”的问题，确立 PostgreSQL + MongoDB 的混合分层架构。

### 2. 存储设计
- **PostgreSQL (`kh_document`)**：记录结构化元数据（`id`, `title`, `summary`, `status`, `category_id`, `tags`, `author_id`, `created_at` 等）。
- **MongoDB (`document_contents`)**：独立集合存储非结构化大字段长文本正文（`content`），两者通过雪花 ID/ObjectID 关联。

### 3. 改造流程与开发步骤
1. **安装基础依赖**：
   ```bash
   pnpm add @nestjs/typeorm typeorm pg @nestjs/mongoose mongoose snowflake-id class-validator class-transformer
   ```
2. **定义实体与 Schema**：
   - 创建 `DocumentEntity` (TypeORM Postgres)。
   - 创建 `DocumentContent` (Mongoose Schema)。
3. **实现业务服务 `DocumentService`**：
   - **创建文档**：先写入 MongoDB 获得正文 ID，再写入 PostgreSQL 存储元数据。
   - **查询详情**：并行查 Postgres 元数据与 Mongo 正文，组装后返回。
   - **软删除**：Postgres 与 Mongo 两侧协同置 `deleted = true`。

---

## v2 分支：多格式统一解析与对象存储引擎

### 1. 核心定位与业务场景
用户直接上传办公文档（PDF、Word、Excel、PPT），系统自动提取内容、提取内嵌图片并标准化转换为结构化 Markdown。

### 2. 改造流程与开发步骤
1. **安装解析库与 S3 客户端**：
   ```bash
   pnpm add @aws-sdk/client-s3 pdf-parse mammoth exceljs officeparser turndown turndown-plugin-gfm multer
   pnpm add -D @types/multer @types/turndown
   ```
2. **配置对象存储服务 (RustFS/MinIO)**：
   - 在 `docker-compose.yml` 启动兼容 S3 协议的 RustFS 服务。
   - 编写 `RustfsService`：负责原文件归档、图片提取上传并生成公网访问 URL。
3. **构建统一解析调度服务 `FileParserService`**：
   - `pdf-parse`：提取文本；使用正则定位图片流并上传 RustFS，正文中替换为 `![](image_url)`。
   - `mammoth` + `turndown`：Word 文档转 HTML 再转 Markdown。
   - `exceljs`：读取 Sheet 单元格，拼接为 Markdown 表格语法。
   - `officeparser`：解析 PPT 幻灯片文本与演讲者备注。
4. **新增 API 端点**：
   - `POST /documents/upload/parse`：上传文件直接解析并落库为草稿。

---

## v3 分支：RabbitMQ 异步解耦与 RAG 向量切片管线

### 1. 核心定位与架构流转
将高耗时的 AI 切片、向量计算（Embedding）与 ES 写入通过消息队列解耦，保证发布接口毫秒级返回。

```text
[用户发起 PUT /publish]
        │
        ▼
1. DocumentController  ──> 接收发布请求
        │
        ▼
2. DocumentService     ──> 更新 DB 为 Published(1)，毫秒级返回前端
        │
        ▼ (投递消息)
3. DocumentPipelinePublisher ──> 向 RabbitMQ Exchange 投递 RAG_REINDEX 消息
        │
        ▼ (后台异步消费)
4. DocumentPipelineConsumer  ──> 接收到消息
        │
        ▼
5. PipelineOrchestrator      ──> 执行 RAG 处理流水线：
                                 ① deleteByDocId: 清空旧切片（幂等）
                                 ② ChunkingService: Markdown 层级切片
                                 ③ EmbeddingService: 调用百炼 text-embedding-v3
                                 ④ VectorIndexService: 写入 ES [kh_chunk]
```

### 2. 改造流程与开发步骤
1. **安装依赖**（注意：ES 客户端需锁定 8.x 版本）：
   ```bash
   pnpm add @elastic/elasticsearch@^8.17.0 amqp-connection-manager amqplib @langchain/core @langchain/openai @langchain/textsplitters
   pnpm add -D @types/amqplib
   ```
2. **环境配置**：
   - `docker-compose.yml` 启动 RabbitMQ (5672/15672) 与 Elasticsearch 8.17.0 (9200)。
   - `.env` 配置 `EMBEDDING_API_KEY`（阿里云百炼新控制台）。
3. **创建 MQ 模块 (`src/mq/`)**：
   - `mq.constants.ts`：定义 `RAG_REINDEX_EXCHANGE = 'rag.reindex.exchange'`，队列 `kh.rag.reindex.queue`。
   - `rabbitmq.service.ts`：连接 AMQP 并初始化 Exchange/Queue 拓扑声明。
   - `document-pipeline.publisher.ts`：封装 `afterPublish` 发送逻辑。
   - `document-pipeline.consumer.ts`：注册队列消费者。
4. **创建 Pipeline 模块 (`src/pipeline/`)**：
   - `chunking.service.ts`：Markdown 分块。
   - `embedding.service.ts`：对接 Embedding API。
   - `vector-index.service.ts`：初始化 `kh_chunk` 索引（`dense_vector` 映射），实现 `deleteByDocId` 与 `indexChunks`。
   - `pipeline.orchestrator.ts`：总控调度。
5. **改造发布入口**：
   - `DocumentService.publish(id)` 接入 `pipelinePublisher.afterPublish(doc)`。

---

## v4 分支：双管线架构——全文检索 (Search) 与索引双向清理

### 1. 核心定位与架构流转
在 RAG 语义检索的基础上增加关键词全文搜索能力，发布时双管线并行广播，下架/删除时双向同步清理。

```text
[文档发布 / 下架 / 删除]
        │
        ├───> 1. RAG 向量管道 (rag.reindex.exchange) ───> ES [kh_chunk] (语义向量)
        │
        └───> 2. Search 全文管道 (search.index.exchange) ───> ES [kh_document] (关键词全文)
```

### 2. 改造流程与开发步骤
1. **扩展 MQ 常量与消息体**：
   - `mq.constants.ts`：新增 `SEARCH_INDEX_EXCHANGE`、`SEARCH_INDEX_QUEUE` 及 `SEARCH_RK_INDEX`、`SEARCH_RK_DELETE`、`RAG_RK_DELETE`。
   - `pipeline.messages.ts`：新增 `SearchIndexMessage` 及 `DELETE_BY_DOC_IDS` 类型。
2. **实现全文检索服务 (`SearchIndexService`)**：
   - 管理 ES 中的 `kh_document` 索引（mapping 包含 `title`, `summary`, `content`, `tags`, `publishTime` 等）。
   - 实现 `indexDocument(doc)`（带时间戳 upsert）与 `deleteDocument(id)`。
3. **改造 MQ 生产者与消费者**：
   - `DocumentPipelinePublisher`：
     - `afterPublish`：`Promise.all` 并行投递 RAG 重排与 Search 索引（消息内截取正文前 1000 字作为快照）。
     - `afterUnpublish`：并行投递 RAG 删除与 Search 删除。
   - `DocumentPipelineConsumer`：增加 `SEARCH_INDEX_QUEUE` 监听器，调用 `orchestrator.handleSearchIndex`。
4. **业务层下架与删除接入**：
   - 在 `DocumentService.remove` 软删除时，调用 `pipelinePublisher.afterUnpublish(id)` 触发索引清理。

---

## v5 分支：三管线架构——LLM 实体关系抽取与 Neo4j 知识图谱 (KG)

### 1. 核心定位与三管道拓扑
接入图数据库，从非结构化文本中利用 LLM 自动抽离出网状知识实体与逻辑关联。

```text
[文档发布 / 下架 / 删除]
        │
        ├───> 1. RAG 向量管道 ────► ES [kh_chunk] (语义检索)
        │
        ├───> 2. Search 全文管道 ──► ES [kh_document] (关键词搜索)
        │
        └───> 3. KG 知识图谱管道 ──► LLM 实体关系抽取 ──► Neo4j 图数据库
```

### 2. 改造流程与开发步骤
1. **安装依赖与启动 Neo4j**：
   ```bash
   pnpm add neo4j-driver zod
   ```
   - 在 `docker-compose.yml` 中启动 Neo4j 5.x 容器（开放 7474 Web 界面与 7687 Bolt 协议，加载 APOC 插件）。
2. **图谱 Schema 与抽取服务**：
   - `kg-extraction.schema.ts`：使用 `zod` 定义结构化输出 Schema，定义实体类型（`ORGANIZATION`, `CONCEPT`, `PROCESS` 等）与关系类型（`REQUIRES`, `RESPONSIBLE_FOR`, `BELONGS_TO` 等）。
   - `extraction.service.ts`：调用大模型 structured output 解析 Chunk 文本。
3. **图谱构建与孤儿实体清理 (`GraphBuildService`)**：
   - 编写 Cypher 语句构建图谱网络：
     - `(KnowledgeDocument)`：文档节点
     - `(DocumentChunk)`：文本块节点
     - `(KnowledgeEntity)`：实体节点
     - 边关系：`(Document)-[:HAS_CHUNK]->(Chunk)-[:MENTIONS]->(Entity)-[:RELATED_TO]->(Entity)`
   - **孤儿清理**：删除文档时，自动删除失去任何引用的孤立实体节点，防止图膨胀。
4. **接入发布三管道**：
   - `publisher.afterPublish` 同时投递 `RAG + Search + KG`。
   - `publisher.afterUnpublish` 同时广播清理三路索引。

---

## v6 分支：企业级文档状态机与多级审批流 (Review & Status Machine)

### 1. 状态流转机制与业务规则

```text
       ┌───────────【驳回 (reject)】────────────┐
       ▼                                       │
  [0 草稿 (Draft)] ───【提审 / publish】───► [3 待审核 (PendingReview)]
                                               │
                                       【通过 (approve)】
                                               │
                                               ▼
  [2 已归档 (Archived)] ◄──【归档 (archive)】── [1 已发布 (Published)]
       │                                       │
       └───────────【保存草稿 (save-draft)】────┘
```

#### 核心逻辑规则：
1. **状态定义**：
   - `0 Draft`：草稿，不可检索。
   - `1 Published`：已发布，写入 RAG / Search / KG 三管道索引。
   - `2 Archived`：已归档，清理全部索引，保留正文。
   - `3 PendingReview`：待审核，不可检索，**且锁定正文禁止编辑**。
2. **审批联动索引**：
   - 调用 `publish` 时，若开启审核（`DOCUMENT_REQUIRE_APPROVAL=true`），进入待审核状态，**暂不建索引**。
   - 只有审核员调用 `approve` 通过后，文档才变为 `Published (1)`，**此时才触发投递三管道索引**！
   - 若已发布文档再次修改提审，会先下架清理旧索引，审核通过后再建立新索引。

### 2. 改造流程与开发步骤
1. **PostgreSQL 建表与实体**：
   - 执行 SQL 创建 `kh_document_review` 表。
   - 创建 `DocumentReviewEntity`。
2. **状态机规范定义 (`document-status.ts`)**：
   - 定义 `DocumentStatus` 枚举与 `canPublishFrom`, `canEditContent`, `canArchive`, `canSubmitReview` 守卫函数。
3. **审核核心服务 (`DocumentReviewService`)**：
   - `submitForReview(documentId)`：提审校验，生成待审记录，置 `PendingReview`。
   - `approveReview(reviewId, reviewer...)`：标记通过，置 `Published`，**调用 `pipelinePublisher.afterPublish` 触发三管道索引**。
   - `rejectReview(reviewId, comment...)`：标记驳回与意见，置 `Draft`。
   - `listTasks()` 与 `getPendingCount()`：支持分页查询待审列表与角标计数。
4. **改造 Controller 与 Service**：
   - 在 `DocumentService.publish` 内部接入审核判断。
   - 新增端点：
     - `GET /documents/reviews/tasks`（待办列表）
     - `GET /documents/reviews/tasks/pending-count`（待办角标）
     - `POST /documents/reviews/tasks/:taskId/approve`（审核通过）
     - `POST /documents/reviews/tasks/:taskId/reject`（审核驳回）
     - `PUT /documents/:id/archive`（归档并清索引）
     - `PUT /documents/:id/save-draft`（下架并清索引）
     - `GET /documents/:id/reviews/history`（查看历史流转）

---

## v7 分支：JWT 用户认证与基于角色的权限控制 (RBAC)

### 1. 核心定位与业务场景
为全站提供统一身份认证与基于角色访问控制（RBAC），杜绝接口参数伪造身份或越权审核。

```text
                                  【客户端请求】
                                       │
                                       ▼
                     ┌───────────────────────────────────┐
                     │ 全局守卫 1: JwtAuthGuard          │
                     │ (校验 Authorization: Bearer Token) │
                     │  - 标记了 @Public() 的接口直接放行 │
                     └─────────────────┬─────────────────┘
                                       │ 校验通过，注入 req.user
                                       ▼
                     ┌───────────────────────────────────┐
                     │ 全局守卫 2: RolesGuard            │
                     │ (校验用户是否具备 @Roles(...) 权限)│
                     │  - 如审核接口要求 ROLE_REVIEWER   │
                     └─────────────────┬─────────────────┘
                                       │ 角色通过
                                       ▼
                              【业务 Controller】
          (@CurrentUser() 自动提取 authorId / reviewerId，无需前端传)
```

### 2. 核心改动点
1. **全局受保护与白名单机制**：
   - 默认所有接口均受 `JwtAuthGuard` 拦截，必须提供有效 Bearer Token。
   - 登录 (`POST /auth/login`)、注册 (`POST /auth/register`) 标注 `@Public()` 白名单。
2. **自动注入身份**：
   - 创建文档与上传解析时，`authorId` / `createBy` 由当前登录用户 Token 自动提供，防止前端恶意篡改。
3. **权限角色隔离**：
   - 审核员工作台（`/reviews/tasks`）、通过 (`approve`)、驳回 (`reject`) 接口强制打上 `@Roles('ROLE_REVIEWER', 'ROLE_ADMIN')` 守卫，普通用户访问直接响应 `403 Forbidden`。

### 3. 改造流程与开发步骤
1. **安装认证依赖**：
   ```bash
   pnpm add @nestjs/jwt @nestjs/passport passport passport-jwt bcryptjs
   pnpm add -D @types/passport-jwt @types/bcryptjs
   ```
2. **Postgres 建表与初始账号**：
   - 创建 `kh_user`（用户表，密码使用 bcrypt 哈希）。
   - 创建 `kh_role`（预置 `ROLE_ADMIN`、`ROLE_REVIEWER`、`ROLE_USER`）。
   - 创建 `kh_user_role`（用户与角色多对多映射）。
   - 初始化预置账号：`admin/123456`, `reviewer/123456`, `user/123456`。
3. **开发用户模块 (`src/user/`) 与角色常量**：
   - `src/common/constants/roles.ts`：定义常量编码。
   - `UserEntity`, `RoleEntity`, `UserRoleEntity`。
   - `UserService`：提供根据 username 查用户、校验密码与获取角色数组。
4. **开发 Auth 鉴权模块 (`src/auth/`)**：
   - `JwtStrategy`：提取请求头 `Authorization: Bearer <token>` 并解密为 `AuthUser`。
   - `JwtAuthGuard`：配合 `@Public()` 装饰器实现全局放行判定。
   - `RolesGuard`：配合 `@Roles()` 装饰器校验当前用户角色。
   - `@CurrentUser()`：自定义参数装饰器，直接获取 `req.user`。
   - `AuthService`：`login` 校验密码并生成 JWT。
   - `AuthController`：暴露 `/auth/login`, `/auth/register`, `/auth/me`。
5. **在 `AppModule` 注册全局守卫**：
   ```typescript
   providers: [
     { provide: APP_GUARD, useClass: JwtAuthGuard },
     { provide: APP_GUARD, useClass: RolesGuard },
   ]
   ```
6. **改造 `DocumentController`**：
   - `create` 与 `uploadAndParse` 接入 `@CurrentUser() user: AuthUser`，移除前端手填 `authorId`。
   - 审核相关接口加入 `@Roles(RoleCode.REVIEWER, RoleCode.ADMIN)` 守卫，自动绑定 `reviewerId = user.userId`。

---

## v8 分支：用户与角色全生命周期管理、Redis 缓存与邮件安全服务

### 1. 核心定位与业务场景
在 v7 基础登录与守卫之上，构建完整的企业级**用户/角色全生命周期管理后台 (User/Role Admin)**、**个人中心与统计**，并接入 **Redis 7.0 缓存层** 与 **SMTP 邮件发送服务**，提供**邮箱激活**与**验证码忘记密码重置**能力。

```text
                               【客户端请求】
                                     │
         ┌───────────────────────────┼───────────────────────────┐
         ▼                           ▼                           ▼
  1. 账户安全与邮件流            2. 用户管理 (User)          3. 角色管理 (Role)
  ┌──────────────────────┐    ┌──────────────────────┐    ┌──────────────────────┐
  │ - 邮箱激活 Token     │    │ - 管理员: 用户 CRUD   │    │ - 管理员: 角色 CRUD   │
  │ - 忘记密码: 6位验证码 │    │   (分页/启禁用/分角色) │    │   (列表/新增/改/删)   │
  │ - 邮件发送 (Nodemailer)│   │ - 个人中心:           │    │ - 绑定校验 (防止误删) │
  └──────────┬───────────┘    │   资料/修改密码/数据统计 │    └──────────────────────┘
             │                └──────────────────────┘
             ▼
     【Redis 7.0 缓存层】
     (存储 Token 24h / 验证码 10min)
```

### 2. 核心改动点
1. **Redis 缓存层引入**：
   - 接入 Redis 7.alpine 容器与 RedisInsight 可视化后台。
   - 封装全局 `RedisService`（提供 `get`, `set`, `setEx`, `del` 操作）。
2. **SMTP 邮件发送与账户安全 (`EmailService`)**：
   - 集成 `@nestjs-modules/mailer` 与 `nodemailer`。
   - **邮箱激活流 (`EmailActivationService`)**：配置 `REQUIRE_EMAIL_VERIFICATION=true` 时，新注册用户状态为未激活(0)，生成 24 小时有效的激活 Token 写入 Redis，发送激活链接邮件。
   - **忘记密码重置流 (`PasswordResetService`)**：输入邮箱获取 6 位数字验证码（Redis 10分钟有效期），校验验证码后完成新密码重置。
3. **角色管理全流程 (Role CRUD)**：
   - 管理员专用接口 (`@Roles(RoleCode.ADMIN)`)：角色列表、新增角色、修改角色信息。
   - **防误删保护机制**：删除角色前检查是否仍有用户绑定该角色，有绑定则拒绝删除。
4. **用户管理全流程 (User Admin & Profile)**：
   - **管理员工作台 (`UserController`)**：用户分页综合检索（状态/角色/关键字模糊匹配）、管理员直接新建用户并分配角色、启用/禁用用户、批量分配角色、重置用户密码、软删除用户。
   - **个人中心**：获取本人资料 (`/me/profile`)、修改姓名/头像、修改密码 (`/me/password` 校验原密码)、个人知识库数据统计 (`/me/stats` 统计名下文档数、已发布数、待审核数等)。

### 3. 改造流程与开发步骤
1. **安装依赖**：
   ```bash
   pnpm add ioredis @nestjs-modules/mailer nodemailer
   pnpm add -D @types/nodemailer
   ```
2. **Docker 与环境配置**：
   - 在 `docker-compose.yml` 中启动 `redis` (端口 6379) 与 `redisinsight` (端口 5540)。
   - 在 `.env` 中配置 `REDIS_HOST`, `REDIS_PORT`, `MAIL_HOST`, `MAIL_USER`, `MAIL_PASS` 等。
3. **封装全局 Redis 模块 (`src/redis/`)**：
   - 创建 `RedisService`（基于 ioredis 客户端封装，支持 `setEx` 过期时间写入）。
   - 创建 `RedisModule`（标记为 `@Global()` 并导出）。
4. **开发邮件与安全子服务 (`src/auth/`)**：
   - `email.service.ts`：发送 HTML 格式的激活邮件与密码重置验证码邮件。
   - `email-activation.service.ts`：生成并校验 Redis 中的激活 Token（24h）。
   - `password-reset.service.ts`：生成并消费 Redis 中的 6 位重置验证码（10min）。
5. **完善 AuthController 端点**：
   - `GET /auth/verify-email?token=...`（邮箱激活链接）。
   - `POST /auth/password/reset/send-code`（发送重置验证码）。
   - `POST /auth/password/reset`（重置密码）。
   - `POST /auth/logout`（登出）。
6. **开发角色服务与控制器 (`src/user/`)**：
   - `role.service.ts`：角色增删改查 + 用户绑定依赖检查。
   - `role.controller.ts`：前缀 `/roles`，全部路由受 `@Roles(RoleCode.ADMIN)` 保护。
7. **开发用户服务与控制器 (`src/user/`)**：
   - 创建 DTO：`QueryUserDto`, `CreateUserDto`, `UpdateUserDto`, `AssignRolesDto`, `ChangePasswordDto`, `ProfileDto`。
   - 扩展 `user.service.ts`：实现分页列表、状态变更、管理员重置密码、个人数据统计（文档数聚合）。
   - `user.controller.ts`：暴露管理员管理端点与普通用户个人中心端点。
8. **AppModule 注册 MailerModule**：
   - 在 `AppModule` 引入 `MailerModule.forRootAsync` 配置 SMTP 连接池。

---

## 快速联调与测试命令对照表

### 1. 登录认证与获取 Token
```bash
export BASE=http://localhost:3000

# 普通用户登录
USER_TOKEN=$(curl -s -X POST "$BASE/auth/login" \
  -H 'Content-Type: application/json' \
  -d '{"username":"user","password":"123456"}' | jq -r '.accessToken')

# 审核员登录
REVIEWER_TOKEN=$(curl -s -X POST "$BASE/auth/login" \
  -H 'Content-Type: application/json' \
  -d '{"username":"reviewer","password":"123456"}' | jq -r '.accessToken')

# 管理员登录
ADMIN_TOKEN=$(curl -s -X POST "$BASE/auth/login" \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"123456"}' | jq -r '.accessToken')
```

### 2. 角色管理测试 (管理员)
```bash
# 查询角色列表
curl -s "$BASE/roles/list" \
  -H "Authorization: Bearer $ADMIN_TOKEN" | jq

# 创建新角色
curl -s -X POST "$BASE/roles" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"roleName":"内容运营","roleCode":"ROLE_OPERATOR","description":"内容维护"}' | jq
```

### 3. 用户管理测试 (管理员)
```bash
# 分页查询用户（带关键字与角色筛选）
curl -s "$BASE/users?page=1&pageSize=10&keyword=李四" \
  -H "Authorization: Bearer $ADMIN_TOKEN" | jq

# 管理员创建用户并分配角色
curl -s -X POST "$BASE/users" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"username":"editor01","password":"123456","realName":"编辑小王","roleCodes":["ROLE_USER"]}' | jq

# 禁用用户
USER_ID='替换成用户 ID'
curl -s -X PUT "$BASE/users/${USER_ID}/status" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"status": 0}' | jq
```

### 4. 个人中心测试 (普通用户)
```bash
# 查询本人个人资料
curl -s "$BASE/users/me/profile" \
  -H "Authorization: Bearer $USER_TOKEN" | jq

# 查询本人知识库统计数据
curl -s "$BASE/users/me/stats" \
  -H "Authorization: Bearer $USER_TOKEN" | jq

# 修改本人密码
curl -s -X PUT "$BASE/users/me/password" \
  -H "Authorization: Bearer $USER_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"oldPassword":"123456","newPassword":"newpassword123"}' | jq
```

### 5. 密码重置流测试 (Redis 验证码)
```bash
# 1. 发送 6 位邮箱验证码（存 Redis 10分钟）
curl -s -X POST "$BASE/auth/password/reset/send-code" \
  -H 'Content-Type: application/json' \
  -d '{"email":"your_email@domain.com"}' | jq

# 2. 提交验证码与新密码
curl -s -X POST "$BASE/auth/password/reset" \
  -H 'Content-Type: application/json' \
  -d '{"email":"your_email@domain.com","code":"123456","newPassword":"newpassword666"}' | jq
```

### 6. 文档发布与审核流测试
```bash
# 上传创建草稿
DOC_RESP=$(curl -s -X POST "$BASE/documents/upload/parse" \
  -H "Authorization: Bearer $USER_TOKEN" \
  -F 'file=@./test-files/01-travel-expense-policy.pdf' \
  -F 'tags=差旅,SOP')
DOC_ID=$(echo $DOC_RESP | jq -r '.documentId')

# 普通用户提交审核
curl -s -X PUT "$BASE/documents/${DOC_ID}/publish" \
  -H "Authorization: Bearer $USER_TOKEN" | jq '{id, status}'

# 审核员审核通过（触发 RAG/Search/KG 索引）
TASK_ID=$(curl -s "$BASE/documents/reviews/tasks?status=pending" \
  -H "Authorization: Bearer $REVIEWER_TOKEN" | jq -r '.items[0].id')
curl -s -X POST "$BASE/documents/reviews/tasks/${TASK_ID}/approve" \
  -H "Authorization: Bearer $REVIEWER_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"reviewComment": "符合要求准予发布"}' | jq '{id, status, publishTime}'
```

### 7. 后台服务管理端验证
- **RedisInsight 可视化后台**：`http://localhost:5540`
- **RabbitMQ 消息队列面板**：`http://localhost:15672` (guest / guest)
- **ES 向量切片索引查询**：`GET /kh_chunk/_search`
- **ES 全文快照索引查询**：`GET /kh_document/_search`
- **Neo4j 知识图谱控制台**：`http://localhost:7474` (neo4j / 12345678)

---

## 8. 注册流程业务改造（国内主流邮箱验证码模式）

针对原有“先入库为未激活状态，后发邮件激活链接”容易被恶意滥用、产生未验证脏数据的问题，已优化为**国内主流的“先发验证码 -> 验证成功才入库”模式**：

### 核心改进点
1. **彻底杜绝无效垃圾数据**：
   - 只有当用户输入的 6 位验证码校验正确无误时，才会执行落库逻辑。
   - 用户入库后状态直接为激活状态（`status = 1, emailVerified = 1`），无缝即可登录。
2. **防刷与安全控制**：
   - Redis 缓存验证码 Key 命名：`email:register:code:${email}`。
   - **有效时间（TTL）**：10 分钟（600 秒）。
   - **防刷冷却机制**：同一邮箱 60 秒内禁止重复发送（校验 Redis 剩余 TTL > 540 秒时拦截请求）。
   - **防重复利用**：注册成功后，立即消费并删除 Redis 验证码。
3. **改造涉及文件清单**：
   - `src/auth/dto/auth.dto.ts`：新增 `SendRegisterCodeDto`；`RegisterDto` 将 `email` 与 `code`（6 位数字）设为必填。
   - `src/auth/register-code.service.ts`：实现基于 Redis 的验证码存储、防刷 TTL 查询、校验与删除。
   - `src/auth/email.service.ts`：新增 `sendRegisterCodeEmail(email, code)` 邮件模板。
   - `src/auth/auth.controller.ts`：新增开放端点 `POST /auth/register/send-code`。
   - `src/auth/auth.service.ts`：实现 `sendRegisterCode`（查重、防刷、生码、存 Redis、发邮件）与重构 `register`（先比对 Redis 验证码，成功后写入数据库）。
   - `src/auth/auth.module.ts`：在 providers 中注入 `RegisterCodeService`。
   - `curl-auth.md`：同步更新注册接口测试指南。

---

## 9. v8 -> v9 分支升级改造指南（RBAC 细粒度权限与团队 Team 模块）

### 9.1 改造背景与核心目标
在 v8 阶段，系统仅具备粗粒度的角色守卫（`ROLE_ADMIN` / `ROLE_REVIEWER` / `ROLE_USER`），无法支撑“菜单/按钮/接口级权限控制”以及“企业组织架构/团队协作”。
**v9 的核心目标**：
1. **细粒度权限控制（Permission RBAC）**：
   - 支持权限树（菜单、按钮、接口三类权限）。
   - 支持双重授权模型：**角色绑定权限（Role-Permission）** + **用户直接绑定特殊权限（User-Permission）**。
   - 实现 `@RequirePermission(...)` 装饰器与全局 `PermissionsGuard`，在 JWT 登录后自动汇聚用户的“角色权限 + 直接权限”，支持超级管理员自动放行。
2. **企业组织团队架构（Team 模块）**：
   - 支持无限级树形团队组织结构（`kh_team`）。
   - 支持团队成员与成员角色管理（`leader` / `member`）。

---

### 9.2 涉及变动的文件清单总览

| 模块 | 变更类型 | 文件路径 | 核心职责 |
|------|----------|----------|----------|
| **SQL 脚本** | 修改 | `init-scripts/postgresql/init.sql` | 新增 `kh_permission`, `kh_role_permission`, `kh_user_permission`, `kh_team`, `kh_team_member` 表及初始化数据 |
| **常量定义** | 新增 | `src/common/constants/permissions.ts` | 定义权限常量、权限类型枚举 `PermissionType`、管理员默认操作权限清单 |
| **Auth 模块** | 修改 | `src/auth/auth-user.interface.ts` | `AuthUser` 接口增加 `permissions: string[]` 字段 |
| **Auth 模块** | 新增 | `src/auth/decorators/require-permission.decorator.ts` | 声明式权限装饰器 `@RequirePermission(...perms)` |
| **Auth 模块** | 新增 | `src/auth/permissions.guard.ts` | 细粒度权限校验守卫（优先级在 JWT 守卫之后） |
| **Auth 模块** | 修改 | `src/auth/auth.module.ts` | 注册 `PermissionsGuard` 为全局 `APP_GUARD` |
| **User 模块** | 新增 | `src/user/entities/permission.entity.ts` | 权限实体映射 (`kh_permission`) |
| **User 模块** | 新增 | `src/user/entities/role-permission.entity.ts` | 角色-权限关联实体 (`kh_role_permission`) |
| **User 模块** | 新增 | `src/user/entities/user-permission.entity.ts` | 用户-权限关联实体 (`kh_user_permission`) |
| **User 模块** | 新增 | `src/user/dto/permission.dto.ts` | 权限 CRUD、分页查询、角色/用户分配权限入参 DTO |
| **User 模块** | 新增 | `src/user/permission.service.ts` | 权限树组装、权限分配逻辑、用户多源权限聚合算法 |
| **User 模块** | 新增 | `src/user/permission.controller.ts` | 暴露 `/permissions` 路由（CRUD、树形接口、分页） |
| **User 模块** | 修改 | `src/user/user.service.ts` | 注入 `PermissionService`，生成 `AuthUser` 时聚合角色权限与直接权限 |
| **User 模块** | 修改 | `src/user/user.controller.ts` | 增加用户直接权限查询与分配端点 |
| **User 模块** | 修改 | `src/user/role.controller.ts` | 增加角色权限查询与分配端点 |
| **User 模块** | 修改 | `src/user/user.module.ts` | 注册 3 个新 Entity、Service 与 Controller，并导出 `PermissionService` |
| **Team 模块** | 新建目录 | `src/team/entities/team.entity.ts` | 团队实体映射 (`kh_team`) |
| **Team 模块** | 新建 | `src/team/entities/team-member.entity.ts` | 团队成员实体 (`kh_team_member`) |
| **Team 模块** | 新建 | `src/team/dto/team.dto.ts` | 团队 CRUD、成员增删 DTO |
| **Team 模块** | 新建 | `src/team/team.service.ts` | 团队树构造、团队管理及成员管理业务逻辑 |
| **Team 模块** | 新建 | `src/team/team.controller.ts` | 暴露 `/teams` 路由端点 |
| **Team 模块** | 新建 | `src/team/team.module.ts` | 封装 Team 模块 |
| **主模块** | 修改 | `src/app.module.ts` | 注册 Team 实体并在 `imports` 中引入 `TeamModule` |
| **文档** | 新增 | `curl-rbac.md` | RBAC 细粒度权限及团队模块的完整 curl 测试指令集合 |

---

### 9.3 核心设计实现细节

#### 1. 权限树与多源权限聚合逻辑
用户拥有的最终权限编码列表 = **所属所有角色的权限集合 ∪ 用户被直接赋予的特殊权限集合**：
```ts
// src/user/permission.service.ts 核心算法
async getUserPermissionCodes(userId: string): Promise<string[]> {
  // 1. 查询用户直接分配的权限
  const directPerms = await this.userPermRepo.find({ where: { userId } });
  
  // 2. 查询用户所属角色分配的权限
  const userRoles = await this.userRoleRepo.find({ where: { userId } });
  const roleIds = userRoles.map(r => r.roleId);
  const rolePerms = roleIds.length > 0 
    ? await this.rolePermRepo.find({ where: { roleId: In(roleIds) } }) 
    : [];

  // 3. 去重合并权限 ID，并批量拉取启用状态的 permission_code
  const allPermIds = Array.from(new Set([...directPerms.map(p => p.permissionId), ...rolePerms.map(p => p.permissionId)]));
  if (!allPermIds.length) return [];

  const entities = await this.permRepo.find({
    where: { id: In(allPermIds), status: 1, deleted: false },
    select: [permissionCode],
  });
  return entities.map(e => e.permissionCode);
}
```

#### 2. PermissionsGuard 声明式守卫
在每个需要细粒度权限保护的 Controller 方法上添加 `@RequirePermission(system:user)`：
- 若用户包含 `ROLE_ADMIN` 角色，守卫自动放行（超级管理员具备全局通配特权）。
- 否则检查 `request.user.permissions` 是否包含该方法所需的任意一个权限码。
- 未命中的直接抛出 `ForbiddenException(权限不足)`。

---

## 10. v9 -> v10 分支升级改造指南（全文检索与知识图谱服务化、异步管线全量索引与操作人审计）

### 10.1 改造背景与核心目标
在 v9 阶段，系统具备了 RBAC 细粒度权限控制与组织架构，但存在以下痛点：
1. **ES 搜索与 Neo4j 图谱未服务化**：写入了数据却没有对外的查询/检索 API，前端无法使用搜索和图谱可视化。
2. **MQ 索引消息过大与正文截断**：之前发布文档时将正文前 1000 字塞进 MQ 消息中，既导致 MQ 消息体庞大，又导致长文章全文无法被完整检索。
3. **审计漏洞**：之前接口允许前端自行传入 `authorId`、`createBy` 等，容易造成越权冒用。

**v10 的核心目标**：
1. **全新暴露 `SearchModule`**：提供 `POST /search` 接口，基于 Elasticsearch IK 中文分词（写入 `ik_max_word`，检索 `ik_smart`）与多字段加权匹配（`title^3`, `summary^2`, `content`），支持关键词搜索与 `<em>` 高亮片段。
2. **全新暴露 `GraphModule`**：提供 `GET /graph/search`、`GET /graph/nodes`、`GET /graph/edges` 接口，支持 Neo4j 实体、文档、切片节点查询与跨文档关联网络查询。
3. **异步管线与 MQ 消息瘦身重构**：MQ 消息仅投递 `documentId`，由消费者异步从 Postgres + Mongo 读取完整正文入库 ES，实现“零截断全量索引 + MQ 轻量化”。
4. **安全与操作人审计强化**：DTO 移除前端传入的 `authorId` / `createBy`，统一从 JWT 登录态自动获取并记录 `updateBy`，结合 `@RequirePermission()` 实施细粒度权限校验。

---

### 10.2 涉及变动的文件清单总览

| 模块分类 | 变更类型 | 文件路径 | 核心职责 |
| :--- | :---: | :--- | :--- |
| **常量与 SQL** | 修改 | `src/common/constants/permissions.ts` | 新增 `PermissionCode` 常量字典（包含 `search` 权限码） |
| | 修改 | `init-scripts/postgresql/init.sql` | 为普通用户与审核员角色追加搜索及文档编辑权限 |
| **检索模块** | 新建 | `src/search/dto/search.dto.ts` | 全文搜索请求 DTO（关键词、分页、分类/作者过滤） |
| | 新建 | `src/search/search.controller.ts` | 暴露 `POST /search` 端点，受 `@RequirePermission(PermissionCode.search)` 保护 |
| | 新建 | `src/search/search.module.ts` | 封装检索模块，引入 `PipelineModule` |
| **图谱模块** | 新建 | `src/graph/dto/graph-query.dto.ts` | 图谱节点、边与关键字搜索请求 DTO |
| | 新建 | `src/graph/graph.controller.ts` | 暴露 `GET /graph/search`、`/nodes`、`/edges` 端点 |
| | 新建 | `src/graph/graph.module.ts` | 封装图谱模块，引入 `PipelineModule` |
| **管线引擎** | 修改 | `src/pipeline/search-index.service.ts` | 实现 `searchDocuments` 高亮多字段打分检索算法，配置 IK 中文分析器 |
| | 修改 | `src/pipeline/graph-build.service.ts` | 实现 `listNodes`、`listEdges`、`searchGraph` 查询 Neo4j 知识实体与关联关系 |
| | 修改 | `src/pipeline/pipeline.orchestrator.ts` | 消费端重构为根据 `documentId` 自动聚合 Postgres 元数据与 Mongo 正文 |
| | 修改 | `src/pipeline/pipeline.module.ts` | 导出 `EmbeddingService` 供外部可能调用 |
| **MQ 异步消息** | 修改 | `src/mq/messages/pipeline.messages.ts` | `SearchIndexMessage` 结构精简，移除直接内嵌的 `document` 快照 |
| | 修改 | `src/mq/document-pipeline.publisher.ts` | `triggerSearchIndex` 仅投递 `documentId`，移除 1000 字正文截断限制 |
| | 修改 | `src/mq/document-pipeline.consumer.ts` | 调整参数调用消费逻辑 |
| **文档模块** | 修改 | `src/document/dto/create-document.dto.ts` | 移除前端传入的 `authorId`, `createBy` |
| | 修改 | `src/document/dto/update-document.dto.ts` | 移除前端传入的 `updateBy` |
| | 修改 | `src/document/dto/upload-parse.dto.ts` | 移除解析表单传入的作者与创建人字段 |
| | 修改 | `src/document/document.service.ts` | 方法入参传入 `actor: AuthUser`，发布/删除/更新自动审计操作人，移除正文冗余传参 |
| | 修改 | `src/document/document-review.service.ts` | 审核流记录操作人员 ID |
| | 修改 | `src/document/document.controller.ts` | 端点补充 `@RequirePermission()` 细粒度权限控制，从当前用户注入 `actor` |
| **全局主模块** | 修改 | `src/app.module.ts` | 注册引入 `SearchModule` 与 `GraphModule` |
| **测试文档** | 新建 | `curl-read.md` | 全流程：上传 PDF -> 审核发布 -> MQ 异步入库 -> ES 全文搜索与 Neo4j 图谱检索 |

---

## 11. v10 -> v11 分支升级改造指南（企业级 Hybrid RAG 混合检索、文本重排 Reranker 与智能问答 Chat）

### 11.1 改造背景与核心目标
在 v10 阶段，系统具备了基于 ES 的“整篇文档全文搜索”与基于 Neo4j 的“图谱检索”，但**尚未形成面向知识问答的端到端 RAG 闭环**：
1. **单一检索召回率低**：仅靠向量检索（Dense）容易漏掉精确的专有名词、错误码、工单号；仅靠关键词检索（Sparse）无法理解同义词和语义关联。
2. **缺乏二次精排**：粗排检索出的块分数不在同一尺度，直接塞给 LLM 容易造成“迷失在中间（Lost in the middle）”和幻觉。
3. **缺乏智能回答与精准引用溯源**：前端需要问答结果，同时必须知道回答每一句话引自哪个文档的哪个段落。

**v11 的核心目标**：
1. **实现 Dual-Channel 混合检索（Hybrid Search）**：
   - 稠密检索：`knnSearch` 基于 `kh_chunk` 索引的 `dense_vector`（1024 维）做余弦相似度（Cosine）召回。
   - 稀疏检索：`keywordSearch` 基于 `kh_chunk` 的正文与标题做 BM25 词法召回（IK 中文分词）。
   - 粗排融合：基于 **RRF（Reciprocal Rank Fusion 倒数排名融合算法）** 无量纲融合双路排名，得出最优候选集。
2. **集成 Cross-Encoder 文本重排（RerankerService）**：
   - 接入工业界主流的文本重排服务（如 DashScope `qwen3-rerank`），对 RRF 候选块打出绝对相关度评分（0~1）。
   - 内置平滑降级：在未配置 API Key 或网络波动时，自动回退到 RRF 得分排序，保证高可用。
3. **RAG 智能对话与可信引用（AiChatService）**：
   - 组装知识上下文，注入 Prompt 约束大模型“仅依据提供的材料回答，不知则言不知”；
   - 自动在回答句子结尾标注资料编号（如 `[1]`, `[2]`）；
   - 正则自动抽取引用标记，过滤出真实被参考的段落切片作为溯源信息返回。

---

### 11.2 涉及变动的文件清单总览

| 模块分类 | 变更类型 | 文件路径 | 核心职责 |
| :--- | :---: | :--- | :--- |
| **管道层类型** | 修改 | `src/pipeline/types/pipeline.types.ts` | 新增 `ChunkHit` 检索命中结果接口 |
| **向量检索服务** | 修改 | `src/pipeline/vector-index.service.ts` | 实现 `keywordSearch`、`knnSearch`、`searchHybrid`、`rrfFuse`；`kh_chunk` 启用 IK 分词 |
| **文档检索服务** | 修改 | `src/pipeline/search-index.service.ts` | 索引初始化逻辑微调 |
| **AI 模块 DTO** | 新建 | `src/ai/dto/chat.dto.ts` | RAG 问答请求入参（`content`, `topK`） |
| | 新建 | `src/ai/dto/rag-search.dto.ts` | 仅混合检索不问答请求入参（`query`, `topK`） |
| **AI 重排服务** | 新建 | `src/ai/reranker.service.ts` | 接入 `qwen3-rerank` 文本重排，支持多 Key 兼容与自动降级 |
| **AI 检索服务** | 新建 | `src/ai/hybrid-retrieval.service.ts` | 编排查询向量化、ES 双路混合召回、RRF 融合与重排切片 |
| **AI 问答服务** | 新建 | `src/ai/ai-chat.service.ts` | 知识上下文拼装、LangChain 提示词驱动、回答生成与引用溯源提取 |
| **AI 控制器** | 新建 | `src/ai/ai.controller.ts` | 暴露 `POST /rag/search` 与 `POST /ai/chat` 端点 |
| **AI 模块封装** | 新建 | `src/ai/ai.module.ts` | 组装 AI 模块依赖，引入 `PipelineModule` |
| **全局主模块** | 修改 | `src/app.module.ts` | 引入并注册 `AiModule` |
| **测试测试集** | 新建 | `test-files/rag-canary.json` | 灰度发布测试文档 |
| | 新建 | `test-files/rag-onboarding.json` | 入职指南测试文档 |
| | 新建 | `test-files/rag-incident.json` | 故障应急测试文档 |
| | 新建 | `test-files/rag-visibility.json` | 知识库可见性测试文档 |
| **测试文档** | 新建 | `curl-rag.md` | 多文档批量发布、RAG 混合检索验证、智能问答测试文档 |

---

## 十二、从 v11 到 v12：知识图谱全景分析与前端大屏可视化（Graph Overview & CORS）

### 12.1 架构演进与核心目标
在 v11 完成了 RAG 混合检索与引用溯源问答之后，v12 聚焦于**知识图谱全景检索、多维统计聚合与前端力导向图可视化大屏支撑**：
1. **全局启用 CORS 跨域支持**：
   - 在应用入口 `src/main.ts` 中配置 `app.enableCors({ origin: true, credentials: true })`，打通前端知识图谱大屏与前端独立站点的跨域调用。
2. **文档标签与图谱双向联动**：
   - 在文档图谱构建阶段（`buildDocumentGraph`），将 `KnowledgeDocument` 节点的 `tags` 属性同步写入 Neo4j，支持后续基于多标签切分、聚类与关联。
3. **高性能全景图检索与多维聚合（getOverview）**：
   - **多条件联合过滤**：支持关键词匹配（文档标题/摘要/标签/实体名称/描述）、实体类型过滤（`entityType`）、时间范围限定（`from` ~ `to`）和文档拉取条数控制（`docLimit`，默认 24，最大 80）。
   - **全库宏观统计（stats）**：分段 `OPTIONAL MATCH ... WITH` 计算文档数、实体数、RELATED_TO 关联边数、MENTIONS 提及关系数，并聚合各实体类型的分布占比。
   - **Top 核心实体与最近更新看板**：
     - 计算被提及次数（度数 degree）最高的 Top 5 核心实体；
     - 检索最新更新的 8 篇文档节点作为最近动态。
   - **三元组与实体关联局部诱导子图构建**：
     - 构造三类画布节点：`document`（文档节点）、`entity`（实体节点）、`tag`（标签节点）；
     - 构造三类边：`mentions`（文档提及实体）、`tagged`（文档标注标签）、`related`（仅查询画布上实体之间的 `RELATED_TO` 边，上限 400，避免拉取全库边导致前端力导向图崩溃）。

---

### 12.2 涉及变动的文件清单总览

| 模块分类 | 变更类型 | 文件路径 | 核心职责 |
| :--- | :---: | :--- | :--- |
| **全局入口** | 修改 | `src/main.ts` | 开启 `app.enableCors` 跨域支持 |
| **图谱模块 DTO** | 修改 | `src/graph/dto/graph-query.dto.ts` | 新增 `GraphOverviewDto` 查询参数类 |
| **图谱控制器** | 修改 | `src/graph/graph.controller.ts` | 新增 `GET /graph/overview` 全景接口 |
| **图谱构建服务** | 修改 | `src/pipeline/graph-build.service.ts` | 节点增加 `tags` 写入，实现 `getOverview` 全景多维检索与统计方法 |


---

## 十三、从 v12 到 v13：RAG 智能对话会话历史管理与持久化（Session & Message Persistence）

### 13.1 架构演进与核心目标
在 v12 支持知识图谱全景可视化的基础上，v13 针对企业知识库智能问答场景，实现了**对话会话持久化、多轮历史回溯与用户专属会话管理**：
1. **关系型数据库结构扩展（PostgreSQL + TypeORM）**：
   - 新增 `kh_ai_session`（会话表）：记录会话 ID、用户 ID、会话标题、创建与更新时间，建有 `(user_id, updated_at DESC)` 联合索引支撑高效分页；
   - 新增 `kh_ai_message`（消息表）：关联 `session_id`（外键级联删除），记录 `role`（user/assistant）、`content`、`sources`（JSONB 存储引用溯源列表）与创建时间。
2. **自动化开会话与智能标题提取（appendTurn）**：
   - 用户发送问题时若未传入 `sessionId`，后端自动生成雪花 ID 新建会话；
   - 首问自动截取问题前 30 个字符作为会话标题，无需用户繁琐手动起名；
   - 每次对话更新 `session.updatedAt`，保证前端会话侧边栏按最近活跃时间排序。
3. **完整的会话生命周期 API**：
   - 提供会话分页列表、新建空白会话、会话重命名、删除会话（级联清除消息）、获取会话全量消息流等完整 CRUD 接口；
   - 数据层面通过 `@CurrentUser()` 强校验 `userId`，会话隔离安全可靠。

---

### 13.2 涉及变动的文件清单总览

| 模块分类 | 变更类型 | 文件路径 | 核心职责 |
| :--- | :---: | :--- | :--- |
| **数据库 DDL** | 修改 | `init-scripts/postgresql/init.sql` | 增加 `kh_ai_session` 与 `kh_ai_message` 建表及索引语句 |
| **类型定义** | 新建 | `src/ai/chat.types.ts` | 抽取 `ChatSource` 引用溯源条目通用接口 |
| **持久化实体** | 新建 | `src/ai/entities/ai-session.entity.ts` | TypeORM 映射 `kh_ai_session` 实体 |
| | 新建 | `src/ai/entities/ai-message.entity.ts` | TypeORM 映射 `kh_ai_message` 实体，含 JSONB sources |
| **数据传输对象** | 修改 | `src/ai/dto/chat.dto.ts` | `ChatDto` 扩展可选字段 `sessionId?: string` |
| | 新建 | `src/ai/dto/session.dto.ts` | 新增 `QuerySessionDto`、`CreateSessionDto`、`UpdateSessionDto` |
| **全局主模块** | 修改 | `src/app.module.ts` | 在 `TypeOrmModule` 中注册两个 AI 实体 |
| **会话管理服务** | 新建 | `src/ai/chat-session.service.ts` | 实现会话列表、创建、重命名、删除、消息查看与自动落库 |
| **AI 对话服务** | 修改 | `src/ai/ai-chat.service.ts` | 对接 `ChatSessionService`，支持关联用户与会话落库，返回 `sessionId` |
| **AI 控制器** | 修改 | `src/ai/ai.controller.ts` | `POST /ai/chat` 注入当前用户；增加会话 CRUD 系列端点 |
| **AI 模块封装** | 修改 | `src/ai/ai.module.ts` | 声明并注入 `ChatSessionService` 提供者 |


---

## 十四、从 v13 到 v14：流式 Agent 对话（UI Message Stream）、联网搜索、思考过程透传与 Rerank 阈值过滤

### 14.1 架构演进与核心目标
在 v13 完成 RAG 问答会话与消息持久化之后，v14 重点将问答链路升级为面向前端 `useChat` 的**流式 Agent 对话协议**，并补齐联网兜底搜索、思考过程透传与重排分数阈值过滤：

1. **引入 Vercel AI SDK 与 LangChain Agent 流式适配**：
   - 新增依赖 `ai`（`^7.0.93`）、`@ai-sdk/langchain`（`^3.0.93`）、`langchain`（`^1.5.10`），升级 `@langchain/core`（`^1.2.5` → `^1.2.9`）。
   - 通过 `createAgent` + `modelCallLimitMiddleware({ runLimit: 4, exitBehavior: 'end' })` 限制单次调用最多触发 4 次模型调用，防止工具循环失控，超限时正常结束而非抛错。
   - 使用 `createUIMessageStream` + `pipeUIMessageStreamToResponse` 输出 UI Message Stream 协议，在 `execute` 内先下发 `data-session`、`data-status`、`data-retrieve`、`data-sources`、`source-document` 事件，再 `merge` `toUIMessageStream(mapReasoningStream(...), { sendStart: false, sendFinish: false })`。
2. **DashScope 思考过程（Reasoning）兼容透传**：
   - `ChatOpenAI` 默认开启 `enable_thinking: true`（由环境变量 `LLM_ENABLE_THINKING` 控制，代码逻辑为 `!== 'false'` 即开启，不设置时也默认开启），同时设置 `streamUsage: false`。
   - 编写 `mapReasoningStream` / `attachDashScopeReasoning`，递归查找 `additional_kwargs.reasoning_content` 并改写为 `@ai-sdk/langchain` 识别的 `additional_kwargs.reasoning.summary`，使用 `seen: Set` 防止循环引用。
3. **联网搜索工具（Bocha Web Search）**：
   - 新增 `WebSearchService` 对接 `https://api.bochaai.com/v1/web-search`，注册为 Agent 的 `web_search` tool；当 `BOCHA_API_KEY` 未配置、HTTP 非 200 或返回码非 200 时，返回结构化 `error` 文案而不抛出未捕获异常。
4. **Rerank 响应兼容与分数阈值过滤**：
   - `RerankerService` 同时兼容 `body.output?.results` 与顶层 `body.results`。
   - `HybridRetrievalService` 改为对全部 RRF 候选（`fused.length`）做 rerank，再按 `RAG_MIN_SCORE`（默认 `0.4`，`0` 表示不过滤）过滤低相关度块后截取 `topK`；RRF 降级时不生效。
5. **流式会话标题更新与落库**：
   - `ChatSessionService` 新增 `touchTitle`，在会话仍为默认标题 `新对话` 时用首问覆盖。
   - `AiStreamService` 在 `onFinish` 中从 `responseMessage.parts` 提取文本并匹配 `[n]` 引用编号（未匹配到时保存空数组 `[]`，与非流式 `AiChatService` 回退全部召回的行为不同），调用 `appendTurn` 落库。
   - **当前边界说明**：`streamChat` 目前仅提取 `messages` 中最后一条用户文本（`lastUserText`）传入 Agent，并未将历史对话轮次送给模型；且 `ChatStreamDto` 需对 `useChat` 额外字段（如 `id`、`trigger`、`messageId`）显式声明 `@Allow()`，以兼容全局 `forbidNonWhitelisted: true` 校验。

---

### 14.2 涉及变动的文件清单总览

| 模块分类 | 变更类型 | 文件路径 | 核心职责 |
| :--- | :---: | :--- | :--- |
| **环境配置** | 修改 | `.env.example` | 新增 `RAG_MIN_SCORE`、`LLM_ENABLE_THINKING`、`BOCHA_API_KEY` 配置说明 |
| **依赖管理** | 修改 | `package.json`、`pnpm-lock.yaml` | 新增 `ai`、`@ai-sdk/langchain`、`langchain`，升级 `@langchain/core` |
| **检索重排优化** | 修改 | `src/ai/reranker.service.ts` | 兼容顶层 `body.results` 响应结构 |
| | 修改 | `src/ai/hybrid-retrieval.service.ts` | 全量 rerank 后按 `RAG_MIN_SCORE` 过滤再截断 `topK` |
| **联网搜索服务** | 新建 | `src/ai/web-search.service.ts` | 封装 Bocha Web Search API 与错误提示返回 |
| **流式请求 DTO** | 新建 | `src/ai/dto/chat-stream.dto.ts` | 校验 `useChat` 请求体，放行额外协议字段 |
| **会话管理服务** | 修改 | `src/ai/chat-session.service.ts` | 新增 `touchTitle` 方法，默认标题时用首问覆盖 |
| **流式 Agent 服务** | 新建 | `src/ai/ai-stream.service.ts` | 编排 RAG 检索、LangChain Agent、联网工具、思考内容转换、UI Message Stream 输出与 `onFinish` 落库 |
| **AI 控制器** | 修改 | `src/ai/ai.controller.ts` | 新增 `POST /ai/chat/stream` 流式端点（使用 `@Res()`） |
| **AI 模块封装** | 修改 | `src/ai/ai.module.ts` | 注册 `AiStreamService` 与 `WebSearchService` |

---

### 14.3 环境变量新增清单

| 变量名 | 默认值/示例 | 说明 |
| :--- | :--- | :--- |
| `RAG_MIN_SCORE` | `0.4` | rerank 相关度下限（0–1）；设为 `0` 表示不过滤；RRF 降级时不生效 |
| `LLM_ENABLE_THINKING` | 未设置时代码默认开启 | 设为 `'false'` 时关闭 `enable_thinking` |
| `BOCHA_API_KEY` | 空（可选） | Bocha 联网搜索 Key；不配置时 `web_search` 返回提示信息 |


---

## 十五、从 v14 到 v15：文档级可见性权限隔离全链路打通（Document ACL & Multi-Store Visibility）

### 15.1 架构演进与核心目标
在 v14 完成流式 Agent 对话之后，v15 围绕**“公开 ∪ 所在团队（含担任负责人的团队） ∪ 自己写的；管理员 / 审核员不限制”**这一核心权限模型，打通了认证、团队、文档 CRUD、审批、全文检索（ES `kh_document`）、混合检索/RAG（ES `kh_chunk`）与知识图谱（Neo4j）全链路的数据可见性隔离：

1. **统一权限模型与工具模块（`src/document/document-access.ts`）**：
   - 定义 `DocumentAccessScope` 与 `accessFromUser(user)`（`ADMIN` / `REVIEWER` 为 `unrestricted: true`）。
   - 提供读写校验函数：`canReadDocument`（未发布仅作者/管理员/审核员可读；已发布按公开/团队判断）、`canWriteDocument`（仅作者或 `ADMIN` 可写/删/发布/归档/提审）。
   - 提供 ES filter 生成器：`esVisibilityFilter` 与 `wrapEsQuery`，区分 `kh_document`（camelCase：`isPublic` / `authorId` / `teamId`）与 `kh_chunk`（snake_case：`is_public` / `author_id` / `team_id`），相关性放 `must`、权限放 `filter`，不影响打分。
   - 提供 Neo4j Cypher 辅助：`neo4jAccessParams` 与 `neo4jDocumentAccessWhere`。
2. **用户态携带团队集合与团队接口收敛**：
   - `AuthUser` 新增 `teamIds: string[]`。
   - `TeamService` 新增 `listAccessibleTeamIds`（成员表 ∪ 担任 `leaderId` 的未软删团队，统一转字符串去重）与 `listMine`。
   - `UserModule` 引入 `TeamModule`，`UserService.toAuthUser` 改为 `async` 并填充 `teamIds`。
   - `TeamController` 将 `@Roles(RoleCode.ADMIN)` 从类级别下沉到各个管理端点，`GET /teams/tree` 改为需管理员与 `system:team` 权限，新增 `GET /teams/mine`（登录即可）。
   - `RolesGuard` 补充 `@Public()` 放行判断，避免公共接口被角色守卫误拦截。
3. **文档与审核写权限 + 列表/详情读权限**：
   - `DocumentController` 的 `findAll` 与 `findOne` 传入 `@CurrentUser() user`。
   - `DocumentService` 列表查询按可见性拼装 SQL 条件；详情按 `canReadDocument` 校验；`update` / `publish` / `archive` / `saveAsDraft` / `remove` 及 `DocumentReviewService.submitReview` 按 `canWriteDocument` 校验。
   - **轻量级可见性同步**：`DocumentModule` 引入 `PipelineModule`；已发布文档只修改 `isPublic` 或 `teamId` 时（即使在 `requireApproval=true` 需审核模式下），立刻调用 `PipelineOrchestrator.updateVisibility(doc)` 同步三套索引，**不重跑 embedding 与实体抽取**。
4. **三套索引存储同步写入、Mapping 兼容与查询过滤**：
   - **ES `kh_document`（`SearchIndexService`）**：启动时调用 `ensureVisibilityMapping()` 补字段；支持 `updateVisibility`（`es.update`）；`searchDocuments` 注入 `scope` 过滤。
   - **ES `kh_chunk`（`VectorIndexService`、`ChunkingService`、`PipelineOrchestrator`、`pipeline.types.ts`）**：`DocumentChunk` 新增 `isPublic`；启动时补 `is_public` / `author_id` / `team_id` mapping；`updateVisibility` 使用 `updateByQuery` + Painless 脚本批量刷新；`keywordSearch`（`wrapEsQuery`）与 `knnSearch`（`knn.filter`）同时过滤。
   - **Neo4j（`GraphBuildService`）**：`KnowledgeDocument` 节点写入 `teamId`、`isPublic`；新增 `updateVisibility`；`listNodes`、`listEdges`、`searchGraph`、`getOverview`（含统计、类型分布、Top 5、最近文档、主查询与实体补查）全面接入 `neo4jDocumentAccessWhere`。
5. **RAG 与图谱接口透传当前用户**：
   - `SearchController`、`AiController`（`POST /rag/search`）、`AiChatService`、`AiStreamService`、`HybridRetrievalService`（未传 `user` 时默认按空权限受限处理，不放开全库）、`GraphController`（4 个接口）统一透传当前用户 / `DocumentAccessScope`。

> **存量数据提醒**：已有索引中的旧文档不会因 `putMapping` 自动补齐 `isPublic` / `is_public` / `teamId` / `team_id` 字段值；迁移后需对存量已发布文档重新发布或触发一次可见性更新，否则普通用户在检索、RAG 与图谱中可能看不到这些旧文档。

---

### 15.2 涉及变动的文件清单总览（共 23 个代码文件 + 4 个 PDF 测试文件）

| 模块分类 | 变更类型 | 文件路径 | 核心职责 |
| :--- | :---: | :--- | :--- |
| **认证与守卫** | 修改 | `src/auth/auth-user.interface.ts` | `AuthUser` 新增 `teamIds: string[]` |
| | 修改 | `src/auth/roles.guard.ts` | 支持 `@Public()` 装饰器直接放行 |
| **团队与用户** | 修改 | `src/team/team.service.ts` | 新增 `listAccessibleTeamIds`、`listMine` |
| | 修改 | `src/team/team.controller.ts` | 角色注解下沉至管理端点，新增 `GET /teams/mine` |
| | 修改 | `src/user/user.module.ts` | 引入 `TeamModule` |
| | 修改 | `src/user/user.service.ts` | `toAuthUser` 改为 `async` 并注入 `teamIds` |
| **文档可见性** | 新建 | `src/document/document-access.ts` | 统一读写权限校验、ES filter 与 Neo4j Cypher 辅助 |
| | 修改 | `src/document/document-review.service.ts` | 提交审核增加 `canWriteDocument` 校验 |
| | 修改 | `src/document/document.controller.ts` | `findAll` / `findOne` 传入 `@CurrentUser()` |
| | 修改 | `src/document/document.module.ts` | 引入 `PipelineModule` |
| | 修改 | `src/document/document.service.ts` | 列表/详情读过滤、写操作断言、可见性变更即时同步 |
| **管线与检索** | 修改 | `src/pipeline/types/pipeline.types.ts` | `DocumentChunk` 新增 `isPublic?: boolean` |
| | 修改 | `src/pipeline/chunking.service.ts` | 分块元数据透传 `isPublic` |
| | 修改 | `src/pipeline/pipeline.orchestrator.ts` | 新增 `updateVisibility`；透传 `isPublic` / `teamId` |
| | 修改 | `src/pipeline/search-index.service.ts` | `ensureVisibilityMapping`、`updateVisibility`、查询过滤 |
| | 修改 | `src/pipeline/vector-index.service.ts` | `ensureVisibilityMapping`、`updateVisibility`、BM25 与 kNN 过滤 |
| | 修改 | `src/search/search.controller.ts` | 全文检索传入 `accessFromUser(user)` |
| **AI 与图谱** | 修改 | `src/ai/hybrid-retrieval.service.ts` | 接收 `user?: AuthUser` 并构造 `scope`（缺省受限） |
| | 修改 | `src/ai/ai-chat.service.ts` | 调用检索时传入 `user` |
| | 修改 | `src/ai/ai-stream.service.ts` | 调用检索时传入 `user` |
| | 修改 | `src/ai/ai.controller.ts` | `POST /rag/search` 传入 `@CurrentUser()` |
| | 修改 | `src/graph/graph.controller.ts` | 4 个图谱接口统一传入 `accessFromUser(user)` |
| | 修改 | `src/pipeline/graph-build.service.ts` | 节点写入可见性属性、新增 `updateVisibility`、全查询接入权限过滤 |
| **测试文件** | 新增 | `test-files/03~06-*.pdf`（4 个 PDF） | 可见性与多文档测试样本（信息安全/采购/数据分级/考勤 SOP） |


---

## 十六、从 v15 到 v16：多轮对话记忆体系（短期热窗口 + Mem0 长期记忆 + 检索改写 + 摘要压缩）

### 16.1 架构演进与核心目标
在 v15 打通文档级可见性权限隔离之后，v16 正式补齐了**真正的多轮上下文问答与记忆体系**，覆盖短期工作记忆、跨会话长期记忆、追问指代消解与 Agent 历史摘要压缩：

1. **对话短期记忆（Redis 热窗口 + Postgres 回填，`ChatShortMemoryService`）**：
   - 仅存 `HumanMessage` / `AIMessage` 原文（不含检索资料、思考与 Mem0 系统消息），通过 LangChain `mapChatMessagesToStoredMessages` / `mapStoredMessagesToChatMessages` 序列化至 Redis。
   - 默认 TTL `86400s`、窗口上限 `20` 条、前缀 `kh:chat`；key 格式 `${keyPrefix}:${userId}:${sessionId}:messages`。
   - Redis miss 或故障时从 `ChatSessionService.listRecentMessages` 回填并重新写入 Redis（TTL 到期不丢历史）。
2. **对话长期记忆（Mem0 双层隔离，`ChatLongMemoryService`）**：
   - 新增依赖 `mem0ai`（`^3.1.8`）；未配置 `MEM0_API_KEY` 时自动跳过，不影响正常问答。
   - 使用结构化输出分类器判断本轮是否需要写入：
     - **user 层（跨会话）**：身份、岗位、团队自称、回答偏好、持久约束（`userId` 维度）。
     - **session 层（仅当前会话）**：本轮任务、进度、待办、临时约定（`userId` + `runId: sessionId`）。
   - 严禁将知识库制度条文、负责人、联网结果写入用户记忆，避免记忆污染文档事实；检索出的记忆仅作 `SystemMessage` 背景提示。
   - 异步 fire-and-forget 写入；删除会话时同步调用 `shortMemory.clear` 与 `longMemory.clearSession`。
3. **检索前查询改写（`ChatQueryRewriteService`）**：
   - 在多轮追问场景下，使用 `withStructuredOutput` 将当前问题改写为独立短查询（`standalone_query`），消解「这个 / 那个 / 谁负责」等指代，并输出 `need_retrieve`。
   - 寒暄、致谢等闲聊返回 `need_retrieve=false`，跳过知识库检索，避免回复“知识库里没有相关内容”。
   - 仅取最近 4 条消息构造精简上下文（用户 200 字、助手 120 字），避免制度原文污染 query；失败或未配置 Key 时安全回退原问题。
4. **Agent 对话摘要中间件（`summarizationMiddleware`）**：
   - 在 `AiStreamService` 中新增不开启思考的 `compactLlm`（`temperature: 0`）供 `summarizationMiddleware` 使用。
   - `trigger: { messages: 12 }`、`keep: { messages: 6 }`，超长对话自动用中文压缩为话题、结论、待办，不写入知识库条文。
5. **非流式与流式双链路统一接入**：
   - `AiChatService` 与 `AiStreamService` 均改为：加载工作历史 → 检索改写 → 并行执行（按需 RAG 检索 + Mem0 检索）→ 组装 `[memoryMsg, ...history, userTurn]` 调用模型 → 落库 + 更新短期记忆 + 异步触发长期记忆分类写入。
   - `AiStreamService` 在改写阶段额外下发 `data-status`（`stage: 'rewrite'`），`data-retrieve.query` 改为实际检索用的 `plan.query`。

---

### 16.2 涉及变动的文件清单总览（共 12 个文件）

| 模块分类 | 变更类型 | 文件路径 | 核心职责 |
| :--- | :---: | :--- | :--- |
| **环境配置** | 修改 | `.env.example` | 新增短期记忆、查询改写、Mem0 与 LangSmith 追踪配置说明 |
| **依赖管理** | 修改 | `package.json`、`pnpm-lock.yaml` | 新增 `mem0ai`（`^3.1.8`） |
| **记忆工具** | 新建 | `src/ai/chat-memory.util.ts` | 消息文本提取、工作消息过滤、DB 行转 LangChain 消息、改写上下文压缩 |
| **短期记忆** | 新建 | `src/ai/chat-short-memory.service.ts` | Redis 热窗口读写/追加/清理 |
| **长期记忆** | 新建 | `src/ai/chat-long-memory.service.ts` | Mem0 检索、结构化分类、user/session 双层写入与会话清理 |
| **查询改写** | 新建 | `src/ai/chat-query-rewrite.service.ts` | 多轮指代消解与 `need_retrieve` 意图判断 |
| **会话服务** | 修改 | `src/ai/chat-session.service.ts` | 新增 `listRecentMessages`；删除会话时联动清理短期与长期记忆 |
| **非流式问答** | 修改 | `src/ai/ai-chat.service.ts` | 接入历史加载、查询改写、并行检索与双层记忆读写 |
| **流式问答** | 修改 | `src/ai/ai-stream.service.ts` | 接入 `summarizationMiddleware`、历史加载、改写状态事件、双层记忆读写 |
| **AI 模块** | 修改 | `src/ai/ai.module.ts` | 注册短期记忆、长期记忆、查询改写 3 个 Service |
| **自测文档** | 新建 | `chat-memory.md` | 检索改写、短期记忆、Mem0 user/session 层前端自测题 |

---

### 16.3 环境变量新增清单

| 变量名 | 默认值/示例 | 说明 |
| :--- | :--- | :--- |
| `CHAT_SHORT_MEMORY_TTL_SECONDS` | `86400` | Redis 短期记忆过期时间（秒） |
| `CHAT_SHORT_MEMORY_MAX_MESSAGES` | `20` | Redis 短期记忆保留的最大消息条数 |
| `CHAT_SHORT_MEMORY_KEY_PREFIX` | `kh:chat` | Redis key 前缀（可选） |
| `AI_QUERY_REWRITE_TIMEOUT_MS` | `15000` | 查询改写超时时间（毫秒，可选） |
| `MEM0_API_KEY` | 空（可选） | Mem0 长期记忆 API Key，不配则跳过 |
| `MEM0_HOST` | `https://api.mem0.ai` | Mem0 端点（可选） |
| `MEM0_TOP_K` | `5` | Mem0 每层检索条数 |
| `LANGSMITH_TRACING` / `LANGSMITH_API_KEY` / `LANGSMITH_PROJECT` | 注释（可选） | LangSmith 链路追踪配置 |


---

## 十七、从 v16 到 v17：Agentic RAG 闭环（意图路由 + 切题评估 + 改写再查 + 按意图挂载工具 + 上下文隔离）

### 17.1 架构演进与核心目标
在 v16 完成多轮对话记忆体系之后，v17 将固定单次 RAG 升级为**完整的 Agentic RAG 闭环**，区分了 5 种意图并支持检索切题自评估与自动改写重查（知识库最多两次，仍不足才按意图决定是否联网）：

1. **五分类意图路由与按需工具挂载（`ChatQueryRewriteService.classify`）**：
   - 将原 `rewrite` 升级为 `classify`，输出 5 类意图：`chitchat`（闲聊）、`profile`（个人偏好/身份）、`kb`（内部制度流程）、`web`（公开时效信息）、`kb_then_web`（先查库，不够再联网）以及 `standalone_query`。
   - 失败默认兜底为 `kb`，避免漏检内部制度。
   - **按意图挂载工具**：`allowRetrieve` 为真才挂 `retrieve_knowledge` + `rewrite_query`；`allowWeb` 为真才挂 `web_search`（从源头杜绝闲聊乱调联网工具）。
2. **检索切题评估与改写重查闭环（`src/ai/agentic-retrieve.ts`）**：
   - `retrieveAndGrade`：执行单次混合检索并调用 `gradeHits` 评估切题性（无命中 `empty` 不调模型；评估失败默认放行避免误杀）；返回 `rawHits`（给改写器）、`hits`（切题才有）、`grade`、`eval`（推给前端 `data-eval` 卡片）和 `usedQuery`。
   - `retrieveUntilRelevant`：供非流式 `POST /ai/chat` 使用的无 Agent 等价闭环——首轮查 → 评估 → 若不切题/为空则调用 `rewriteAfterRetrieve` 换词再查一次。
3. **内部模型调用隔离（`invokeIsolated`）**：
   - 流式 Agent 运行期间，`AsyncLocalStorage` 会让工具内部调用的评估/改写模型继承外层 callbacks，导致内部 JSON 泄漏进前端 `messages` 流变成回答正文。
   - 使用 `AsyncLocalStorageProviderSingleton.runWithConfig({ callbacks: [], tags: ['kh-internal'], metadata: { khInternal: true } }, run, true)` 彻底隔离内部 LLM 调用，并关闭 `streaming: false`。
4. **流式 Agent 改为按请求动态创建（`AiStreamService.createTurnAgent`）**：
   - 每次对话按本轮 `plan` 动态创建 Agent、`tools`（`retrieve_knowledge`、`rewrite_query`、`web_search`）和专属 `systemForPlan(plan)`。
   - `modelCallLimitMiddleware` 的 `runLimit` 从 `4` 提升至 `6`（留出检索/评估/改写/再检索/联网/作答空间）。
   - 前端 UI Message Stream 新增 `data-intent`（意图识别卡）和 `data-eval`（检索切题评估卡）事件；`packRetrieveResult` 支持多轮检索时按 `persistSources.length` 累加引用编号 `[n]`。
5. **非流式 `AiChatService` 同步升级**：
   - 注入 `WebSearchService`，改为 `classify` → `retrieveUntilRelevant` →（`allowWeb` 且无知识库需求或 `kbInsufficient` 时）联网搜索 → 动态 `buildSystemPrompt` 作答。

---

### 17.2 涉及变动的文件清单总览（共 6 个文件，无新增依赖与环境变量）

| 模块分类 | 变更类型 | 文件路径 | 核心职责 |
| :--- | :---: | :--- | :--- |
| **Agentic 检索工具** | 新建 | `src/ai/agentic-retrieve.ts` | 封装 `retrieveAndGrade`（单步检索+评估）与 `retrieveUntilRelevant`（非流式重查闭环） |
| **路由/评估/改写** | 修改 | `src/ai/chat-query-rewrite.service.ts` | 新增 `invokeIsolated` 隔离上下文、`classify` 五分类路由、`gradeHits` 切题评估、`rewriteAfterRetrieve` 重查改写 |
| **流式 Agent** | 修改 | `src/ai/ai-stream.service.ts` | 改为 `createTurnAgent` 按意图动态挂载 3 个工具，增加 `data-intent`/`data-eval`、`systemForPlan` 与 `packRetrieveResult` |
| **非流式问答** | 修改 | `src/ai/ai-chat.service.ts` | 注入 `WebSearchService`，接入 `classify`、`retrieveUntilRelevant`、按需联网与动态 Prompt |
| **AI 控制器** | 修改 | `src/ai/ai.controller.ts` | 更新 `/ai/chat` 与 `/ai/chat/stream` 接口注释说明 |
| **自测文档** | 新建 | `agentic-rag.md` | Agentic RAG 5 类意图、改写重查与联网兜底自测题 |


---

## 十八、从 v17 到 v18：GraphRAG 知识图谱并行检索接入 Agentic RAG

### 18.1 架构演进与核心目标
在 v17 完成 Agentic RAG 闭环之后，v18 将 **Neo4j 知识图谱作为与文档知识库并列的检索源（GraphRAG）** 正式接入对话链路：

1. **图谱对话检索与权限过滤（`src/pipeline/graph-build.service.ts`）**：
   - 新增类型 `GraphChatHit` 与辅助函数：`formatGraphContext`、`formatGraphSystemText`、`mergeGraphHits`、`splitGraphKeywords`。
   - 新增 `retrieveForChat(keyword, limit = 8, scope?)`：
     - 将模型传入的短名按空格/斜杠拆词去重，对 `KnowledgeEntity.name`（去书名号）和 `aliases` 做**相等 / 前缀 / 后缀**匹配（不用 `CONTAINS` 以免短词误命中长标题），按精确 > 前后缀 > 别名 > 名称长度排序。
     - 严格接入 `neo4jDocumentAccessWhere`，非超管/审核员仅返回可见文档提及的实体与来源文档。
     - 使用**同一 session 顺序执行**实体、关系（仅取命中实体间的 `RELATED_TO`）、来源文档（最多 8 篇）三次查询，避免并发共用 session 丢边。
     - 明确约束：**图谱只说明实体关系，不能当制度原文**；Neo4j 不可用或未命中时返回空结果，不中断问答。
2. **意图路由扩展图谱短实体词（`src/ai/chat-query-rewrite.service.ts`）**：
   - `ChatRoutePlan` 新增 `graphQueries: string[]` 与 `allowGraph: boolean`（与 `allowRetrieve` 同步，仅 `kb` / `kb_then_web` 开启）。
   - `routeSchema` 新增可选字段 `graph_queries`；`ROUTE_PROMPT` 要求拆出 2~4 字短实体名（如 `发票、报销`），禁止整句及无意义停用词（流程、要求、办法、如何等）。
3. **非流式与流式双链路并行接入**：
   - **`AiChatService`**：注入 `GraphBuildService`，意图识别后并行执行 `retrieveUntilRelevant` 与 `graph.retrieveForChat`；当 `kbInsufficient && !hasGraph` 时才直接回空；`graphMsg` 以独立 `SystemMessage` 注入模型上下文。
   - **`AiStreamService`**：
     - 注入 `GraphBuildService`；`KhUIMessage` 新增 `graph: GraphChatHit` 事件，`intent` 事件补 `graphQueries` / `allowGraph`。
     - `ChatOpenAI.modelKwargs` 增加 `parallel_tool_calls: true`；`modelCallLimitMiddleware` 的 `runLimit` 从 `6` 提升到 `8`。
     - `createTurnAgent` 新增 `retrieve_graph` 工具，要求首次检索与 `retrieve_knowledge` **同一次回复并行调用**，并将 `longMemory.search` 与 `classify` 并发启动以减少首字延迟。
     - 提示词 `systemForPlan` 引导并行调用并强调图谱不可替代文档原文；`agent.stream` 直接传 `new HumanMessage(question)`。
4. **其他配套**：
   - `docker-compose.yml` 将 Neo4j 镜像版本从 `neo4j:latest` 固定为 `neo4j:2026.04.0`。
   - `agentic-rag.md` 更新过程条与预期说明（意图 → 图谱 → 知识库 → 评估 → 改写 → 再检索 → 联网）。

---

### 18.2 涉及变动的文件清单总览（共 6 个文件，无新增 npm 依赖与环境变量）

| 模块分类 | 变更类型 | 文件路径 | 核心职责 |
| :--- | :---: | :--- | :--- |
| **图谱检索** | 修改 | `src/pipeline/graph-build.service.ts` | 新增 `GraphChatHit`、格式化/合并/拆词函数与 `retrieveForChat` |
| **意图路由** | 修改 | `src/ai/chat-query-rewrite.service.ts` | 新增 `graph_queries` / `graphQueries` / `allowGraph` |
| **非流式问答** | 修改 | `src/ai/ai-chat.service.ts` | 注入 `GraphBuildService`，与知识库并行检索并注入 `SystemMessage` |
| **流式 Agent** | 修改 | `src/ai/ai-stream.service.ts` | 开启并行工具调用、新增 `retrieve_graph` 工具与 `data-graph` 事件、`runLimit: 8` |
| **基础设施** | 修改 | `docker-compose.yml` | 固定 Neo4j 镜像版本为 `neo4j:2026.04.0` |
| **自测文档** | 修改 | `agentic-rag.md` | 更新 GraphRAG 过程条与验收说明 |


---

## 十九、从 v18 到 v19：Langfuse 可观测性追踪 + Agentic RAG 自动化评测体系

### 19.1 架构演进与核心目标
在 v18 完成 GraphRAG 并行检索之后，v19 补齐了**生产可观测性（Langfuse OpenTelemetry Tracing）**与**离线自动化评测实验（Golden Dataset + 9 大评分器 + Experiment Runner）**：

1. **Langfuse OpenTelemetry 追踪基础设施（`src/observability/langfuse.ts` + `src/main.ts`）**：
   - 新增依赖：`@langfuse/client`、`@langfuse/langchain`、`@langfuse/otel`、`@langfuse/tracing`（均 `^5.13.0`）、`@opentelemetry/api`（`^1.9.1`）、`@opentelemetry/sdk-node`（`^0.223.0`）。
   - `startLangfuseTracing()` 在 `NestFactory.create` 之前启动 `NodeSDK` + `LangfuseSpanProcessor`；配了 `LANGFUSE_PUBLIC_KEY` 和 `LANGFUSE_SECRET_KEY` 才上报，未配时所有 helper 退化为透传空操作。
   - `main.ts` 开启 `app.enableShutdownHooks()` 并在 `beforeExit` 时调用 `shutdownLangfuseTracing()` 确保 trace 刷盘。
   - 封装 `withObservation`（包裹 Span 并记录 input/output）和 `withTraceAttrs`（传递 `userId` / `sessionId` / `tags`）。
2. **全链路埋点接入**：
   - `src/ai/chat-query-rewrite.service.ts`：`classify`、`gradeHits`、`rewriteAfterRetrieve` 全部包裹 `withObservation`（`intent-classify` / `grade-hits` / `rewrite-query`）。
   - `src/ai/agentic-retrieve.ts`：`retrieveAndGrade` 包裹 `withObservation('retrieve-and-grade')`；`retrieveUntilRelevant` 返回类型抽为 `RetrieveLoopResult`，补充 `rawHits` 与 `retrieveCount` 供评测快照使用。
   - `src/ai/ai-chat.service.ts`：`chat()` 新增可选 `options?: ChatOptions`（`persist` / `includeEval`），外层包裹 `withObservation('ai-chat')` + `withTraceAttrs`，内部拆出 `runChatTurn` 并在 `includeEval` 时挂载 `ChatEvalSnapshot`。
   - `src/ai/ai-stream.service.ts`：流式 `Agent` 支持挂载 Langfuse `CallbackHandler`；新增 `runForEval(question, topK, user)` 方法复用线上同一个 Agent（通过 `silentWriter()` 与 `AgentEvalTrace` 记录真实工具调用痕迹，不建会话、不写短期/长期记忆）。
3. **离线自动化评测体系（`src/ai/eval/`）**：
   - `eval.types.ts`：定义 `ChatEvalHit`、`ChatEvalSnapshot`、`GoldenExpected`、`GoldenItem`。
   - `golden-dataset.ts`：沉淀 9 条与 `agentic-rag.md` 对齐的黄金用例，覆盖 `routing` / `kb-hit` / `rewrite` / `kb-empty` / `web` 五个套件（使用文档标题子串 `relevantDocTitles` 避免不同环境 ID 不一致）。
   - `evaluators.ts`：实现 9 个评分器（`intentMatch`、`toolPolicy`、`rewriteLoop`、`refusalQuality`、`hitAt5`、`precisionAt5`、`falseHit`、`completeness`、`groundedness`）并导出 `AGENT_EVALUATORS`，支持规则评分 + LLM Judge（`EVAL_JUDGE_MODEL`）。
   - `run-experiment.ts`：在 `package.json` 新增 `eval:rag` 脚本；以管理员 `AuthUser` 启动 Nest 应用上下文，配了 Langfuse Key 时调用 `langfuse.experiment.run`，未配时直接在终端打印每条用例评分。

---

### 19.2 涉及变动的文件清单总览（共 13 个文件）

| 模块分类 | 变更类型 | 文件路径 | 核心职责 |
| :--- | :---: | :--- | :--- |
| **环境配置** | 修改 | `.env.example` | 新增 `LANGFUSE_*` 与 `EVAL_*` 配置说明 |
| **依赖与脚本** | 修改 | `package.json`、`pnpm-lock.yaml` | 新增 Langfuse 4 包与 OpenTelemetry 2 包，增加 `eval:rag` 脚本 |
| **可观测性** | 新建 | `src/observability/langfuse.ts` | Langfuse NodeSDK 启停与 `withObservation` / `withTraceAttrs` 封装 |
| | 修改 | `src/main.ts` | 启动/关闭钩子接入 Langfuse Tracing |
| **评测框架** | 新建 | `src/ai/eval/eval.types.ts` | 评测快照与黄金集类型定义 |
| | 新建 | `src/ai/eval/golden-dataset.ts` | 9 条黄金评测用例 |
| | 新建 | `src/ai/eval/evaluators.ts` | 9 个规则与 LLM Judge 评分器（`AGENT_EVALUATORS`） |
| | 新建 | `src/ai/eval/run-experiment.ts` | 离线评测运行入口（支持 Langfuse Experiment 或终端输出） |
| **链路埋点与评测适配** | 修改 | `src/ai/agentic-retrieve.ts` | 埋点 + 返回 `RetrieveLoopResult`（`rawHits` / `retrieveCount`） |
| | 修改 | `src/ai/chat-query-rewrite.service.ts` | 路由/评估/改写 3 处包裹 `withObservation` |
| | 修改 | `src/ai/ai-chat.service.ts` | 支持 `ChatOptions`（`persist` / `includeEval`）与 Trace 埋点 |
| | 修改 | `src/ai/ai-stream.service.ts` | 新增 `AgentEvalTrace`、`runForEval` 与 Langfuse `CallbackHandler` |

---

### 19.3 环境变量新增清单

| 变量名 | 默认值/示例 | 说明 |
| :--- | :--- | :--- |
| `LANGFUSE_PUBLIC_KEY` | 空（可选） | Langfuse 公钥；与私钥同时配置才启用上报 |
| `LANGFUSE_SECRET_KEY` | 空（可选） | Langfuse 私钥 |
| `LANGFUSE_BASE_URL` | `https://cloud.langfuse.com` | Langfuse 服务地址（可选） |
| `EVAL_JUDGE_MODEL` | `qwen-plus` | LLM Judge 使用的模型名 |
| `EVAL_CONCURRENCY` | `2` | 实验并发数 |
| `EVAL_FILTER` | 空（可选） | 按用例 `id` 或 `suite` 过滤（如 `kb-hit`） |
| `EVAL_USER_ID` | `eval-admin` | 评测时构造的管理员 `userId` |


---

## 二十、从 v19 到 v20：MinerU 精准文档解析接入 + RAG 完整 chunk 上下文

### 20.1 架构演进与核心目标
在 v19 完成 Langfuse 可观测性与自动化评测体系之后，v20 重点升级了**文档解析层**（解决扫描件、复杂表格、公式和老版本 Office 格式解析精度不足的问题），并取消了检索/评估链路对 chunk 正文的人工截断：

1. **接入 MinerU 精准解析（`src/document/parser/mineru.parser.ts`）**：
   - 对接官方批量上传接口 `/api/v4/file-urls/batch`，完整流程：申请上传链接 → `PUT` 原始文件（不带 `Content-Type`）→ 轮询 batch 状态获取 `full_zip_url` → 下载 zip 解压读取 `full.md` → 将 `images/` 内嵌图上传至 RustFS 并回写 Markdown 图片 URL。
   - 支持格式扩展至：`pdf`、图片（`png` `jpg` `jpeg` `jp2` `webp` `gif` `bmp`，自动 `is_ocr: true`）、`doc`/`docx`、`ppt`/`pptx`、`xls`/`xlsx`；`txt`/`md` 仍本地 UTF-8 直读。
   - 单文件大小上限从 `50MB` 提升至 `200MB`（`DocumentController` 与 `MineruParser` 同步对齐）。
   - 解析服务重构：`FileParserService` 改注入 `MineruParser`（替换原 `RustfsService` + 本地 `pdf/docx/pptx/xlsx` 分支）；`DocumentModule` 注册 `MineruParser` provider。
2. **取消 RAG 上下文与评估摘要的截断**：
   - `AiChatService.buildContext`：移除 `800` 字截断，传入完整 `src.content`。
   - `AiStreamService.packRetrieveResult`：移除 `800` 字截断，传入完整 `hit.content`。
   - `ChatQueryRewriteService.summarizeHits`：移除 `180` 字截断，传入完整 `hit.content.trim()`，并将 `GRADE_PROMPT` 中「摘录」改为「正文」。
3. **日志与文档微调**：
   - `DocumentService.uploadAndCreateDocument` 在 `return` 前输出成功日志。
   - `curl.md` 更新支持格式与 MinerU 解析依赖说明。

---

### 20.2 涉及变动的文件清单总览（共 10 个代码/文档文件 + 3 个测试 PDF）

| 模块分类 | 变更类型 | 文件路径 | 核心职责 |
| :--- | :---: | :--- | :--- |
| **环境配置** | 修改 | `.env.example` | 新增 `MINERU_*` 8 项配置说明 |
| **文档解析** | 新建 | `src/document/parser/mineru.parser.ts` | 封装 MinerU 上传、轮询、zip 解压与 RustFS 图片回写 |
| | 修改 | `src/document/parser/file-parser.service.ts` | 切换为 PDF/图片/Office 走 `MineruParser`，`txt`/`md` 本地直读 |
| **文档模块** | 修改 | `src/document/document.module.ts` | 注册 `MineruParser` provider |
| | 修改 | `src/document/document.controller.ts` | 上传文件大小限制从 `50MB` 提升至 `200MB` |
| | 修改 | `src/document/document.service.ts` | 调整注释与成功日志输出顺序 |
| **AI 上下文优化** | 修改 | `src/ai/ai-chat.service.ts` | `buildContext` 移除 800 字截断 |
| | 修改 | `src/ai/ai-stream.service.ts` | `packRetrieveResult` 移除 800 字截断 |
| | 修改 | `src/ai/chat-query-rewrite.service.ts` | `summarizeHits` 移除 180 字截断，`GRADE_PROMPT` 改用「正文」 |
| **文档与测试** | 修改 | `curl.md` | 更新支持格式与 MinerU 前置说明 |
| | 新增 | `test-files/example.pdf`、`scanned-1page.pdf`、`某企业员工手册.pdf` | 复杂排版与扫描件解析测试样本 |

---

### 20.3 环境变量新增清单

| 变量名 | 默认值/示例 | 说明 |
| :--- | :--- | :--- |
| `MINERU_API_TOKEN` | 空（必填） | MinerU API Token（在 `https://mineru.net/apiManage/token` 创建） |
| `MINERU_API_BASE` | `https://mineru.net` | MinerU 接口域名 |
| `MINERU_MODEL_VERSION` | `vlm` | 解析模型版本 |
| `MINERU_LANGUAGE` | `ch` | 文档语言 |
| `MINERU_ENABLE_FORMULA` | `true` | 是否开启公式识别 |
| `MINERU_ENABLE_TABLE` | `true` | 是否开启表格识别 |
| `MINERU_POLL_INTERVAL_MS` | `3000` | 轮询间隔（毫秒） |
| `MINERU_POLL_TIMEOUT_MS` | `600000` | 轮询超时时间（毫秒） |


---

## 二十一、从 v20 到 v21：文档协作与知识社区全套件（分类树 / 版本历史 / 评论点赞收藏 / 外链分享 / 站内通知）

### 21.1 架构演进与核心目标
在 v20 接入 MinerU 精准解析之后，v21 一次性补齐了企业知识库完整的**内容治理与社交互动闭环**：

1. **PostgreSQL 增量表结构与权限码（`init-scripts/postgresql/init.sql`、`permissions.ts`）**：
   - 新增 7 张表：`kh_category`、`kh_comment`、`kh_document_like`、`kh_document_favorite`、`kh_document_share`、`kh_document_version`、`kh_notification`（含部分索引 `idx_kh_notification_unread`）。
   - 预置 3 个默认分类：`制度规范`、`技术文档`、`操作手册`。
   - 新增 3 个权限码：`document:category`、`document:category:query`、`document:version`（`kh_permission` 同步插入）。
2. **站内通知模块（`src/notification/`）**：
   - 新增独立 `NotificationModule`，提供 `GET /notifications`、`GET /notifications/unread-count`、`POST /notifications/read-all`、`POST /notifications/:id/read`、`POST /notifications/broadcast`（仅 `ROLE_ADMIN`）。
3. **分类树管理（`CategoryService` + `CategoryController`）**：
   - 暴露 `GET /categories/tree`、`POST /categories`、`PUT /categories/:id`、`DELETE /categories/:id`；
   - `DocumentService` 在创建/更新时校验分类有效性（`normalizeCategoryId`），在列表/详情中聚合返回 `categoryName`。
4. **文档版本历史与回滚（`DocumentVersionService`）**：
   - 创建文档时记录初始版本 v1（`recordInitial`），修改正文时同步备份旧版本与写入新版本（`recordContentChange`）。
   - 暴露 `GET /documents/:id/versions` 与 `POST /documents/:id/versions/:versionId/restore`。
5. **互动与外链分享（`DocumentSocialService`、`DocumentShareService`、`DocumentEngagementController`、`ShareController`）**：
   - 评论、点赞、收藏：`GET /favorites`、`POST /documents/:id/likes`、`POST /documents/:id/favorites`、`GET/POST /documents/:id/comments`、`DELETE /documents/:id/comments/:commentId`；详情 `GET /documents/:id` 合并返回 `social.flags(id, userId)`（如是否已点赞/收藏）。
   - 外链分享：文档侧管理 `GET/POST /documents/:id/shares`、`DELETE /documents/:id/shares/:shareId`（支持过期时间、关闭撤销与 bcrypt 密码保护）；公开访问 `GET /shares/:code` 与 `POST /shares/:code/access`（标 `@Public()`）。
6. **其他细节增强**：
   - `markdown.util.ts` 新增 `stripNullBytes` 并接入 `cleanMarkdown` 与 `DocumentService.update`，解决 MinerU 解析出 `0x00` 字节被 PostgreSQL UTF-8 拒绝写入的问题。
   - `QueryDocumentDto` 新增 `mine?: boolean` 参数，支持只查看当前登录用户自己的文档（含草稿）。

> **存量数据库提醒**：`init.sql` 仅在全新空数据卷首次启动时执行。已有数据库必须手动执行 v21 的增量建表与 `kh_permission` / `kh_category` 插入 SQL（全部带 `IF NOT EXISTS` / `ON CONFLICT DO NOTHING`，可安全重复执行）。

---

### 21.2 涉及变动的文件清单总览（共 28 个文件）

| 模块分类 | 变更类型 | 文件路径 | 核心职责 |
| :--- | :---: | :--- | :--- |
| **数据库与权限** | 修改 | `init-scripts/postgresql/init.sql` | 新增 7 张表、索引、3 个默认分类与 3 个权限码 |
| | 修改 | `src/common/constants/permissions.ts` | 新增 `documentCategory` / `documentCategoryQuery` / `documentVersion` |
| **站内通知模块** | 新建 | `src/notification/notification.entity.ts` | `kh_notification` 实体 |
| | 新建 | `src/notification/notification.dto.ts` | 通知查询与广播 DTO |
| | 新建 | `src/notification/notification.service.ts` | 通知发送、未读计数、已读与广播 |
| | 新建 | `src/notification/notification.controller.ts` | `/notifications/*` 5 个端点 |
| | 新建 | `src/notification/notification.module.ts` | 导出 `NotificationService` |
| **分类模块** | 新建 | `src/document/entities/category.entity.ts` | `kh_category` 实体 |
| | 新建 | `src/document/dto/category.dto.ts` | 分类 CRUD DTO |
| | 新建 | `src/document/category.service.ts` | 分类树构建、有效性校验与批量查名 |
| | 新建 | `src/document/category.controller.ts` | `/categories/*` 4 个端点 |
| **互动/分享/版本实体** | 新建 | `src/document/entities/comment.entity.ts` | `kh_comment` 实体 |
| | 新建 | `src/document/entities/document-like.entity.ts` | `kh_document_like` 实体 |
| | 新建 | `src/document/entities/document-favorite.entity.ts` | `kh_document_favorite` 实体 |
| | 新建 | `src/document/entities/document-share.entity.ts` | `kh_document_share` 实体 |
| | 新建 | `src/document/entities/document-version.entity.ts` | `kh_document_version` 实体 |
| | 新建 | `src/document/dto/social.dto.ts` | 评论/分享相关 DTO |
| **互动/分享/版本服务与控制器** | 新建 | `src/document/document-social.service.ts` | 点赞、收藏、评论、`flags` 与通知联动 |
| | 新建 | `src/document/document-share.service.ts` | 分享链接创建/撤销/密码校验与公开访问 |
| | 新建 | `src/document/document-version.service.ts` | 版本记录与回滚 |
| | 新建 | `src/document/document-engagement.controller.ts` | `FavoriteController` + `DocumentEngagementController`（10 个端点） |
| | 新建 | `src/document/share.controller.ts` | 公开分享访问 `/shares/:code` 与 `/shares/:code/access` |
| **文档主模块与工具** | 修改 | `src/document/parser/utils/markdown.util.ts` | 新增 `stripNullBytes` |
| | 修改 | `src/document/dto/query-document.dto.ts` | 新增 `mine?: boolean` |
| | 修改 | `src/document/document.service.ts` | 接入分类校验/名称、版本快照、`stripNullBytes` 与 `mine` 过滤 |
| | 修改 | `src/document/document.controller.ts` | 详情 `GET /documents/:id` 合并返回 `social.flags` |
| | 修改 | `src/document/document.module.ts` | 引入 `NotificationModule`，注册 3 控制器与 4 服务 |
| **全局主模块** | 修改 | `src/app.module.ts` | 注册 7 个新实体与 `NotificationModule` |

