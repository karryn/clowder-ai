# MCP集成

<cite>
**本文引用的文件**
- [packages/mcp-server/src/index.ts](file://packages/mcp-server/src/index.ts)
- [packages/mcp-server/src/server-toolsets.ts](file://packages/mcp-server/src/server-toolsets.ts)
- [packages/mcp-server/src/tools/callback-tools.ts](file://packages/mcp-server/src/tools/callback-tools.ts)
- [packages/mcp-server/src/tools/callback-outbox.ts](file://packages/mcp-server/src/tools/callback-outbox.ts)
- [packages/mcp-server/src/tools/degradation.ts](file://packages/mcp-server/src/tools/degradation.ts)
- [packages/api/src/config/capabilities/mcp-config-adapters.ts](file://packages/api/src/config/capabilities/mcp-config-adapters.ts)
- [packages/api/src/routes/capabilities-mcp-write.ts](file://packages/api/src/routes/capabilities-mcp-write.ts)
- [packages/api/src/routes/mcp-probe.ts](file://packages/api/src/routes/mcp-probe.ts)
- [cat-cafe-skills/refs/mcp-tool-description-standard.md](file://cat-cafe-skills/refs/mcp-tool-description-standard.md)
- [cat-cafe-skills/refs/mcp-callbacks.md](file://cat-cafe-skills/refs/mcp-callbacks.md)
- [docs/decisions/037-mcp-tool-cognitive-entry-points.md](file://docs/decisions/037-mcp-tool-cognitive-entry-points.md)
- [scripts/start-windows.ps1](file://scripts/start-windows.ps1)
- [scripts/sync-skills.sh](file://scripts/sync-skills.sh)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件系统性阐述 Clowder AI 中的 MCP（模型上下文协议）集成能力，覆盖以下主题：
- MCP 协议实现与工具集注册
- 回调桥接与持久化重试队列
- 工具描述标准与认知入口优先级
- 跨模型工具调用与回调认证机制
- MCP 配置适配器与写入路径
- 降级策略与稳定性保障
- 面向初学者的概念讲解与面向开发者的实现细节

## 项目结构
MCP 集成由“服务端 MCP 服务器”“API 写入与配置适配”“技能与参考文档”三部分组成：
- 服务端 MCP 服务器负责工具注册、回调桥接与降级策略
- API 层提供 MCP 配置写入、探测与审计能力
- 技能与参考文档定义工具描述规范与回调 API 映射

```mermaid
graph TB
subgraph "MCP 服务端"
A["index.ts<br/>创建并连接 MCP 服务器"]
B["server-toolsets.ts<br/>工具集注册与只读白名单"]
C["callback-tools.ts<br/>回调工具与认证头构建"]
D["callback-outbox.ts<br/>回调出站持久化重试队列"]
E["degradation.ts<br/>降级策略框架"]
end
subgraph "API 层"
F["capabilities-mcp-write.ts<br/>安装/预览/删除 MCP"]
G["mcp-config-adapters.ts<br/>多平台 MCP 配置读写"]
H["mcp-probe.ts<br/>MCP 探测与连通性检查"]
end
subgraph "技能与参考"
I["mcp-tool-description-standard.md<br/>工具描述规范"]
J["mcp-callbacks.md<br/>回调 API 映射与凭证说明"]
K["037-mcp-tool-cognitive-entry-points.md<br/>认知入口优先级"]
end
A --> B
B --> C
C --> D
C --> E
F --> G
F --> H
I -. 规范 .-> C
J -. 参考 .-> C
K -. 指引 .-> C
```

图示来源
- [packages/mcp-server/src/index.ts:1-56](file://packages/mcp-server/src/index.ts#L1-L56)
- [packages/mcp-server/src/server-toolsets.ts:1-189](file://packages/mcp-server/src/server-toolsets.ts#L1-L189)
- [packages/mcp-server/src/tools/callback-tools.ts:1-800](file://packages/mcp-server/src/tools/callback-tools.ts#L1-L800)
- [packages/mcp-server/src/tools/callback-outbox.ts:1-206](file://packages/mcp-server/src/tools/callback-outbox.ts#L1-L206)
- [packages/mcp-server/src/tools/degradation.ts:1-123](file://packages/mcp-server/src/tools/degradation.ts#L1-L123)
- [packages/api/src/routes/capabilities-mcp-write.ts:1-505](file://packages/api/src/routes/capabilities-mcp-write.ts#L1-L505)
- [packages/api/src/config/capabilities/mcp-config-adapters.ts:1-662](file://packages/api/src/config/capabilities/mcp-config-adapters.ts#L1-L662)
- [packages/api/src/routes/mcp-probe.ts](file://packages/api/src/routes/mcp-probe.ts)
- [cat-cafe-skills/refs/mcp-tool-description-standard.md:1-97](file://cat-cafe-skills/refs/mcp-tool-description-standard.md#L1-L97)
- [cat-cafe-skills/refs/mcp-callbacks.md:1-53](file://cat-cafe-skills/refs/mcp-callbacks.md#L1-L53)
- [docs/decisions/037-mcp-tool-cognitive-entry-points.md:1-58](file://docs/decisions/037-mcp-tool-cognitive-entry-points.md#L1-L58)

章节来源
- [packages/mcp-server/src/index.ts:1-56](file://packages/mcp-server/src/index.ts#L1-L56)
- [packages/mcp-server/src/server-toolsets.ts:1-189](file://packages/mcp-server/src/server-toolsets.ts#L1-L189)
- [packages/api/src/config/capabilities/mcp-config-adapters.ts:1-662](file://packages/api/src/config/capabilities/mcp-config-adapters.ts#L1-L662)
- [packages/api/src/routes/capabilities-mcp-write.ts:1-505](file://packages/api/src/routes/capabilities-mcp-write.ts#L1-L505)

## 核心组件
- MCP 服务器入口与连接
  - 创建 MCP 服务器实例，注册完整工具集，并通过 STDIO 传输接入宿主模型
  - 启动刷新循环以维持回调令牌活性，安装退出处理器保证优雅停机
- 工具集注册与只读控制
  - 基于只读模式与代理密钥可用性动态筛选工具集合
  - 将协作、记忆、信号、音频、金融等工具集统一注册
- 回调桥接与认证
  - 支持基于调用凭证与代理密钥两种认证路径
  - 自动构建认证头，解析结构化失败原因，提供人类可读提示
- 回调出站持久化与重试
  - 在网络不可达或非幂等失败时持久化待发送条目，按指数退避重试
- 降级策略框架
  - 针对可降级的认证失败（如过期/未知调用）提供显式降级策略
  - 对无降级路径的工具明确提示，避免静默回退

章节来源
- [packages/mcp-server/src/index.ts:1-56](file://packages/mcp-server/src/index.ts#L1-L56)
- [packages/mcp-server/src/server-toolsets.ts:1-189](file://packages/mcp-server/src/server-toolsets.ts#L1-L189)
- [packages/mcp-server/src/tools/callback-tools.ts:1-800](file://packages/mcp-server/src/tools/callback-tools.ts#L1-L800)
- [packages/mcp-server/src/tools/callback-outbox.ts:1-206](file://packages/mcp-server/src/tools/callback-outbox.ts#L1-L206)
- [packages/mcp-server/src/tools/degradation.ts:1-123](file://packages/mcp-server/src/tools/degradation.ts#L1-L123)

## 架构总览
MCP 集成采用“服务端 MCP + API 写入 + 文档规范”的分层设计：
- 服务端 MCP 服务器暴露工具接口，通过回调桥接至 API
- API 提供 MCP 配置写入、探测与审计，确保多平台一致性
- 技能与参考文档定义工具描述与回调映射，指导工具使用与排错

```mermaid
sequenceDiagram
participant Model as "模型/宿主"
participant MCP as "MCP 服务器"
participant CB as "回调工具"
participant OB as "回调出站队列"
participant API as "API 服务"
Model->>MCP : 调用 MCP 工具
MCP->>CB : 解析输入与认证
CB->>OB : 可重试场景入队
CB->>API : 发送回调请求
API-->>CB : 返回结果/错误
CB-->>MCP : 包装工具结果
MCP-->>Model : 返回工具执行结果
Note over OB,API : 异常时持久化并按退避重试
```

图示来源
- [packages/mcp-server/src/tools/callback-tools.ts:175-240](file://packages/mcp-server/src/tools/callback-tools.ts#L175-L240)
- [packages/mcp-server/src/tools/callback-outbox.ts:106-170](file://packages/mcp-server/src/tools/callback-outbox.ts#L106-L170)
- [packages/api/src/routes/capabilities-mcp-write.ts:156-295](file://packages/api/src/routes/capabilities-mcp-write.ts#L156-L295)

## 详细组件分析

### MCP 服务器与工具集注册
- 服务器入口
  - 初始化 Cat Café 目录，创建 MCP 服务器实例，注册完整工具集并通过 STDIO 传输接入
  - 启动刷新循环与退出处理器，确保长会话中回调令牌活性与优雅停机
- 工具集注册
  - 只读模式下仅注册白名单工具；具备代理密钥时开放回调认证写类工具
  - 工具集包括协作、记忆、信号、音频、金融等模块，统一通过注册器注册

```mermaid
classDiagram
class McpServer {
+tool(name, description, inputSchema, handler)
}
class ServerToolsets {
+registerFullToolset(server)
+registerCollabToolset(server)
+registerMemoryToolset(server)
+registerSignalToolset(server)
+registerLimbToolset(server)
+registerAudioToolset(server)
+registerFinanceToolset(server)
}
class CallbackTools {
+handlePostMessage()
+handleGetThreadContext()
+handleListThreads()
+callbackPost()
+callbackGet()
}
class CallbackOutbox {
+sendCallbackRequest()
+flushOutbox()
}
class Degradation {
+withDegradation()
}
ServerToolsets --> McpServer : "注册工具"
ServerToolsets --> CallbackTools : "组合"
CallbackTools --> CallbackOutbox : "可选持久化"
CallbackTools --> Degradation : "认证降级"
```

图示来源
- [packages/mcp-server/src/index.ts:23-46](file://packages/mcp-server/src/index.ts#L23-L46)
- [packages/mcp-server/src/server-toolsets.ts:181-189](file://packages/mcp-server/src/server-toolsets.ts#L181-L189)
- [packages/mcp-server/src/tools/callback-tools.ts:535-646](file://packages/mcp-server/src/tools/callback-tools.ts#L535-L646)
- [packages/mcp-server/src/tools/callback-outbox.ts:172-206](file://packages/mcp-server/src/tools/callback-outbox.ts#L172-L206)
- [packages/mcp-server/src/tools/degradation.ts:64-80](file://packages/mcp-server/src/tools/degradation.ts#L64-L80)

章节来源
- [packages/mcp-server/src/index.ts:1-56](file://packages/mcp-server/src/index.ts#L1-L56)
- [packages/mcp-server/src/server-toolsets.ts:1-189](file://packages/mcp-server/src/server-toolsets.ts#L1-L189)

### 回调桥接与认证
- 凭证解析与认证头构建
  - 支持调用凭证（调用 ID + 回调令牌）与代理密钥两种路径
  - 自动构建认证头，优先使用头部传递凭证
- 结构化失败原因解析
  - 从 401/400 错误中提取结构化原因标签，用于后续路由与降级决策
  - 对路由失败提供人类可读前缀与替代建议
- 输入校验与路由约束
  - 严格校验输入参数，针对跨线程投递与同线程投递施加不同路由约束
  - 对提及解析进行早期拒绝，减少不必要的 HTTP 往返

```mermaid
flowchart TD
Start(["开始"]) --> ParseCfg["解析回调配置<br/>调用凭证/代理密钥"]
ParseCfg --> BuildHdr["构建认证头"]
BuildHdr --> CallAPI["发送回调请求"]
CallAPI --> Resp{"响应成功?"}
Resp --> |是| WrapOK["包装成功结果"]
Resp --> |否| ParseErr["解析结构化原因"]
ParseErr --> IsDeg{"是否可降级?"}
IsDeg --> |是| Policy["执行降级策略"]
IsDeg --> |否| Hint["附加人类可读提示"]
Policy --> WrapOK
Hint --> WrapErr["包装错误结果"]
WrapOK --> End(["结束"])
WrapErr --> End
```

图示来源
- [packages/mcp-server/src/tools/callback-tools.ts:108-130](file://packages/mcp-server/src/tools/callback-tools.ts#L108-L130)
- [packages/mcp-server/src/tools/callback-tools.ts:175-240](file://packages/mcp-server/src/tools/callback-tools.ts#L175-L240)
- [packages/mcp-server/src/tools/callback-tools.ts:38-48](file://packages/mcp-server/src/tools/callback-tools.ts#L38-L48)
- [packages/mcp-server/src/tools/degradation.ts:64-80](file://packages/mcp-server/src/tools/degradation.ts#L64-L80)

章节来源
- [packages/mcp-server/src/tools/callback-tools.ts:1-800](file://packages/mcp-server/src/tools/callback-tools.ts#L1-L800)
- [packages/mcp-server/src/tools/degradation.ts:1-123](file://packages/mcp-server/src/tools/degradation.ts#L1-L123)

### 回调出站持久化与重试
- 出站队列
  - 在启用时持久化待发送条目，按序号与 UUID 命名文件，支持批量刷新
  - 对超过最大尝试次数或不可重试错误的条目进行清理
- 重试策略
  - 使用指数退避延迟，结合最大尝试次数与批量刷新上限
  - 对历史条目进行兼容迁移（从请求体迁移至头部）

```mermaid
flowchart TD
QStart(["入队"]) --> CheckEnable{"出站启用?"}
CheckEnable --> |否| DirectCall["直接调用 API"]
CheckEnable --> |是| Flush["批量刷新队列"]
Flush --> Pick["选取待处理文件"]
Pick --> Proc["重命名为处理中"]
Proc --> Send["发送请求(带退避)"]
Send --> Sent{"发送成功?"}
Sent --> |是| Clean["删除处理中文件"]
Sent --> |否| Retryable{"可重试?"}
Retryable --> |否| Drop["丢弃并记录"]
Retryable --> |是| Update["更新尝试计数与错误"]
Update --> Rename["重命名回原文件"]
DirectCall --> Done(["完成"])
Clean --> Done
Drop --> Done
Rename --> Done
```

图示来源
- [packages/mcp-server/src/tools/callback-outbox.ts:106-170](file://packages/mcp-server/src/tools/callback-outbox.ts#L106-L170)
- [packages/mcp-server/src/tools/callback-outbox.ts:172-206](file://packages/mcp-server/src/tools/callback-outbox.ts#L172-L206)

章节来源
- [packages/mcp-server/src/tools/callback-outbox.ts:1-206](file://packages/mcp-server/src/tools/callback-outbox.ts#L1-L206)

### MCP 配置适配器与写入路径
- 多平台配置读写
  - 支持 Claude (.mcp.json)、Codex (.codex/config.toml)、Gemini (.gemini/settings.json)、Antigravity (~/.gemini/antigravity/mcp_config.json)、Kimi (.kimi/mcp.json)
  - 归一化为内部 McpServerDescriptor 模型，保留用户自有服务器，清理废弃托管条目
- 写入路径
  - 提供安装预览、创建/覆盖、软/硬删除、环境补丁等操作
  - 生成各平台 CLI 配置，执行 MCP 探测与审计日志记录

```mermaid
sequenceDiagram
participant Client as "客户端"
participant API as "capabilities-mcp-write.ts"
participant Adapter as "mcp-config-adapters.ts"
participant Probe as "mcp-probe.ts"
Client->>API : POST /api/capabilities/mcp/install
API->>Adapter : 读取/合并/写入配置
API->>Probe : 可选探测
Probe-->>API : 连接状态/工具列表
API-->>Client : 安装结果/探测信息
```

图示来源
- [packages/api/src/routes/capabilities-mcp-write.ts:156-295](file://packages/api/src/routes/capabilities-mcp-write.ts#L156-L295)
- [packages/api/src/config/capabilities/mcp-config-adapters.ts:294-592](file://packages/api/src/config/capabilities/mcp-config-adapters.ts#L294-L592)
- [packages/api/src/routes/mcp-probe.ts](file://packages/api/src/routes/mcp-probe.ts)

章节来源
- [packages/api/src/config/capabilities/mcp-config-adapters.ts:1-662](file://packages/api/src/config/capabilities/mcp-config-adapters.ts#L1-L662)
- [packages/api/src/routes/capabilities-mcp-write.ts:1-505](file://packages/api/src/routes/capabilities-mcp-write.ts#L1-L505)

### 工具描述标准与认知入口
- 工具描述五要素
  - 做什么、何时用、不做什么、产物、GOTCHA
  - inputSchema 原则：枚举优于自由文本、描述带单位、禁止额外字段、字段名一致、必填清晰、错误消息包含字段、类型/范围与示例
- 认知入口优先级
  - MCP 工具描述 > 相关技能/SOP 文档 > 能力唤醒索引/L0 快速索引 > 旧版 MCP_TOOLS_SECTION（仅在特定兼容场景）

章节来源
- [cat-cafe-skills/refs/mcp-tool-description-standard.md:1-97](file://cat-cafe-skills/refs/mcp-tool-description-standard.md#L1-L97)
- [docs/decisions/037-mcp-tool-cognitive-entry-points.md:1-58](file://docs/decisions/037-mcp-tool-cognitive-entry-points.md#L1-L58)

### 回调 API 参考与凭证说明
- 工具与底层路由映射
  - 如 post_message ↔ /api/callbacks/post-message、get_thread_context ↔ /api/callbacks/thread-context 等
- 凭证与常见失败
  - 调用回调 401：回调令牌过期或对应调用不在注册表
  - 共享 Antigravity MCP 缺凭证：传入 agentKeyCatId 选择侧车密钥
  - 工具目录缺失：按能力表面追踪缺口，不将 HTTP 路由作为主路径

章节来源
- [cat-cafe-skills/refs/mcp-callbacks.md:1-53](file://cat-cafe-skills/refs/mcp-callbacks.md#L1-L53)

## 依赖关系分析
- 组件耦合
  - 服务器工具集与回调工具强关联，回调工具依赖出站队列与降级策略
  - API 写入路径依赖配置适配器与探测器，形成闭环
- 外部依赖
  - 通过 STDIO 与宿主模型交互
  - 通过 HTTP 与 API 服务通信

```mermaid
graph LR
Index["index.ts"] --> Toolsets["server-toolsets.ts"]
Toolsets --> CallbackTools["callback-tools.ts"]
CallbackTools --> Outbox["callback-outbox.ts"]
CallbackTools --> Deg["degradation.ts"]
CapWrite["capabilities-mcp-write.ts"] --> Adapters["mcp-config-adapters.ts"]
CapWrite --> Probe["mcp-probe.ts"]
```

图示来源
- [packages/mcp-server/src/index.ts:1-56](file://packages/mcp-server/src/index.ts#L1-L56)
- [packages/mcp-server/src/server-toolsets.ts:1-189](file://packages/mcp-server/src/server-toolsets.ts#L1-L189)
- [packages/mcp-server/src/tools/callback-tools.ts:1-800](file://packages/mcp-server/src/tools/callback-tools.ts#L1-L800)
- [packages/mcp-server/src/tools/callback-outbox.ts:1-206](file://packages/mcp-server/src/tools/callback-outbox.ts#L1-L206)
- [packages/mcp-server/src/tools/degradation.ts:1-123](file://packages/mcp-server/src/tools/degradation.ts#L1-L123)
- [packages/api/src/routes/capabilities-mcp-write.ts:1-505](file://packages/api/src/routes/capabilities-mcp-write.ts#L1-L505)
- [packages/api/src/config/capabilities/mcp-config-adapters.ts:1-662](file://packages/api/src/config/capabilities/mcp-config-adapters.ts#L1-L662)
- [packages/api/src/routes/mcp-probe.ts](file://packages/api/src/routes/mcp-probe.ts)

章节来源
- [packages/mcp-server/src/index.ts:1-56](file://packages/mcp-server/src/index.ts#L1-L56)
- [packages/mcp-server/src/server-toolsets.ts:1-189](file://packages/mcp-server/src/server-toolsets.ts#L1-L189)
- [packages/api/src/routes/capabilities-mcp-write.ts:1-505](file://packages/api/src/routes/capabilities-mcp-write.ts#L1-L505)

## 性能考量
- 工具注册与只读白名单
  - 通过只读模式与代理密钥开关减少工具暴露面，降低认证与授权开销
- 回调重试与批量刷新
  - 控制最大尝试次数与批量刷新上限，避免队列膨胀
  - 指数退避降低对下游 API 的冲击
- 环境变量与工作区隔离
  - 通过环境变量限制工作区访问，避免不必要的文件系统扫描

## 故障排查指南
- 回调失败定位
  - 检查回调配置是否存在、调用凭证是否完整、代理密钥是否正确
  - 关注结构化原因标签，区分过期/未知调用与无效令牌/过期调用
- 出站队列问题
  - 检查出站目录权限与磁盘空间，确认文件命名与处理中文件状态
  - 调整最大尝试次数与批量刷新上限
- 配置写入异常
  - 使用安装预览验证请求体，检查敏感占位符与环境变量键值合法性
  - 通过审计日志核对变更前后状态

章节来源
- [packages/mcp-server/src/tools/callback-tools.ts:132-134](file://packages/mcp-server/src/tools/callback-tools.ts#L132-L134)
- [packages/mcp-server/src/tools/callback-outbox.ts:40-62](file://packages/mcp-server/src/tools/callback-outbox.ts#L40-L62)
- [packages/api/src/routes/capabilities-mcp-write.ts:48-79](file://packages/api/src/routes/capabilities-mcp-write.ts#L48-L79)

## 结论
MCP 集成在 Clowder AI 中通过“服务端 MCP 服务器 + API 写入 + 文档规范”形成闭环：服务端提供稳定工具接口与回调桥接，API 层确保多平台配置一致性与可观测性，技能与参考文档保障工具可用性与可发现性。通过只读白名单、降级策略与出站队列，系统在复杂网络环境下仍能保持高可靠与易维护性。

## 附录
- 启动脚本中的 MCP 服务器路径设置
  - Windows 启动脚本会设置 MCP 服务器路径环境变量，便于 API 启动生命周期协调嵌入式服务
- 技能同步脚本
  - 自动同步技能目录到多平台 skills 目录，确保工具与技能一致

章节来源
- [scripts/start-windows.ps1:467-472](file://scripts/start-windows.ps1#L467-L472)
- [scripts/sync-skills.sh:1-155](file://scripts/sync-skills.sh#L1-L155)