# A2A通信协议

<cite>
**本文档引用的文件**
- [F002-agent-to-agent.md](file://docs/features/F002-agent-to-agent.md)
- [F055-a2a-mcp-structured-routing.md](file://docs/features/F055-a2a-mcp-structured-routing.md)
- [mcp-callbacks.md](file://cat-cafe-skills/refs/mcp-callbacks.md)
- [AgentRouter.ts](file://packages/api/src/domains/cats/services/agents/routing/AgentRouter.ts)
- [a2a-mentions.ts](file://packages/api/src/domains/cats/services/agents/routing/a2a-mentions.ts)
- [a2a-handoff-label.ts](file://packages/api/src/domains/cats/services/agents/routing/a2a-handoff-label.ts)
- [cat-target-resolver.ts](file://packages/api/src/domains/cats/services/agents/routing/cat-target-resolver.ts)
- [start-windows.ps1](file://scripts/start-windows.ps1)
- [development.yaml](file://sop-definitions/development.yaml)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概览](#架构概览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言
本文件系统化阐述A2A（Agent-to-Agent）通信协议的技术实现，基于MCP协议规范，围绕代理间消息传递机制、结构化路由系统、回调认证生命周期展开。内容涵盖HTTP回调机制、消息格式规范、协议握手过程、统一调度抽象、消息队列传递、异步通信模式，并提供协议实现指南、错误处理策略、性能优化建议、版本兼容性与安全认证机制，以及调试工具使用方法。

## 项目结构
该仓库采用多包（monorepo）组织方式，A2A相关能力主要分布在以下模块：
- 文档与决策：位于docs/features与sop-definitions，定义A2A功能目标、路由策略与验收标准
- API服务：packages/api中的AgentRouter与路由解析器，负责消息解析、意图识别与目标路由
- MCP回调：cat-cafe-skills/refs下的MCP回调HTTP API参考，定义回调端点与认证要求
- 启动与配置：scripts/start-windows.ps1等脚本，用于服务启动与环境变量配置

```mermaid
graph TB
subgraph "文档与规范"
Docs["特性文档<br/>F002/F055"]
SOP["SOP定义<br/>development.yaml"]
end
subgraph "API服务"
Router["AgentRouter<br/>消息路由与调度"]
Mentions["A2A提及解析<br/>parseA2AMentions"]
Resolver["目标解析器<br/>resolveCatTarget"]
Label["转交标签格式化<br/>a2a-handoff-label"]
end
subgraph "MCP回调"
Callbacks["MCP回调HTTP API<br/>mcp-callbacks.md"]
end
subgraph "运行时"
Scripts["启动脚本<br/>start-windows.ps1"]
end
Docs --> Router
SOP --> Router
Router --> Mentions
Router --> Resolver
Router --> Label
Router --> Callbacks
Scripts --> Router
Scripts --> Callbacks
```

**图表来源**
- [AgentRouter.ts:1-1601](file://packages/api/src/domains/cats/services/agents/routing/AgentRouter.ts#L1-1601)
- [a2a-mentions.ts:1-283](file://packages/api/src/domains/cats/services/agents/routing/a2a-mentions.ts#L1-283)
- [mcp-callbacks.md:1-53](file://cat-cafe-skills/refs/mcp-callbacks.md#L1-53)
- [start-windows.ps1:429-625](file://scripts/start-windows.ps1#L429-625)

**章节来源**
- [F002-agent-to-agent.md:1-34](file://docs/features/F002-agent-to-agent.md#L1-L34)
- [F055-a2a-mcp-structured-routing.md:1-135](file://docs/features/F055-a2a-mcp-structured-routing.md#L1-L135)
- [development.yaml:1-171](file://sop-definitions/development.yaml#L1-L171)

## 核心组件
- AgentRouter：统一的消息路由与调度器，负责解析@提及、推断意图、应用线程路由策略，并协调并行/串行执行
- A2A提及解析器：从猫回复文本中提取行首@提及，构建A2A转交链路
- 目标解析器：将提及或ID解析为可用的猫目标，提供替代建议与错误信息
- MCP回调HTTP API：定义回调端点映射、认证机制与常见失败场景处理
- 启动脚本：管理服务启动、环境变量与嵌入式侧车生命周期

**章节来源**
- [AgentRouter.ts:506-1585](file://packages/api/src/domains/cats/services/agents/routing/AgentRouter.ts#L506-L1585)
- [a2a-mentions.ts:98-181](file://packages/api/src/domains/cats/services/agents/routing/a2a-mentions.ts#L98-L181)
- [cat-target-resolver.ts:24-53](file://packages/api/src/domains/cats/services/agents/routing/cat-target-resolver.ts#L24-L53)
- [mcp-callbacks.md:1-53](file://cat-cafe-skills/refs/mcp-callbacks.md#L1-L53)
- [start-windows.ps1:57-291](file://scripts/start-windows.ps1#L57-L291)

## 架构概览
A2A通信协议以MCP回调为核心，结合结构化路由字段与文本解析双通道，确保路由的可靠性与平滑演进。整体流程包括：消息输入→意图与@提及解析→目标路由→并行/串行执行→回调响应→转交标签展示。

```mermaid
sequenceDiagram
participant User as "用户"
participant Router as "AgentRouter"
participant Parser as "A2A提及解析器"
participant Exec as "执行策略"
participant MCP as "MCP回调HTTP API"
User->>Router : "输入消息"
Router->>Router : "解析意图与@提及"
Router->>Parser : "提取行首@提及"
Parser-->>Router : "返回目标猫列表"
Router->>Exec : "选择并行/串行策略"
Exec->>MCP : "发起回调请求"
MCP-->>Exec : "回调响应含targetCats"
Exec-->>Router : "生成流式响应"
Router-->>User : "展示转交标签与结果"
```

**图表来源**
- [AgentRouter.ts:1279-1585](file://packages/api/src/domains/cats/services/agents/routing/AgentRouter.ts#L1279-L1585)
- [a2a-mentions.ts:98-181](file://packages/api/src/domains/cats/services/agents/routing/a2a-mentions.ts#L98-L181)
- [mcp-callbacks.md:13-35](file://cat-cafe-skills/refs/mcp-callbacks.md#L13-L35)

## 详细组件分析

### AgentRouter：统一调度与路由
AgentRouter承担A2A消息的统一调度职责，具备以下关键能力：
- 提及解析：支持行首@、群组@、语音别名等，长匹配优先与token边界校验
- 路由策略：基于线程路由策略与意图（ideate/execute）选择并行或串行
- 回退机制：无@时回退至最近用户提及、最后回复者或首选参与者
- 执行解耦：routeExecution将消息写入与执行分离，便于队列与异步模式
- 路由追踪：记录trace上下文，支持冷启动恢复与可观测性

```mermaid
classDiagram
class AgentRouter {
+resolveTargetsAndIntent(message, threadId, options)
+route(userId, message, threadId, contentBlocks, uploadDir, signal)
+routeExecution(userId, message, threadId, userMessageId, targetCats, intent, options)
+ackCollectedCursors(userId, threadId, boundaries)
-parseAllMentions(message, threadId)
-resolveTargets(message, threadId)
-peekTargets(message, threadId)
-applyThreadRoutingPolicy(thread, message, candidates)
}
```

**图表来源**
- [AgentRouter.ts:506-1585](file://packages/api/src/domains/cats/services/agents/routing/AgentRouter.ts#L506-L1585)

**章节来源**
- [AgentRouter.ts:1-1601](file://packages/api/src/domains/cats/services/agents/routing/AgentRouter.ts#L1-L1601)

### A2A提及解析器：行首@路由
A2A提及解析器专注于从猫回复中提取行首@提及，确保转交动作的确定性与一致性：
- 代码块剥离：避免围栏代码块干扰
- 行首匹配：严格行首@，无需动作词
- 长匹配优先：避免前缀冲突
- 安全限制：最大目标数量限制与自调用过滤
- 错误反馈：对不可用猫提供路由警告

```mermaid
flowchart TD
Start(["开始解析"]) --> Strip["剥离围栏代码块"]
Strip --> BuildPatterns["构建提及模式最长优先"]
BuildPatterns --> RepairWS["修复行首提及空白"]
RepairWS --> IterateLines["逐行扫描"]
IterateLines --> CheckLine{"是否行首@?"}
CheckLine --> |否| NextLine["下一行"]
CheckLine --> |是| Match["最长匹配+token边界"]
Match --> Resolve["解析目标可用性检查"]
Resolve --> Limit{"达到上限?"}
Limit --> |否| ContinueScan["继续扫描"]
Limit --> |是| Done(["结束"])
ContinueScan --> IterateLines
NextLine --> IterateLines
Done --> End(["返回目标列表"])
```

**图表来源**
- [a2a-mentions.ts:102-181](file://packages/api/src/domains/cats/services/agents/routing/a2a-mentions.ts#L102-L181)

**章节来源**
- [a2a-mentions.ts:1-283](file://packages/api/src/domains/cats/services/agents/routing/a2a-mentions.ts#L1-L283)

### 目标解析器：路由信号与替代建议
目标解析器将提及或ID解析为可用猫目标，提供替代建议与错误信息：
- 输入标准化：去除@与大小写归一化
- 双阶段匹配：先按ID匹配，再遍历mentionPatterns
- 可用性检查：基于猫名单判断可用性，提供同族/领头排序的替代列表
- 错误类型：未找到猫与猫被禁用两类错误，附带替代建议

```mermaid
flowchart TD
Input["输入提及或ID"] --> Normalize["标准化处理"]
Normalize --> LookupID{"按ID存在?"}
LookupID --> |是| CheckAvail["检查可用性"]
LookupID --> |否| ScanPatterns["遍历mentionPatterns"]
ScanPatterns --> Found{"匹配成功?"}
Found --> |是| CheckAvail
Found --> |否| NoMatch["返回未找到错误"]
CheckAvail --> Avail{"可用?"}
Avail --> |是| Success["返回目标ID"]
Avail --> |否| Disabled["返回禁用错误+替代建议"]
```

**图表来源**
- [cat-target-resolver.ts:24-53](file://packages/api/src/domains/cats/services/agents/routing/cat-target-resolver.ts#L24-L53)

**章节来源**
- [cat-target-resolver.ts:1-54](file://packages/api/src/domains/cats/services/agents/routing/cat-target-resolver.ts#L1-L54)

### MCP回调机制与认证
MCP回调提供HTTP端点用于跨线程通知、任务状态更新、权限请求等场景：
- 端点映射：每个MCP工具对应特定HTTP路由
- 认证机制：通过调用凭证或agent-key侧车自动处理认证
- 常见失败：回调401（令牌过期）、共享MCP缺凭证、工具目录缺失
- 维护指引：回调服务维护应参考工具定义与回调路由实现

```mermaid
sequenceDiagram
participant Cat as "猫代理"
participant API as "API服务"
participant MCP as "MCP回调HTTP API"
participant Store as "存储/任务状态"
Cat->>API : "触发回调请求"
API->>MCP : "转发MCP回调"
MCP->>Store : "更新状态/写入消息"
Store-->>MCP : "持久化结果"
MCP-->>API : "返回回调响应"
API-->>Cat : "携带targetCats的响应"
```

**图表来源**
- [mcp-callbacks.md:13-35](file://cat-cafe-skills/refs/mcp-callbacks.md#L13-L35)

**章节来源**
- [mcp-callbacks.md:1-53](file://cat-cafe-skills/refs/mcp-callbacks.md#L1-L53)

### 结构化路由系统与转交标签
- 结构化字段：post-message回调新增targetCats字段，作为路由信号
- 路由优先级：第一层为targetCats（MCP声明，最可靠），第二层为行首@文本解析（过渡期fallback）
- 可见性规则：targetCats仅路由信号，不改变消息可见性
- 转交标签：格式化展示“从猫→到猫”，支持显示名称与变体标签

```mermaid
graph LR
A["回调响应"] --> B["targetCats字段"]
B --> C["结构化路由"]
A --> D["行首@提及解析"]
C --> E["并行/串行执行"]
D --> E
E --> F["转交标签格式化"]
```

**图表来源**
- [F055-a2a-mcp-structured-routing.md:32-56](file://docs/features/F055-a2a-mcp-structured-routing.md#L32-L56)
- [a2a-handoff-label.ts:5-18](file://packages/api/src/domains/cats/services/agents/routing/a2a-handoff-label.ts#L5-L18)

**章节来源**
- [F055-a2a-mcp-structured-routing.md:1-135](file://docs/features/F055-a2a-mcp-structured-routing.md#L1-L135)
- [a2a-handoff-label.ts:1-19](file://packages/api/src/domains/cats/services/agents/routing/a2a-handoff-label.ts#L1-L19)

## 依赖关系分析
- AgentRouter依赖A2A提及解析器进行行首@路由，依赖目标解析器进行可用性校验
- 路由策略受线程路由策略与意图共同影响，执行阶段通过MCP回调与存储交互
- 启动脚本负责设置环境变量与服务端口，间接影响回调URL与嵌入式侧车定位

```mermaid
graph TB
Router["AgentRouter"] --> Mentions["A2A提及解析器"]
Router --> Resolver["目标解析器"]
Router --> Callbacks["MCP回调HTTP API"]
Scripts["启动脚本"] --> Router
Scripts --> Callbacks
```

**图表来源**
- [AgentRouter.ts:506-1585](file://packages/api/src/domains/cats/services/agents/routing/AgentRouter.ts#L506-L1585)
- [a2a-mentions.ts:1-283](file://packages/api/src/domains/cats/services/agents/routing/a2a-mentions.ts#L1-L283)
- [cat-target-resolver.ts:1-54](file://packages/api/src/domains/cats/services/agents/routing/cat-target-resolver.ts#L1-L54)
- [mcp-callbacks.md:1-53](file://cat-cafe-skills/refs/mcp-callbacks.md#L1-L53)
- [start-windows.ps1:467-495](file://scripts/start-windows.ps1#L467-L495)

**章节来源**
- [AgentRouter.ts:1209-1248](file://packages/api/src/domains/cats/services/agents/routing/AgentRouter.ts#L1209-L1248)
- [start-windows.ps1:251-625](file://scripts/start-windows.ps1#L251-625)

## 性能考虑
- 分页扫描与时间窗口：无@回退采用分页扫描与1小时时间窗口，避免全量历史扫描
- 长匹配优先：提及解析按长度降序匹配，减少误匹配与回溯
- 并行执行：多猫场景采用并行策略，提升吞吐；串行策略保证顺序一致性
- 路由缓存：运行时重建服务缓存，降低查找开销
- 可观测性：路由span记录trace上下文，便于性能分析与冷启动恢复

**章节来源**
- [AgentRouter.ts:698-777](file://packages/api/src/domains/cats/services/agents/routing/AgentRouter.ts#L698-L777)
- [AgentRouter.ts:1386-1390](file://packages/api/src/domains/cats/services/agents/routing/AgentRouter.ts#L1386-L1390)

## 故障排查指南
- 回调401：当前回调令牌过期，使用本轮可用MCP工具重试，或在最终回复中使用行首@路由
- 共享MCP缺凭证：传入agentKeyCatId，让工具选择对应猫的侧车密钥
- 工具目录缺失：按能力表面追踪缺口，不将HTTP路由作为主路径
- 猫被禁用：目标解析器返回禁用错误与替代建议，优先选择同族或领头猫
- 文本解析漂移：结构化字段优先，过渡期保留文本@解析作为fallback

**章节来源**
- [mcp-callbacks.md:40-47](file://cat-cafe-skills/refs/mcp-callbacks.md#L40-L47)
- [cat-target-resolver.ts:42-51](file://packages/api/src/domains/cats/services/agents/routing/cat-target-resolver.ts#L42-L51)

## 结论
A2A通信协议通过结构化路由字段与文本解析双通道，实现了从猫到猫的可靠转交；结合MCP回调与统一调度抽象，支持并行/串行执行与异步通信模式。目标解析器与路由策略确保在复杂场景下的稳定性与可维护性；启动脚本与回调HTTP API为部署与运维提供了清晰的边界与可观测性支撑。

## 附录

### 协议实现指南
- 使用AgentRouter的resolveTargetsAndIntent获取目标猫与意图
- 在回调响应中提供targetCats字段，作为首要路由信号
- 对多猫场景采用并行策略，注意每猫独立的取消信号
- 通过routeExecution解耦消息写入与执行，便于队列与异步模式

**章节来源**
- [AgentRouter.ts:1255-1272](file://packages/api/src/domains/cats/services/agents/routing/AgentRouter.ts#L1255-L1272)
- [AgentRouter.ts:1408-1443](file://packages/api/src/domains/cats/services/agents/routing/AgentRouter.ts#L1408-L1443)

### 版本兼容性与安全认证
- 版本兼容：targetCats字段为可选，向后兼容旧版runtime
- 安全认证：MCP工具通过调用凭证或agent-key侧车自动处理认证
- 环境配置：启动脚本设置嵌入式侧车与服务端口，确保回调URL可达

**章节来源**
- [F055-a2a-mcp-structured-routing.md:123-125](file://docs/features/F055-a2a-mcp-structured-routing.md#L123-L125)
- [mcp-callbacks.md:36-39](file://cat-cafe-skills/refs/mcp-callbacks.md#L36-L39)
- [start-windows.ps1:288-291](file://scripts/start-windows.ps1#L288-L291)

### 调试工具使用方法
- 启动日志：关注API与Web服务启动状态、存储模式与嵌入式侧车状态
- 回调调试：核对回调端点映射与认证状态，检查常见失败现象与处理建议
- 路由追踪：利用trace上下文与路由span进行性能分析与问题定位

**章节来源**
- [start-windows.ps1:605-625](file://scripts/start-windows.ps1#L605-L625)
- [mcp-callbacks.md:48-53](file://cat-cafe-skills/refs/mcp-callbacks.md#L48-L53)
- [AgentRouter.ts:1458-1469](file://packages/api/src/domains/cats/services/agents/routing/AgentRouter.ts#L1458-L1469)