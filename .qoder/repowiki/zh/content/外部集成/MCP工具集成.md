# MCP工具集成

<cite>
**本文引用的文件**
- [packages/mcp-server/src/index.ts](file://packages/mcp-server/src/index.ts)
- [packages/mcp-server/src/server-toolsets.ts](file://packages/mcp-server/src/server-toolsets.ts)
- [packages/mcp-server/src/tools/callback-tools.ts](file://packages/mcp-server/src/tools/callback-tools.ts)
- [packages/mcp-server/src/tools/callback-outbox.ts](file://packages/mcp-server/src/tools/callback-outbox.ts)
- [packages/mcp-server/src/tools/degradation.ts](file://packages/mcp-server/src/tools/degradation.ts)
- [packages/api/src/config/capabilities/mcp-config-adapters.ts](file://packages/api/src/config/capabilities/mcp-config-adapters.ts)
- [packages/api/src/routes/mcp-probe.ts](file://packages/api/src/routes/mcp-probe.ts)
- [cat-cafe-skills/refs/mcp-tool-description-standard.md](file://cat-cafe-skills/refs/mcp-tool-description-standard.md)
- [cat-cafe-skills/refs/mcp-callbacks.md](file://cat-cafe-skills/refs/mcp-callbacks.md)
- [docs/decisions/037-mcp-tool-cognitive-entry-points.md](file://docs/decisions/037-mcp-tool-cognitive-entry-points.md)
- [cat-cafe-skills/browser-automation/refs/playwright-mcp.md](file://cat-cafe-skills/browser-automation/refs/playwright-mcp.md)
- [scripts/start-windows.ps1](file://scripts/start-windows.ps1)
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
本文件面向希望在Cat Cafe体系中集成与扩展MCP（Model Context Protocol）工具的开发者，系统阐述MCP工具描述标准、认知入口点设计、工具注册与发现机制、MCP服务器配置、工具调用协议与回调处理流程，并提供工具描述模板、参数校验与结果格式化规范、自定义MCP工具开发指南、调试技巧与性能监控方法，以及与技能框架的集成方式与工具链扩展机制。

## 项目结构
本仓库围绕“MCP工具服务端 + API配置适配 + 能力探测 + 技能与认知入口”四个维度组织代码：
- MCP服务端：统一入口、工具集注册、回调与降级策略
- API侧：MCP配置适配器（多客户端格式）、能力探测
- 技能与认知：工具描述标准、回调HTTP API参考、认知入口点决策
- 浏览器自动化：Playwright MCP参考与定位

```mermaid
graph TB
subgraph "MCP服务端"
A["packages/mcp-server/src/index.ts<br/>统一入口与连接"]
B["packages/mcp-server/src/server-toolsets.ts<br/>工具集注册"]
C["packages/mcp-server/src/tools/callback-tools.ts<br/>回调工具"]
D["packages/mcp-server/src/tools/callback-outbox.ts<br/>回调持久化队列"]
E["packages/mcp-server/src/tools/degradation.ts<br/>降级策略"]
end
subgraph "API侧"
F["packages/api/src/config/capabilities/mcp-config-adapters.ts<br/>配置适配器"]
G["packages/api/src/routes/mcp-probe.ts<br/>能力探测"]
end
subgraph "技能与认知"
H["cat-cafe-skills/refs/mcp-tool-description-standard.md<br/>工具描述标准"]
I["cat-cafe-skills/refs/mcp-callbacks.md<br/>回调HTTP API参考"]
J["docs/decisions/037-mcp-tool-cognitive-entry-points.md<br/>认知入口点决策"]
K["cat-cafe-skills/browser-automation/refs/playwright-mcp.md<br/>Playwright MCP参考"]
end
A --> B
B --> C
C --> D
C --> E
F --> A
G --> A
H --> B
I --> C
J --> B
K --> A
```

**图表来源**
- [packages/mcp-server/src/index.ts:1-56](file://packages/mcp-server/src/index.ts#L1-L56)
- [packages/mcp-server/src/server-toolsets.ts:1-189](file://packages/mcp-server/src/server-toolsets.ts#L1-L189)
- [packages/mcp-server/src/tools/callback-tools.ts:1-800](file://packages/mcp-server/src/tools/callback-tools.ts#L1-L800)
- [packages/mcp-server/src/tools/callback-outbox.ts:1-206](file://packages/mcp-server/src/tools/callback-outbox.ts#L1-L206)
- [packages/mcp-server/src/tools/degradation.ts:1-123](file://packages/mcp-server/src/tools/degradation.ts#L1-L123)
- [packages/api/src/config/capabilities/mcp-config-adapters.ts:1-662](file://packages/api/src/config/capabilities/mcp-config-adapters.ts#L1-L662)
- [packages/api/src/routes/mcp-probe.ts:1-149](file://packages/api/src/routes/mcp-probe.ts#L1-L149)
- [cat-cafe-skills/refs/mcp-tool-description-standard.md:1-97](file://cat-cafe-skills/refs/mcp-tool-description-standard.md#L1-L97)
- [cat-cafe-skills/refs/mcp-callbacks.md:1-53](file://cat-cafe-skills/refs/mcp-callbacks.md#L1-L53)
- [docs/decisions/037-mcp-tool-cognitive-entry-points.md:1-58](file://docs/decisions/037-mcp-tool-cognitive-entry-points.md#L1-L58)
- [cat-cafe-skills/browser-automation/refs/playwright-mcp.md:1-41](file://cat-cafe-skills/browser-automation/refs/playwright-mcp.md#L1-L41)

**章节来源**
- [packages/mcp-server/src/index.ts:1-56](file://packages/mcp-server/src/index.ts#L1-L56)
- [packages/mcp-server/src/server-toolsets.ts:1-189](file://packages/mcp-server/src/server-toolsets.ts#L1-L189)
- [packages/api/src/config/capabilities/mcp-config-adapters.ts:1-662](file://packages/api/src/config/capabilities/mcp-config-adapters.ts#L1-L662)
- [packages/api/src/routes/mcp-probe.ts:1-149](file://packages/api/src/routes/mcp-probe.ts#L1-L149)
- [cat-cafe-skills/refs/mcp-tool-description-standard.md:1-97](file://cat-cafe-skills/refs/mcp-tool-description-standard.md#L1-L97)
- [cat-cafe-skills/refs/mcp-callbacks.md:1-53](file://cat-cafe-skills/refs/mcp-callbacks.md#L1-L53)
- [docs/decisions/037-mcp-tool-cognitive-entry-points.md:1-58](file://docs/decisions/037-mcp-tool-cognitive-entry-points.md#L1-L58)
- [cat-cafe-skills/browser-automation/refs/playwright-mcp.md:1-41](file://cat-cafe-skills/browser-automation/refs/playwright-mcp.md#L1-L41)

## 核心组件
- MCP服务端统一入口与连接：负责创建MCP服务器实例、注册完整工具集、建立stdio传输通道，并在长会话中维持回调令牌活性。
- 工具集注册：按协作、记忆、信号、肢体、音频、金融等域划分工具集，支持只读模式白名单与代理密钥工具的条件开放。
- 回调工具：封装回调配置解析、鉴权头构建、HTTP请求发送、错误原因解析与人类可读提示、跨线程路由保护等。
- 回调持久化队列：在不可达或非retryable失败时持久化待重试，支持批量flush与最大尝试次数控制。
- 降级策略：针对可降级的认证失败（如过期/未知invocation）提供声明式降级策略，标记DEGRADED以供上层感知。
- API配置适配器：统一读写Claude/Codex/Gemini/Antigravity/Kimi等客户端的MCP配置，注入安全环境变量与工作区隔离。
- 能力探测：通过client连接stdo服务器并列举工具，返回连接状态与工具清单，支持超时策略与慢启动场景。
- 技能与认知：工具描述标准、回调HTTP API参考、认知入口点优先级决策、Playwright MCP参考。

**章节来源**
- [packages/mcp-server/src/index.ts:1-56](file://packages/mcp-server/src/index.ts#L1-L56)
- [packages/mcp-server/src/server-toolsets.ts:1-189](file://packages/mcp-server/src/server-toolsets.ts#L1-L189)
- [packages/mcp-server/src/tools/callback-tools.ts:1-800](file://packages/mcp-server/src/tools/callback-tools.ts#L1-L800)
- [packages/mcp-server/src/tools/callback-outbox.ts:1-206](file://packages/mcp-server/src/tools/callback-outbox.ts#L1-L206)
- [packages/mcp-server/src/tools/degradation.ts:1-123](file://packages/mcp-server/src/tools/degradation.ts#L1-L123)
- [packages/api/src/config/capabilities/mcp-config-adapters.ts:1-662](file://packages/api/src/config/capabilities/mcp-config-adapters.ts#L1-L662)
- [packages/api/src/routes/mcp-probe.ts:1-149](file://packages/api/src/routes/mcp-probe.ts#L1-L149)
- [cat-cafe-skills/refs/mcp-tool-description-standard.md:1-97](file://cat-cafe-skills/refs/mcp-tool-description-standard.md#L1-L97)
- [cat-cafe-skills/refs/mcp-callbacks.md:1-53](file://cat-cafe-skills/refs/mcp-callbacks.md#L1-L53)
- [docs/decisions/037-mcp-tool-cognitive-entry-points.md:1-58](file://docs/decisions/037-mcp-tool-cognitive-entry-points.md#L1-L58)
- [cat-cafe-skills/browser-automation/refs/playwright-mcp.md:1-41](file://cat-cafe-skills/browser-automation/refs/playwright-mcp.md#L1-L41)

## 架构总览
MCP工具集成采用“服务端工具集 + API配置适配 + 能力探测 + 技能与认知入口”的分层架构。服务端通过stdio与客户端交互，工具集按域划分并受只读/代理密钥策略控制；API侧负责多客户端MCP配置的读写与清理；能力探测用于UI展示与健康检查；技能与认知文档确保工具描述与路由清晰。

```mermaid
sequenceDiagram
participant Client as "MCP客户端"
participant Server as "MCP服务端"
participant Tools as "回调工具"
participant Outbox as "回调队列"
participant API as "API回调端点"
Client->>Server : "列出工具/调用工具"
Server->>Tools : "执行工具处理器"
Tools->>Outbox : "启用队列时持久化请求"
Tools->>API : "发送HTTP回调请求"
API-->>Tools : "返回响应/错误"
Tools-->>Server : "封装ToolResult"
Server-->>Client : "返回工具结果"
```

**图表来源**
- [packages/mcp-server/src/index.ts:1-56](file://packages/mcp-server/src/index.ts#L1-L56)
- [packages/mcp-server/src/server-toolsets.ts:1-189](file://packages/mcp-server/src/server-toolsets.ts#L1-L189)
- [packages/mcp-server/src/tools/callback-tools.ts:1-800](file://packages/mcp-server/src/tools/callback-tools.ts#L1-L800)
- [packages/mcp-server/src/tools/callback-outbox.ts:1-206](file://packages/mcp-server/src/tools/callback-outbox.ts#L1-L206)

## 详细组件分析

### MCP服务端统一入口与连接
- 创建MCP服务器实例，设置名称与版本
- 注册完整工具集（协作/记忆/信号/肢体/音频/金融）
- 使用stdio传输通道连接客户端
- 启动刷新循环以维持回调令牌活性，并安装退出处理

```mermaid
flowchart TD
Start(["进程启动"]) --> Create["创建MCP服务器实例"]
Create --> Register["注册完整工具集"]
Register --> Transport["创建stdio传输"]
Transport --> Connect["连接客户端"]
Connect --> Refresh["启动刷新循环"]
Refresh --> Shutdown["安装退出处理"]
Shutdown --> End(["运行中"])
```

**图表来源**
- [packages/mcp-server/src/index.ts:1-56](file://packages/mcp-server/src/index.ts#L1-L56)

**章节来源**
- [packages/mcp-server/src/index.ts:1-56](file://packages/mcp-server/src/index.ts#L1-L56)

### 工具集注册与域划分
- 工具集按协作、记忆、信号、肢体、音频、金融划分
- 支持只读模式白名单与代理密钥工具的条件开放
- 通过统一注册函数将工具定义映射为MCP工具

```mermaid
classDiagram
class ServerToolsets {
+registerCollabToolset(server)
+registerMemoryToolset(server)
+registerSignalToolset(server)
+registerLimbToolset(server)
+registerAudioToolset(server)
+registerFinanceToolset(server)
+registerFullToolset(server)
}
class ToolDef {
+string name
+string description
+object inputSchema
+handler(args) Promise
}
ServerToolsets --> ToolDef : "注册"
```

**图表来源**
- [packages/mcp-server/src/server-toolsets.ts:1-189](file://packages/mcp-server/src/server-toolsets.ts#L1-L189)

**章节来源**
- [packages/mcp-server/src/server-toolsets.ts:1-189](file://packages/mcp-server/src/server-toolsets.ts#L1-L189)

### 回调工具：认证、路由与错误提示
- 解析回调配置（API URL、回调令牌、代理密钥）
- 构建鉴权头（支持x-invocation-id/x-callback-token或x-agent-key-secret）
- 发送HTTP请求（支持GET/POST），解析400中的CatRoutingError并生成人类可读前缀
- 对@mentions存在但路由失败的情况给出提示建议

```mermaid
sequenceDiagram
participant Tool as "回调工具"
participant Config as "回调配置"
participant API as "API回调端点"
Tool->>Config : "解析回调配置"
Tool->>Tool : "构建鉴权头"
Tool->>API : "发送回调请求"
API-->>Tool : "返回响应/错误"
alt "400 CatRoutingError"
Tool->>Tool : "格式化路由错误前缀"
end
Tool-->>Tool : "返回ToolResult"
```

**图表来源**
- [packages/mcp-server/src/tools/callback-tools.ts:1-800](file://packages/mcp-server/src/tools/callback-tools.ts#L1-L800)

**章节来源**
- [packages/mcp-server/src/tools/callback-tools.ts:1-800](file://packages/mcp-server/src/tools/callback-tools.ts#L1-L800)

### 回调持久化队列：重试与容错
- 在启用队列时持久化不可达请求
- 支持批量flush与最大尝试次数
- 对遗留条目进行头部迁移修复

```mermaid
flowchart TD
Req["发起回调请求"] --> Retry{"是否可重试?"}
Retry --> |否| Enqueue["持久化入队"]
Retry --> |是| Done["直接返回成功"]
Enqueue --> Flush["批量flush"]
Flush --> Send["重放请求"]
Send --> Success{"成功?"}
Success --> |是| Remove["移除队列文件"]
Success --> |否| Backoff["增加尝试计数/延迟"]
Backoff --> Persist["更新队列文件"]
```

**图表来源**
- [packages/mcp-server/src/tools/callback-outbox.ts:1-206](file://packages/mcp-server/src/tools/callback-outbox.ts#L1-L206)

**章节来源**
- [packages/mcp-server/src/tools/callback-outbox.ts:1-206](file://packages/mcp-server/src/tools/callback-outbox.ts#L1-L206)

### 降级策略：可降级认证失败的声明式处理
- 仅对可降级的认证失败（过期/未知invocation）触发降级
- 支持无降级路径（kind:'none'）与自定义降级策略
- 成功降级时标记DEGRADED，便于上层感知

```mermaid
flowchart TD
Call["调用主请求"] --> Result{"是否错误?"}
Result --> |否| Return["返回原结果"]
Result --> |是| Reason["解析认证失败原因"]
Reason --> |不可降级| Return
Reason --> |可降级| Policy{"降级策略"}
Policy --> |none| Hint["附加不可降级提示"]
Policy --> |custom| Fallback["执行自定义降级"]
Fallback --> Mark["标记DEGRADED"]
Hint --> Return
Mark --> Return
```

**图表来源**
- [packages/mcp-server/src/tools/degradation.ts:1-123](file://packages/mcp-server/src/tools/degradation.ts#L1-L123)

**章节来源**
- [packages/mcp-server/src/tools/degradation.ts:1-123](file://packages/mcp-server/src/tools/degradation.ts#L1-L123)

### API配置适配器：多客户端MCP配置读写
- 统一读取Claude/Codex/Gemini/Antigravity/Kimi的MCP配置
- 写入时合并用户自有服务器，清理已弃用托管条目
- 注入安全环境变量（API URL、只读模式、工作区隔离）
- 为Antigravity/Miki/Gemini注入占位符以支持动态注入

```mermaid
flowchart TD
Read["读取客户端MCP配置"] --> Normalize["转换为内部描述符"]
Normalize --> Merge["合并用户自有服务器"]
Merge --> Clean["清理已弃用托管条目"]
Clean --> Write["写回目标格式"]
Write --> Inject["注入安全环境变量/占位符"]
```

**图表来源**
- [packages/api/src/config/capabilities/mcp-config-adapters.ts:1-662](file://packages/api/src/config/capabilities/mcp-config-adapters.ts#L1-L662)

**章节来源**
- [packages/api/src/config/capabilities/mcp-config-adapters.ts:1-662](file://packages/api/src/config/capabilities/mcp-config-adapters.ts#L1-L662)

### 能力探测：连接与工具清单
- 通过client连接stdo服务器并列举工具
- 返回连接状态与去重后的工具清单
- 支持超时策略与慢启动场景（npx/pnpm/dlx、Docker网关）

```mermaid
sequenceDiagram
participant Probe as "探测器"
participant Client as "MCP客户端"
participant Server as "MCP服务端"
Probe->>Client : "创建客户端并连接"
Client->>Server : "连接(stdio)"
Probe->>Client : "列举工具"
Client-->>Probe : "返回工具清单"
Probe-->>Probe : "规范化/超时处理"
```

**图表来源**
- [packages/api/src/routes/mcp-probe.ts:1-149](file://packages/api/src/routes/mcp-probe.ts#L1-L149)

**章节来源**
- [packages/api/src/routes/mcp-probe.ts:1-149](file://packages/api/src/routes/mcp-probe.ts#L1-L149)

### 工具描述标准与认知入口点
- 工具描述五要素：做什么、何时用、不做什么、产物、GOTCHA
- inputSchema规范：枚举优先、字段描述带单位/格式、禁止额外字段、必填明确、约束描述
- 错误返回规范：字段错误、期望类型/范围、正确示例
- 认知入口点优先级：工具schema元数据 > 相关技能/SOP文档 > 能力唤醒索引/L0快速索引 > 传统提示目录（仅在兼容场景）

**章节来源**
- [cat-cafe-skills/refs/mcp-tool-description-standard.md:1-97](file://cat-cafe-skills/refs/mcp-tool-description-standard.md#L1-L97)
- [docs/decisions/037-mcp-tool-cognitive-entry-points.md:1-58](file://docs/decisions/037-mcp-tool-cognitive-entry-points.md#L1-L58)

### 回调HTTP API参考
- 默认使用cat_cafe_*工具，不手写回调HTTP
- 维护者参考：post-message、thread-context、thread-cats、list-threads、feat-index、pending-mentions、ack-mentions、task管理、PR跟踪、证据检索、权限请求/状态、rich block、游戏行动、workflow告示牌、投票等
- 凭证：回调凭据或代理密钥自动处理，避免在技能示例中拼接敏感信息

**章节来源**
- [cat-cafe-skills/refs/mcp-callbacks.md:1-53](file://cat-cafe-skills/refs/mcp-callbacks.md#L1-L53)

### Playwright MCP参考
- 官方MCP server，面向原生MCP客户端，提供结构化浏览器工具
- 适合常规网页自动化、截图、Console、页面检查
- 不是localhost预览入口，也不一定是最顺手的登录态接管默认解法

**章节来源**
- [cat-cafe-skills/browser-automation/refs/playwright-mcp.md:1-41](file://cat-cafe-skills/browser-automation/refs/playwright-mcp.md#L1-L41)

## 依赖关系分析
- MCP服务端依赖工具集模块，工具集再依赖具体工具实现（回调、内存、信号、金融等）
- 回调工具依赖回调队列与降级策略
- API配置适配器与能力探测分别独立于工具集，但共同服务于多客户端MCP生态
- 技能与认知文档为工具描述与路由提供规范与优先级

```mermaid
graph LR
Index["index.ts"] --> Toolsets["server-toolsets.ts"]
Toolsets --> CallbackTools["callback-tools.ts"]
CallbackTools --> Outbox["callback-outbox.ts"]
CallbackTools --> Degradation["degradation.ts"]
Config["mcp-config-adapters.ts"] --> Index
Probe["mcp-probe.ts"] --> Index
Standards["mcp-tool-description-standard.md"] --> Toolsets
Refs["mcp-callbacks.md"] --> CallbackTools
Decision["037-mcp-tool-cognitive-entry-points.md"] --> Toolsets
Playwright["playwright-mcp.md"] --> Index
```

**图表来源**
- [packages/mcp-server/src/index.ts:1-56](file://packages/mcp-server/src/index.ts#L1-L56)
- [packages/mcp-server/src/server-toolsets.ts:1-189](file://packages/mcp-server/src/server-toolsets.ts#L1-L189)
- [packages/mcp-server/src/tools/callback-tools.ts:1-800](file://packages/mcp-server/src/tools/callback-tools.ts#L1-L800)
- [packages/mcp-server/src/tools/callback-outbox.ts:1-206](file://packages/mcp-server/src/tools/callback-outbox.ts#L1-L206)
- [packages/mcp-server/src/tools/degradation.ts:1-123](file://packages/mcp-server/src/tools/degradation.ts#L1-L123)
- [packages/api/src/config/capabilities/mcp-config-adapters.ts:1-662](file://packages/api/src/config/capabilities/mcp-config-adapters.ts#L1-L662)
- [packages/api/src/routes/mcp-probe.ts:1-149](file://packages/api/src/routes/mcp-probe.ts#L1-L149)
- [cat-cafe-skills/refs/mcp-tool-description-standard.md:1-97](file://cat-cafe-skills/refs/mcp-tool-description-standard.md#L1-L97)
- [cat-cafe-skills/refs/mcp-callbacks.md:1-53](file://cat-cafe-skills/refs/mcp-callbacks.md#L1-L53)
- [docs/decisions/037-mcp-tool-cognitive-entry-points.md:1-58](file://docs/decisions/037-mcp-tool-cognitive-entry-points.md#L1-L58)
- [cat-cafe-skills/browser-automation/refs/playwright-mcp.md:1-41](file://cat-cafe-skills/browser-automation/refs/playwright-mcp.md#L1-L41)

**章节来源**
- [packages/mcp-server/src/index.ts:1-56](file://packages/mcp-server/src/index.ts#L1-L56)
- [packages/mcp-server/src/server-toolsets.ts:1-189](file://packages/mcp-server/src/server-toolsets.ts#L1-L189)
- [packages/mcp-server/src/tools/callback-tools.ts:1-800](file://packages/mcp-server/src/tools/callback-tools.ts#L1-L800)
- [packages/mcp-server/src/tools/callback-outbox.ts:1-206](file://packages/mcp-server/src/tools/callback-outbox.ts#L1-L206)
- [packages/mcp-server/src/tools/degradation.ts:1-123](file://packages/mcp-server/src/tools/degradation.ts#L1-L123)
- [packages/api/src/config/capabilities/mcp-config-adapters.ts:1-662](file://packages/api/src/config/capabilities/mcp-config-adapters.ts#L1-L662)
- [packages/api/src/routes/mcp-probe.ts:1-149](file://packages/api/src/routes/mcp-probe.ts#L1-L149)
- [cat-cafe-skills/refs/mcp-tool-description-standard.md:1-97](file://cat-cafe-skills/refs/mcp-tool-description-standard.md#L1-L97)
- [cat-cafe-skills/refs/mcp-callbacks.md:1-53](file://cat-cafe-skills/refs/mcp-callbacks.md#L1-L53)
- [docs/decisions/037-mcp-tool-cognitive-entry-points.md:1-58](file://docs/decisions/037-mcp-tool-cognitive-entry-points.md#L1-L58)
- [cat-cafe-skills/browser-automation/refs/playwright-mcp.md:1-41](file://cat-cafe-skills/browser-automation/refs/playwright-mcp.md#L1-L41)

## 性能考量
- 工具集注册采用按域划分与条件开放，减少不必要的工具暴露，降低客户端路由负担
- 回调持久化队列支持批量flush与最大尝试次数，平衡可靠性与资源占用
- 能力探测针对慢启动场景（npx/pnpm/dlx、Docker网关）延长超时时间，避免误判
- 降级策略仅对可降级的认证失败生效，避免对瞬时网络抖动进行降级

[本节为通用指导，无需特定文件引用]

## 故障排查指南
- 回调认证失败
  - 401过期/未知invocation：触发降级策略，若无降级路径则提示恢复认证
  - 400路由错误：解析CatRoutingError并生成人类可读前缀，提示替代方案
  - 缺少凭证：检查回调凭据或代理密钥注入
- 回调不可达
  - 启用回调队列并在不可retryable时持久化，等待后台flush重放
- 工具描述与路由
  - 按工具描述五要素完善description，确保“何时用/不适用/产物/GOTCHA”
  - 更新认知入口点，优先使用工具schema元数据与技能/SOP文档
- 配置问题
  - 使用API配置适配器读取/写入多客户端MCP配置，注意清理已弃用托管条目
  - 确保安全环境变量（API URL、只读模式、工作区隔离）正确注入

**章节来源**
- [packages/mcp-server/src/tools/callback-tools.ts:1-800](file://packages/mcp-server/src/tools/callback-tools.ts#L1-L800)
- [packages/mcp-server/src/tools/degradation.ts:1-123](file://packages/mcp-server/src/tools/degradation.ts#L1-L123)
- [packages/mcp-server/src/tools/callback-outbox.ts:1-206](file://packages/mcp-server/src/tools/callback-outbox.ts#L1-L206)
- [packages/api/src/config/capabilities/mcp-config-adapters.ts:1-662](file://packages/api/src/config/capabilities/mcp-config-adapters.ts#L1-L662)
- [cat-cafe-skills/refs/mcp-tool-description-standard.md:1-97](file://cat-cafe-skills/refs/mcp-tool-description-standard.md#L1-L97)
- [docs/decisions/037-mcp-tool-cognitive-entry-points.md:1-58](file://docs/decisions/037-mcp-tool-cognitive-entry-points.md#L1-L58)

## 结论
本文件系统梳理了Cat Cafe中的MCP工具集成方案，涵盖工具描述标准、认知入口点设计、工具注册与发现机制、服务器配置、工具调用协议与回调处理流程，并提供了开发、调试与性能监控的实用指南。通过严格的工具描述规范、声明式降级策略、多客户端配置适配与能力探测，项目实现了高可靠、可扩展且易于维护的MCP工具生态。

[本节为总结性内容，无需特定文件引用]

## 附录

### 工具描述模板与参数校验要点
- 描述五要素：做什么、何时用、不做什么、产物、GOTCHA
- inputSchema：优先枚举、字段描述带单位/格式、禁止额外字段、必填明确、约束描述
- 错误返回：字段错误、期望类型/范围、正确示例

**章节来源**
- [cat-cafe-skills/refs/mcp-tool-description-standard.md:1-97](file://cat-cafe-skills/refs/mcp-tool-description-standard.md#L1-L97)

### 回调HTTP API参考（摘要）
- 维护者参考路由：post-message、thread-context、thread-cats、list-threads、feat-index、pending-mentions、ack-mentions、task管理、PR跟踪、证据检索、权限请求/状态、rich block、游戏行动、workflow告示牌、投票等
- 凭证：回调凭据或代理密钥自动处理

**章节来源**
- [cat-cafe-skills/refs/mcp-callbacks.md:1-53](file://cat-cafe-skills/refs/mcp-callbacks.md#L1-L53)

### 自定义MCP工具开发指南
- 遵循工具描述标准，完善description与inputSchema
- 实现工具处理器，返回ToolResult（content/isError）
- 如涉及写操作，考虑回调认证与降级策略
- 通过API配置适配器与能力探测进行集成与验证

**章节来源**
- [packages/mcp-server/src/server-toolsets.ts:1-189](file://packages/mcp-server/src/server-toolsets.ts#L1-L189)
- [packages/mcp-server/src/tools/callback-tools.ts:1-800](file://packages/mcp-server/src/tools/callback-tools.ts#L1-L800)
- [packages/api/src/config/capabilities/mcp-config-adapters.ts:1-662](file://packages/api/src/config/capabilities/mcp-config-adapters.ts#L1-L662)
- [packages/api/src/routes/mcp-probe.ts:1-149](file://packages/api/src/routes/mcp-probe.ts#L1-L149)

### 调试技巧与性能监控
- 使用能力探测获取连接状态与工具清单
- 关注回调队列flush日志与最大尝试次数
- 通过降级标记DEGRADED识别降级路径
- 在慢启动场景适当延长探测超时

**章节来源**
- [packages/api/src/routes/mcp-probe.ts:1-149](file://packages/api/src/routes/mcp-probe.ts#L1-L149)
- [packages/mcp-server/src/tools/callback-outbox.ts:1-206](file://packages/mcp-server/src/tools/callback-outbox.ts#L1-L206)
- [packages/mcp-server/src/tools/degradation.ts:1-123](file://packages/mcp-server/src/tools/degradation.ts#L1-L123)

### 与技能框架的集成方式与工具链扩展机制
- 认知入口点优先级：工具schema元数据 > 相关技能/SOP文档 > 能力唤醒索引/L0快速索引 > 传统提示目录（仅在兼容场景）
- 工具链扩展：通过工具集注册新增域工具，遵循只读/代理密钥策略，确保安全边界

**章节来源**
- [docs/decisions/037-mcp-tool-cognitive-entry-points.md:1-58](file://docs/decisions/037-mcp-tool-cognitive-entry-points.md#L1-L58)
- [packages/mcp-server/src/server-toolsets.ts:1-189](file://packages/mcp-server/src/server-toolsets.ts#L1-L189)