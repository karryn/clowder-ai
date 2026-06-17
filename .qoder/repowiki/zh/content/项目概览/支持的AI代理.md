# 支持的AI代理

<cite>
**本文引用的文件**
- [README.md](file://README.md)
- [SETUP.md](file://SETUP.md)
- [AGENTS.md](file://AGENTS.md)
- [GEMINI.md](file://GEMINI.md)
- [packages/mcp-server/package.json](file://packages/mcp-server/package.json)
- [scripts/start-windows.ps1](file://scripts/start-windows.ps1)
- [scripts/windows-installer-ui.ps1](file://scripts/windows-installer-ui.ps1)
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
本文件面向Clowder AI平台支持的六类AI代理（Claude Code、Codex CLI、Antigravity CLI、Gemini CLI、Antigravity Desktop、opencode），系统性说明其特性、输出格式、MCP支持状态与当前状态，并提供适用场景、配置方法、最佳实践、代理选择指南、性能对比与故障排除建议。Clowder通过统一的消息层与MCP集成，使多模型代理协同工作，实现跨模型评审、共享记忆与团队协作。

## 项目结构
围绕“代理”主题的关键文件与位置如下：
- 平台总览与代理清单：README.md
- 代理配置与安装指引：SETUP.md
- 代理角色与安全规则（Codex、Gemini）：AGENTS.md、GEMINI.md
- MCP服务端能力与SDK依赖：packages/mcp-server/package.json
- 启动脚本中的MCP路径与环境变量注入：scripts/start-windows.ps1
- 桌面安装器中Redis配置与MCP相关流程：scripts/windows-installer-ui.ps1

```mermaid
graph TB
A["README.md<br/>平台总览与代理清单"] --> B["SETUP.md<br/>安装与配置指南"]
B --> C["AGENTS.md<br/>Codex角色与规则"]
B --> D["GEMINI.md<br/>Gemini角色与规则"]
B --> E["scripts/start-windows.ps1<br/>启动时MCP路径与环境注入"]
B --> F["packages/mcp-server/package.json<br/>MCP服务端SDK依赖"]
B --> G["scripts/windows-installer-ui.ps1<br/>桌面安装器中的Redis/MCP流程"]
```

图表来源
- [README.md](file://README.md)
- [SETUP.md](file://SETUP.md)
- [AGENTS.md](file://AGENTS.md)
- [GEMINI.md](file://GEMINI.md)
- [packages/mcp-server/package.json](file://packages/mcp-server/package.json)
- [scripts/start-windows.ps1](file://scripts/start-windows.ps1)
- [scripts/windows-installer-ui.ps1](file://scripts/windows-installer-ui.ps1)

章节来源
- [README.md](file://README.md)
- [SETUP.md](file://SETUP.md)

## 核心组件
- 平台层（Clowder）：负责身份管理、A2A路由、技能框架、共享记忆、MCP回调桥接与SOP守护。
- 代理层（各Agent CLI/Adapter）：通过统一消息层接入，按模型家族与适配器形态提供工具调用与文件操作能力。
- MCP服务端：提供标准化工具描述与回调桥接，支撑非Claude模型的工具共享。

章节来源
- [README.md](file://README.md)
- [packages/mcp-server/package.json](file://packages/mcp-server/package.json)

## 架构总览
下图展示Clowder平台如何在统一消息层之上对接不同代理与MCP服务端，形成跨模型协作：

```mermaid
graph TB
subgraph "平台层Clowder"
P1["消息层与路由"]
P2["共享记忆/Evidence Store"]
P3["MCP回调桥接"]
P4["SOP与治理"]
end
subgraph "代理层"
A1["Claude Code<br/>stream-json"]
A2["Codex CLI<br/>json"]
A3["Antigravity CLI<br/>plain text"]
A4["Gemini CLI<br/>stream-json/ACP"]
A5["Antigravity Desktop<br/>cdp-bridge"]
A6["opencode<br/>ndjson"]
end
subgraph "基础设施"
M["MCP服务端"]
R["Redis可选"]
end
A1 --> M
A2 --> M
A3 --> M
A4 --> M
A5 --> M
A6 --> M
M --> P1
P1 --> A1
P1 --> A2
P1 --> A3
P1 --> A4
P1 --> A5
P1 --> A6
P2 --- R
P3 --- M
```

图表来源
- [README.md](file://README.md)
- [packages/mcp-server/package.json](file://packages/mcp-server/package.json)

## 详细组件分析

### Claude Code（Claude）
- 特性
  - 面向架构设计与代码生成，适合高复杂度任务与跨模块协调。
  - 输出格式：stream-json，便于实时流式处理与增量渲染。
- MCP支持
  - 明确标注为“是”，表明具备MCP工具共享能力。
- 当前状态
  - “已发布（Shipped）”，稳定可用。
- 适用场景
  - 架构设计、模块拆分、跨语言/跨框架方案制定。
- 配置与最佳实践
  - 在“账户配置”中绑定Claude CLI或OAuth订阅；确保网络可达与速率限制合规。
  - 使用@opus等提及路由至该代理。
- 性能与输出
  - 流式输出利于前端即时反馈；注意控制上下文长度以降低延迟。
- 故障排除
  - 若无响应，检查账户配置、CLI版本与网络连通性；查看API日志定位认证错误。

章节来源
- [README.md](file://README.md)
- [SETUP.md](file://SETUP.md)

### Codex CLI（GPT/Codex）
- 牞性
  - 专注代码审查与安全分析，提供明确严重级别（P1/P2/P3）。
  - 输出格式：json，便于结构化解析与自动化处理。
- MCP支持
  - 明确标注为“是”，具备MCP工具共享能力。
- 当前状态
  - “已发布（Shipped）”，稳定可用。
- 适用场景
  - 安全漏洞检测、测试覆盖率验证、跨模型交叉评审。
- 配置与最佳实践
  - 若遇到沙箱限制导致无法访问文件/网络，需在用户级配置中调整沙箱策略（参考SETUP.md中的“Codex CLI — “Stuck in a Box” Fix”）。
  - 建议启用交叉评审：Claude写代码，Codex审代码。
- 性能与输出
  - JSON输出利于自动化处理；注意避免过长上下文引发成本上升。
- 故障排除
  - 沙箱模式问题：在用户级配置中设置允许危险操作与网络访问。
  - 认证失败：确认CLI订阅有效且网络可达。

章节来源
- [README.md](file://README.md)
- [SETUP.md](file://SETUP.md)
- [AGENTS.md](file://AGENTS.md)

### Antigravity CLI（Google Gemini）
- 特性
  - 由Google提供的CLI，面向多模型与账号选择。
  - 输出格式：plain text（agy --print），强调简洁明了的文本输出。
- MCP支持
  - 标注为“CLI管理”，默认用于非ACP Gemini路由。
- 当前状态
  - 默认用于非ACP Gemini路由；当Google消费级Gemini CLI停止支持后，默认回退到此代理。
- 适用场景
  - 快速命令执行、脚本辅助与轻量级交互。
- 配置与最佳实践
  - 通过Google账号登录并选择模型；在路由策略中按需指定。
  - 对于需要MCP能力的场景，优先考虑其他具备MCP支持的代理。
- 性能与输出
  - 文本输出简单直接，适合快速执行；不适合复杂结构化结果。
- 故障排除
  - 若出现“未找到工具”或权限不足，检查账号登录状态与模型选择。

章节来源
- [README.md](file://README.md)

### Gemini CLI（Google Gemini）
- 特性
  - 支持stream-json与ACPI（Agent Context Protocol）。
  - 可作为ACP默认代理（在配置中启用时），否则回退到Antigravity CLI。
- MCP支持
  - 明确标注为“是”，具备MCP工具共享能力。
- 当前状态
  - ACP默认代理（在配置中启用时）；非ACP路由回退到Antigravity CLI。
- 适用场景
  - 设计咨询、创意构思、视觉参考与跨模型协作。
- 配置与最佳实践
  - 在“账户配置”中添加Gemini账号；如需企业/API密钥路径，可在UI中配置。
  - 明确设置适配器类型（例如gemini-cli）以获得ACPI支持。
- 性能与输出
  - 流式JSON输出利于前端实时渲染；注意控制并发与上下文长度。
- 故障排除
  - 若无响应，检查账户配置与适配器类型；查看API日志定位认证错误。

章节来源
- [README.md](file://README.md)
- [SETUP.md](file://SETUP.md)
- [GEMINI.md](file://GEMINI.md)

### Antigravity Desktop（Google Antigravity）
- 特性
  - 多模型支持，通过CDP（Chrome DevTools Protocol）桥接进行浏览器/页面交互。
  - 适用于需要浏览器自动化与界面操作的任务。
- MCP支持
  - 标注为“回调桥接（Callback bridge）”，属于可选遗留集成。
- 当前状态
  - “可选（Opt-in legacy）”，不作为默认推荐。
- 适用场景
  - 浏览器自动化、网页截图、表单填写、UI一致性检查。
- 配置与最佳实践
  - 仅在需要浏览器自动化时启用；注意资源占用与稳定性。
  - 与MCP工具配合使用，避免重复造轮子。
- 性能与输出
  - CDP桥接可能带来额外开销；建议按需启用。
- 故障排除
  - 若无响应或崩溃，检查浏览器版本兼容性与CDP连接状态。

章节来源
- [README.md](file://README.md)

### opencode（多模型）
- 特性
  - 支持多模型，输出格式：ndjson，适合批量数据处理与流式分析。
- MCP支持
  - 明确标注为“是”，具备MCP工具共享能力。
- 当前状态
  - “已发布（Shipped）”，稳定可用。
- 适用场景
  - 数据抽取、批量任务、跨模型对比与自动化流水线。
- 配置与最佳实践
  - 在“账户配置”中添加对应提供商账号；根据提供商协议选择合适模式。
  - 利用ndjson输出进行后续处理与可视化。
- 性能与输出
  - ndjson适合批处理与流式分析；注意内存与I/O瓶颈。
- 故障排除
  - 若无响应，检查账户配置与提供商协议；查看API日志定位错误。

章节来源
- [README.md](file://README.md)
- [SETUP.md](file://SETUP.md)

## 依赖关系分析
- MCP服务端依赖
  - MCP SDK：用于定义工具、参数与回调桥接。
  - 共享与金融模块：为平台功能提供通用能力。
- 启动流程中的MCP路径
  - 启动脚本会构建并注入MCP服务端路径，供API生命周期管理。
- Redis与MCP的关系
  - Redis用于持久化会话与消息；MCP工具调用结果可落库或缓存以提升性能。

```mermaid
graph TB
S["scripts/start-windows.ps1<br/>构建与注入MCP路径"] --> MS["packages/mcp-server/package.json<br/>MCP SDK依赖"]
MS --> API["API服务由启动脚本管理"]
API --> MCP["MCP服务端"]
MCP --> AG["各代理Claude/Codex/Gemini/Antigravity/opencode"]
MEM["Redis可选"] --- API
```

图表来源
- [packages/mcp-server/package.json](file://packages/mcp-server/package.json)
- [scripts/start-windows.ps1](file://scripts/start-windows.ps1)

章节来源
- [packages/mcp-server/package.json](file://packages/mcp-server/package.json)
- [scripts/start-windows.ps1](file://scripts/start-windows.ps1)

## 性能考量
- 输出格式对性能的影响
  - stream-json（Claude Code、Gemini CLI）：前端可即时渲染，但需注意上下文长度与并发。
  - json（Codex CLI）：便于结构化解析，适合自动化处理。
  - plain text（Antigravity CLI）：传输开销低，适合快速执行。
  - ndjson（opencode）：适合批处理与流式分析，注意I/O与内存压力。
- MCP工具调用
  - 工具调用链路越短、参数越少，延迟越低；合理拆分工具与复用结果。
- 存储与缓存
  - Redis用于会话与证据存储；合理设置TTL与清理策略，避免膨胀。
- 资源占用
  - Antigravity Desktop涉及浏览器自动化，需关注CPU与内存占用。

## 故障排除指南
- 启动与端口
  - 端口冲突：检查本地端口占用情况（前端3003、API 3004、Redis 6399）。
  - 后台运行：使用守护进程模式并在必要时查看日志。
- Redis问题
  - Redis未启动：确认安装与端口；桌面安装器可自动处理本地Redis。
  - 数据丢失：生产环境建议使用持久化Redis，避免内存模式。
- 代理无响应
  - 账户配置缺失：在“账户配置”中添加至少一个提供商账号。
  - CLI认证：验证CLI版本与登录状态。
  - MCP工具不可用：检查MCP服务端是否就绪与工具描述是否正确。
- Codex沙箱限制
  - 用户级配置中调整沙箱策略，允许危险操作与网络访问。
- Gemini适配器
  - 明确设置适配器类型（gemini-cli）以启用ACPI；非ACP路由回退到Antigravity CLI。

章节来源
- [SETUP.md](file://SETUP.md)
- [scripts/start-windows.ps1](file://scripts/start-windows.ps1)
- [scripts/windows-installer-ui.ps1](file://scripts/windows-installer-ui.ps1)

## 结论
Clowder AI通过统一消息层与MCP集成，实现了多模型代理的无缝协作。不同代理在输出格式、MCP支持与适用场景上各有侧重：Claude Code与Gemini CLI适合流式交互与设计协作；Codex CLI专注于代码审查与安全分析；Antigravity CLI与Desktop满足命令执行与浏览器自动化需求；opencode适合批处理与跨模型对比。结合合理的配置与最佳实践，可显著提升团队协作效率与交付质量。

## 附录

### 代理选择指南
- 架构与设计：优先选择Claude Code或Gemini CLI。
- 代码审查与安全：优先选择Codex CLI。
- 快速命令与脚本：Antigravity CLI。
- 浏览器自动化：Antigravity Desktop。
- 批处理与数据抽取：opencode。

### 配置示例与使用技巧
- 账户配置
  - 在“Hub → 系统设置 → 账户配置”中添加提供商账号；支持OAuth/CLI订阅与API Key两种模式。
- MCP工具
  - 确保MCP服务端已构建并注入路径；在代理侧正确声明工具描述。
- Redis
  - 开发环境可使用桌面安装器自动配置本地Redis；生产环境建议外置Redis并开启持久化。
- 语音功能
  - 如需ASR/TTS，按SETUP.md启用相应服务并配置URL；注意ffmpeg依赖。
- 代理适配器
  - Gemini CLI在启用ACPI时默认使用；非ACP路由回退到Antigravity CLI。

章节来源
- [SETUP.md](file://SETUP.md)
- [README.md](file://README.md)
- [scripts/start-windows.ps1](file://scripts/start-windows.ps1)
- [scripts/windows-installer-ui.ps1](file://scripts/windows-installer-ui.ps1)