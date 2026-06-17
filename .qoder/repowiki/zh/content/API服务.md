# API服务

<cite>
**本文引用的文件**
- [packages/api/src/index.ts](file://packages/api/src/index.ts)
- [packages/api/package.json](file://packages/api/package.json)
- [scripts/start-windows.ps1](file://scripts/start-windows.ps1)
- [scripts/start-entry.mjs](file://scripts/start-entry.mjs)
- [tsconfig.base.json](file://tsconfig.base.json)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为 Clowder AI（Cat Cafe）API 服务的综合技术文档，基于 Fastify 框架构建，提供 RESTful API 与 WebSocket 实时通信能力，并内建认证授权、可观测性与运行时会话管理。本文面向开发者与运维人员，覆盖以下主题：
- RESTful API 设计原则与端点清单
- WebSocket 实时通信机制与事件模型
- 认证与授权策略、错误处理与统一响应格式
- API 版本控制、速率限制与安全加固
- SDK 使用示例、集成指南与性能优化建议
- 健康检查、监控指标与故障排除方法

## 项目结构
API 服务位于 monorepo 的 packages/api 目录，采用 TypeScript 编写，使用 Fastify 作为 Web 框架，注册 Cookie、CORS、WebSocket、OpenTelemetry 等插件；通过 Redis 与 SQLite 存储支撑消息、线程、任务、会话等业务数据；同时集成 Socket.IO 用于终端与文件变更推送场景。

```mermaid
graph TB
subgraph "API 服务"
A["Fastify 应用<br/>注册 CORS/SecurityHeaders/Cookie/WebSocket"]
B["路由模块集<br/>accounts/agents/messages/threads/..."]
C["存储层<br/>Redis + SQLite"]
D["实时通信<br/>@fastify/websocket + Socket.IO"]
E["可观测性<br/>OTel SDK + Prometheus/Logs 导出"]
end
subgraph "外部系统"
F["前端应用<br/>Next.js"]
G["嵌入式侧车服务<br/>Embedding/TTS/ASR 等"]
H["下游 LLM 提供方<br/>Anthropic/OpenCode 等"]
end
F --> A
A --> B
A --> C
A --> D
A --> E
C --> H
A --> G
```

图表来源
- [packages/api/src/index.ts:283-322](file://packages/api/src/index.ts#L283-L322)
- [packages/api/src/index.ts:368-372](file://packages/api/src/index.ts#L368-L372)
- [packages/api/src/index.ts:430-483](file://packages/api/src/index.ts#L430-L483)

章节来源
- [packages/api/src/index.ts:283-322](file://packages/api/src/index.ts#L283-L322)
- [packages/api/src/index.ts:368-372](file://packages/api/src/index.ts#L368-L372)
- [packages/api/src/index.ts:430-483](file://packages/api/src/index.ts#L430-L483)

## 核心组件
- Web 框架与中间件
  - Fastify 实例化与日志注入
  - CORS 与安全头（X-Frame-Options、CSP）
  - Cookie 解析与会话身份（替代用户自报 userId）
  - WebSocket 支持与 Socket.IO 路径豁免
- 健康与就绪检查
  - /health 与 /ready（含 Redis 与 SQLite 健康探测）
- 存储与会话
  - Redis 客户端与 SessionStore
  - InvocationRegistry（内存/Redis 后端可选）
  - SQLite 内存服务（证据索引、全局知识索引）
- 实时通信
  - SocketManager（基于 Socket.IO）与工作区广播
  - 文件变更监听推送
- 可观测性
  - OpenTelemetry SDK 初始化
  - Prometheus/Logs OTLP 导出器
  - 燃烧率告警（Burn Rate Monitor）推送

章节来源
- [packages/api/src/index.ts:283-322](file://packages/api/src/index.ts#L283-L322)
- [packages/api/src/index.ts:324-361](file://packages/api/src/index.ts#L324-L361)
- [packages/api/src/index.ts:430-483](file://packages/api/src/index.ts#L430-L483)
- [packages/api/src/index.ts:368-402](file://packages/api/src/index.ts#L368-L402)

## 架构总览
下图展示 API 服务启动流程、关键插件注册、存储与实时通信的交互关系。

```mermaid
sequenceDiagram
participant Dev as "开发者/运维"
participant PS as "启动脚本<br/>start-windows.ps1"
participant API as "Fastify 应用<br/>index.ts"
participant OTEL as "OpenTelemetry SDK"
participant WS as "SocketManager"
participant ST as "存储层<br/>Redis/SQLite"
Dev->>PS : 执行启动命令
PS->>API : 注入环境变量并启动进程
API->>OTEL : 初始化遥测
API->>API : 注册 CORS/安全头/Cookie/WebSocket
API->>WS : 创建 SocketManager 并绑定同一服务器
API->>ST : 初始化 Redis/SQLite 存储
API->>API : 注册路由与中间件
API-->>Dev : 暴露 /health 与 /ready 探针
```

图表来源
- [scripts/start-windows.ps1:492-625](file://scripts/start-windows.ps1#L492-L625)
- [packages/api/src/index.ts:283-322](file://packages/api/src/index.ts#L283-L322)
- [packages/api/src/index.ts:368-402](file://packages/api/src/index.ts#L368-L402)

## 详细组件分析

### RESTful API 设计与端点概览
- 设计原则
  - 统一使用 JSON 请求/响应体，错误使用标准字段描述
  - 路由按领域划分（accounts、messages、threads、tasks、sessions 等），路径前缀清晰
  - GET/POST/PUT/DELETE 方法语义明确，幂等性优先
  - 分页、过滤、排序参数命名一致，遵循 REST 风格
- 健康与就绪
  - GET /health：返回服务状态与时间戳
  - GET /ready：返回依赖健康检查结果（Redis、SQLite）
- 认证与会话
  - Cookie + 会话身份（sessionRoute），替代用户自报 userId
  - 跨域携带凭证（credentials: true）
- 安全加固
  - X-Frame-Options + CSP frame-ancestors 抵御点击劫持
  - 严格 Cookie 属性（HttpOnly/Secure/SameSite）
- 端点清单（节选）
  - 账户与权限：GET /api/accounts/profile, PUT /api/accounts/profile, POST /api/authorization/...
  - 消息与线程：GET /api/messages/:id, POST /api/messages, PUT /api/threads/:id, DELETE /api/threads/:id
  - 任务与摘要：GET /api/tasks, POST /api/tasks, GET /api/summaries/:id
  - 会话与转录：GET /api/sessions, POST /api/sessions/seal, GET /api/transcripts/:id
  - 推送与通知：POST /api/push/subscribe, GET /api/push/unsubscribe
  - 连接器与回调：POST /api/connector/webhooks, GET /api/callbacks/...
  - 系统状态：GET /api/system/status
- 错误处理与响应格式
  - 成功：2xx，返回业务数据对象或空对象
  - 失败：4xx/5xx，返回包含错误码与信息的对象
  - 就绪检查：/ready 返回 { status, checks, timestamp }

章节来源
- [packages/api/src/index.ts:290-322](file://packages/api/src/index.ts#L290-L322)
- [packages/api/src/index.ts:324-361](file://packages/api/src/index.ts#L324-L361)
- [packages/api/src/index.ts:148-238](file://packages/api/src/index.ts#L148-L238)

### WebSocket 实时通信机制
- 传输与集成
  - Fastify 注册 @fastify/websocket，但为避免拦截 /socket.io/ 升级请求，对特定路径进行 hijack 豁免
  - Socket.IO 在同一 HTTP 服务器上独立监听轮询与 WebSocket，确保终端与文件变更事件推送
- 事件模型
  - 工作区广播：workspace:global 房间，推送系统通知与告警
  - 用户级事件：按用户 ID 推送“超专注刹车”提醒
  - 文件变更：工作区文件变化事件推送给在线客户端
- 与后端协作
  - InvocationTracker 支持调用取消与追踪
  - 与内存服务、会话密封器协同，保证事件一致性

```mermaid
sequenceDiagram
participant FE as "前端客户端"
participant API as "Fastify 应用"
participant WS as "SocketManager"
participant RT as "实时触发器<br/>活动追踪/燃烧率监控"
FE->>API : 建立 WebSocket 连接
API->>WS : 注册连接并加入房间
RT->>WS : 触发告警/通知
WS-->>FE : 广播 connector_message / brake : trigger
FE-->>API : 心跳/订阅/退订
```

图表来源
- [packages/api/src/index.ts:304-316](file://packages/api/src/index.ts#L304-L316)
- [packages/api/src/index.ts:368-372](file://packages/api/src/index.ts#L368-L372)
- [packages/api/src/index.ts:404-428](file://packages/api/src/index.ts#L404-L428)
- [packages/api/src/index.ts:374-402](file://packages/api/src/index.ts#L374-L402)

章节来源
- [packages/api/src/index.ts:304-316](file://packages/api/src/index.ts#L304-L316)
- [packages/api/src/index.ts:368-372](file://packages/api/src/index.ts#L368-L372)
- [packages/api/src/index.ts:404-428](file://packages/api/src/index.ts#L404-L428)
- [packages/api/src/index.ts:374-402](file://packages/api/src/index.ts#L374-L402)

### 认证与授权策略
- 会话认证
  - 通过 Cookie + sessionRoute 获取当前用户身份，替代请求头中的 userId 自报
  - 跨域请求允许携带凭证，保障同源策略下的安全访问
- 授权控制
  - AuthorizationManager 负责规则解析与执行
  - 权限写入守卫（capability/connector）限制本地写入与代理转发
- 最佳实践
  - 仅在受信网络暴露 API
  - 使用 HTTPS 与安全 Cookie 属性
  - 对敏感路由启用细粒度授权校验

章节来源
- [packages/api/src/index.ts:290-303](file://packages/api/src/index.ts#L290-L303)
- [packages/api/src/index.ts:61-76](file://packages/api/src/index.ts#L61-L76)

### 错误处理机制与统一响应
- 统一错误结构
  - 字段：错误码、错误信息、可选详情
  - 状态码：依据业务语义映射至 4xx/5xx
- 就绪检查
  - /ready 返回 { status, checks, timestamp }，非 ready 时返回 503
- 日志与追踪
  - Fastify 日志 + OpenTelemetry 追踪，便于问题定位

章节来源
- [packages/api/src/index.ts:324-361](file://packages/api/src/index.ts#L324-L361)

### API 版本控制、速率限制与安全
- 版本控制
  - 当前仓库未见显式 API 版本号；建议在路由前缀中引入 /v1、/v2 等，或通过 Accept-Header 控制版本
- 速率限制
  - 仓库未内置速率限制中间件；建议在网关或 Fastify 插件层增加基于 IP/用户维度的限流
- 安全
  - 已启用安全头与跨域配置
  - 建议补充：HSTS、CSP 严格模式、CSRF 防护、敏感数据脱敏输出

章节来源
- [packages/api/src/index.ts:290-303](file://packages/api/src/index.ts#L290-L303)

### SDK 使用示例与集成指南
- 基础集成步骤
  - 选择语言 SDK（如 JavaScript/TypeScript），初始化 HTTP 客户端
  - 设置基础 URL 与 Cookie 凭据（若使用会话认证）
  - 调用 /health 与 /ready 进行连通性与依赖检查
- 示例流程（概念性）
  - 登录后获取会话 Cookie
  - 发起消息创建请求（POST /api/messages）
  - 订阅 WebSocket 房间接收实时事件
  - 查询线程列表（GET /api/threads）

[本节为通用集成指导，不直接分析具体文件，故无章节来源]

### 性能优化技巧
- 存储与索引
  - Redis 作为 InvocationRegistry 后端，提升重启后的连续性
  - SQLite 内存服务在冷启动时重建证据索引，减少查询延迟
- 实时通信
  - 合理设置房间规模与事件频率，避免广播风暴
- 可观测性
  - 利用 Prometheus 指标与 OTLP 日志导出，建立告警阈值
  - 结合燃烧率监控，及时发现资源使用异常

章节来源
- [packages/api/src/index.ts:430-483](file://packages/api/src/index.ts#L430-L483)
- [packages/api/src/index.ts:774-795](file://packages/api/src/index.ts#L774-L795)
- [packages/api/src/index.ts:374-402](file://packages/api/src/index.ts#L374-L402)

## 依赖关系分析
- 框架与插件
  - fastify、@fastify/cookie、@fastify/cors、@fastify/websocket
  - @opentelemetry/* 生态用于可观测性
  - socket.io 与 ws 用于实时通信
- 存储与工具
  - better-sqlite3、sqlite-vec、@cat-cafe/shared/utils（Redis 客户端）
- 启动与构建
  - TypeScript（NodeNext）、pnpm 脚本驱动

```mermaid
graph LR
API["@cat-cafe/api"] --> Fastify["fastify"]
API --> Cookie["@fastify/cookie"]
API --> CORS["@fastify/cors"]
API --> WS["@fastify/websocket"]
API --> OTEL["@opentelemetry/*"]
API --> SIO["socket.io + ws"]
API --> Store["@cat-cafe/shared/utils<br/>Redis 客户端"]
API --> SQLite["better-sqlite3 + sqlite-vec"]
```

图表来源
- [packages/api/package.json:25-74](file://packages/api/package.json#L25-L74)

章节来源
- [packages/api/package.json:25-74](file://packages/api/package.json#L25-L74)

## 性能考量
- 启动阶段
  - OpenTelemetry SDK 初始化需尽早完成，避免追踪缺失
  - Redis Ping 与存储就绪检查失败将阻断启动，确保依赖可用
- 运行阶段
  - 证据索引与全局知识索引在启动时重建，建议在生产环境预热
  - 燃烧率监控周期性拉取指标并通过 WebSocket 推送，注意指标采集频率与带宽
- I/O 与并发
  - 使用 Redis 作为 InvocationRegistry 后端，降低重启丢失风险
  - SQLite 事务与批量写入优化，避免频繁小事务

章节来源
- [packages/api/src/index.ts:280-283](file://packages/api/src/index.ts#L280-L283)
- [packages/api/src/index.ts:466-481](file://packages/api/src/index.ts#L466-L481)
- [packages/api/src/index.ts:774-795](file://packages/api/src/index.ts#L774-L795)
- [packages/api/src/index.ts:374-402](file://packages/api/src/index.ts#L374-L402)

## 故障排除指南
- 健康检查失败
  - /health：确认 API 正常监听端口
  - /ready：检查 Redis Ping 与 SQLite SELECT 1 是否成功
- 启动失败
  - Redis PING 失败：核对 REDIS_URL 或切换 MEMORY_STORE=1
  - 存储就绪检查：根据提示修正存储配置
- WebSocket 不可用
  - 确认 /socket.io/ 路径被 Fastify 豁免，避免拦截升级请求
  - 检查 SocketManager 是否在同一 HTTP 服务器上初始化
- 日志与追踪
  - 查看 API 日志目录与 OTLP 导出目标，确认链路完整

章节来源
- [packages/api/src/index.ts:324-361](file://packages/api/src/index.ts#L324-L361)
- [packages/api/src/index.ts:466-481](file://packages/api/src/index.ts#L466-L481)
- [packages/api/src/index.ts:304-316](file://packages/api/src/index.ts#L304-L316)
- [packages/api/src/index.ts:368-372](file://packages/api/src/index.ts#L368-L372)

## 结论
本 API 服务以 Fastify 为核心，结合 Redis 与 SQLite 存储、Socket.IO 实时通道与 OpenTelemetry 可观测性，提供了稳定可靠的 RESTful 与 WebSocket 能力。建议在现有基础上完善 API 版本控制、速率限制与更严格的 CSRF 防护，并持续优化索引与缓存策略以提升性能与可靠性。

## 附录
- 启动与调试
  - Windows 启动脚本负责加载 .env、注入运行时环境变量并启动 API 与前端
  - 支持开发/生产两种模式，端口可通过环境变量覆盖
- TypeScript 配置
  - NodeNext 模块解析，ES2022 目标，开启严格模式

章节来源
- [scripts/start-windows.ps1:57-87](file://scripts/start-windows.ps1#L57-L87)
- [scripts/start-windows.ps1:159-166](file://scripts/start-windows.ps1#L159-L166)
- [scripts/start-entry.mjs:64-89](file://scripts/start-entry.mjs#L64-L89)
- [tsconfig.base.json:1-19](file://tsconfig.base.json#L1-L19)