# GitHub集成

<cite>
**本文档引用的文件**
- [plugin.yaml](file://plugins/github/plugin.yaml)
- [github-schedule-factories.ts](file://packages/api/src/domains/plugin/github-schedule-factories.ts)
- [gh-cli-env.ts](file://packages/api/src/infrastructure/github/gh-cli-env.ts)
- [self-login-resolver.ts](file://packages/api/src/infrastructure/github/self-login-resolver.ts)
- [RepoScanTaskSpec.ts](file://packages/api/src/infrastructure/connectors/github-repo-event/RepoScanTaskSpec.ts)
- [repo-inbox.md](file://cat-cafe-skills/refs/repo-inbox.md)
- [cicd-tracking.md](file://cat-cafe-skills/refs/cicd-tracking.md)
- [F140-github-pr-automation.md](file://docs/features/F140-github-pr-automation.md)
- [F141-github-repo-inbox.md](file://docs/features/F141-github-repo-inbox.md)
- [SETUP.md](file://SETUP.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概览](#架构概览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考量](#性能考量)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件系统性阐述 Clowder AI 项目中的 GitHub 集成体系，涵盖插件配置、个人访问令牌设置、CI/CD 监控、冲突检测、代码审查反馈、仓库扫描、PR 自动化流程、仓库收件箱功能以及定时任务调度机制。文档还解释了插件配置参数（GITHUB_TOKEN、GITHUB_SETUP_NOISE_BOT_LOGINS、GITHUB_MCP_PAT）的作用与安全考虑，并提供完整的安装配置步骤、环境变量设置、故障排除指南，以及与 Cat Cafe 技能系统的集成方式与最佳实践。

## 项目结构
GitHub 集成由三层能力构成：
- 发现层（F141 仓库收件箱）：通过 GitHub Webhook 自动发现新 PR/Issue，并投递至维护者收件箱线程。
- 认领层（PR 注册）：维护者在收件箱中进行首反与路由，随后注册 PR 追踪。
- 追踪层（F140 PR 信号）：基于统一调度框架（F139 TaskSpec_P1）持续轮询 CI/CD、冲突与 Review 反馈，按意图（intent）决定是否唤醒。

```mermaid
graph TB
subgraph "发现层F141"
WH["GitHub Webhook<br/>github-repo-event"]
RS["Reconciliation 补偿扫描<br/>RepoScanTaskSpec"]
end
subgraph "认领层PR 注册"
TRIAGE["首反与路由<br/>opensource-ops SOP"]
REG["register_pr_tracking<br/>意图(intent)注册"]
end
subgraph "追踪层F140"
CICD["CI/CD 轮询<br/>CiCdCheckTaskSpec"]
CONFLICT["冲突检测轮询<br/>ConflictCheckTaskSpec"]
FEEDBACK["Review 反馈轮询<br/>ReviewFeedbackTaskSpec"]
end
WH --> TRIAGE
RS --> TRIAGE
TRIAGE --> REG
REG --> CICD
REG --> CONFLICT
REG --> FEEDBACK
```

图表来源
- [F141-github-repo-inbox.md:13-19](file://docs/features/F141-github-repo-inbox.md#L13-L19)
- [F140-github-pr-automation.md:15-23](file://docs/features/F140-github-pr-automation.md#L15-L23)

章节来源
- [F141-github-repo-inbox.md:13-19](file://docs/features/F141-github-repo-inbox.md#L13-L19)
- [F140-github-pr-automation.md:15-23](file://docs/features/F140-github-pr-automation.md#L15-L23)

## 核心组件
- 插件清单与调度工厂
  - 插件清单定义了 GitHub 插件的资源与调度任务（CI/CD 检查、冲突检查、Review 反馈、仓库扫描、Issue 跟踪）。
  - 调度工厂将各轮询任务封装为统一的 TaskSpec，注入依赖并注册到调度框架。
- GitHub CLI 环境与令牌解析
  - 提供令牌解析与 gh CLI 环境构建，确保子进程仅在显式解析到令牌时注入，避免污染系统凭据。
- 自我登录解析器
  - 缓存并按令牌指纹刷新当前 GitHub 登录身份，避免频繁调用外部工具。
- 仓库扫描与收件箱
  - 通过 gh API 查询开放 PR/Issue 并与业务去重表结合，补偿 Webhook 漏网事件，投递到 per-repo 收件箱线程。

章节来源
- [plugin.yaml:1-43](file://plugins/github/plugin.yaml#L1-L43)
- [github-schedule-factories.ts:207-213](file://packages/api/src/domains/plugin/github-schedule-factories.ts#L207-L213)
- [gh-cli-env.ts:17-45](file://packages/api/src/infrastructure/github/gh-cli-env.ts#L17-L45)
- [self-login-resolver.ts:23-95](file://packages/api/src/infrastructure/github/self-login-resolver.ts#L23-L95)
- [RepoScanTaskSpec.ts:83-200](file://packages/api/src/infrastructure/connectors/github-repo-event/RepoScanTaskSpec.ts#L83-L200)

## 架构概览
GitHub 集成采用“发现-认领-追踪”的分层架构，配合统一调度框架与消息投递管线，实现对 PR 生命周期的全链路可观测与自动化。

```mermaid
graph TB
subgraph "插件层"
PL["GitHub 插件清单<br/>plugin.yaml"]
SF["调度工厂<br/>github-schedule-factories.ts"]
end
subgraph "基础设施"
GHENV["gh CLI 环境构建<br/>gh-cli-env.ts"]
SELFLOGIN["自我登录解析<br/>self-login-resolver.ts"]
end
subgraph "消息与线程"
DELIVER["消息投递<br/>deliverConnectorMessage()"]
BIND["线程绑定<br/>ConnectorThreadBindingStore"]
end
subgraph "轮询与去重"
SCAN["仓库扫描<br/>RepoScanTaskSpec"]
DEDUP["业务去重<br/>ReconciliationDedup"]
end
PL --> SF
SF --> GHENV
SF --> SELFLOGIN
SF --> DELIVER
SF --> BIND
SCAN --> DEDUP
SCAN --> DELIVER
```

图表来源
- [plugin.yaml:26-43](file://plugins/github/plugin.yaml#L26-L43)
- [github-schedule-factories.ts:49-82](file://packages/api/src/domains/plugin/github-schedule-factories.ts#L49-L82)
- [gh-cli-env.ts:33-45](file://packages/api/src/infrastructure/github/gh-cli-env.ts#L33-L45)
- [RepoScanTaskSpec.ts:43-71](file://packages/api/src/infrastructure/connectors/github-repo-event/RepoScanTaskSpec.ts#L43-L71)

## 详细组件分析

### 插件配置与调度工厂
- 插件清单（plugin.yaml）
  - 定义插件 ID、名称、版本、描述与文档链接。
  - 声明三个敏感配置项：GITHUB_TOKEN、GITHUB_SETUP_NOISE_BOT_LOGINS、GITHUB_MCP_PAT。
  - 定义五类调度资源：cicd-check、conflict-check、review-feedback、repo-scan（可选）、issue-tracking。
- 调度工厂（github-schedule-factories.ts）
  - 将各轮询任务包装为 ScheduleFactory，注入 TaskStore、路由器、触发器、自动执行器等依赖。
  - 对 repo-scan 进行运行时依赖校验（Redis、allowlist、收件猫 ID 等），确保在环境完备时启用。
  - 提供一次性迁移逻辑，将旧版调度条目转换为新版规范。

```mermaid
classDiagram
class GitHubScheduleDeps {
+taskStore
+cicdRouter
+conflictRouter
+reviewFeedbackRouter
+invokeTrigger
+autoExecutor
+repoAllowlist
+inboxCatId
+defaultUserId
+reconciliationDedup
+bindingStore
+deliverFn
+deliveryDeps
+issueCommentRouter
}
class ScheduleFactory {
+pluginId
+factoryId
+createTaskSpec(instanceId, deps)
}
class CiCdCheckFactory {
+createTaskSpec()
}
class ConflictCheckFactory {
+createTaskSpec()
}
class ReviewFeedbackFactory {
+createTaskSpec()
}
class RepoScanFactory {
+createTaskSpec()
}
class IssueTrackingFactory {
+createTaskSpec()
}
ScheduleFactory <|.. CiCdCheckFactory
ScheduleFactory <|.. ConflictCheckFactory
ScheduleFactory <|.. ReviewFeedbackFactory
ScheduleFactory <|.. RepoScanFactory
ScheduleFactory <|.. IssueTrackingFactory
GitHubScheduleDeps --> CiCdCheckFactory : "注入依赖"
GitHubScheduleDeps --> ConflictCheckFactory : "注入依赖"
GitHubScheduleDeps --> ReviewFeedbackFactory : "注入依赖"
GitHubScheduleDeps --> RepoScanFactory : "注入依赖"
GitHubScheduleDeps --> IssueTrackingFactory : "注入依赖"
```

图表来源
- [github-schedule-factories.ts:49-82](file://packages/api/src/domains/plugin/github-schedule-factories.ts#L49-L82)
- [github-schedule-factories.ts:91-204](file://packages/api/src/domains/plugin/github-schedule-factories.ts#L91-L204)

章节来源
- [plugin.yaml:12-43](file://plugins/github/plugin.yaml#L12-L43)
- [github-schedule-factories.ts:207-213](file://packages/api/src/domains/plugin/github-schedule-factories.ts#L207-L213)
- [github-schedule-factories.ts:145-180](file://packages/api/src/domains/plugin/github-schedule-factories.ts#L145-L180)

### GitHub CLI 环境与令牌解析
- 令牌解析
  - 优先使用插件环境中的 GITHUB_TOKEN；否则回退到进程环境中的 GH_TOKEN 或 GITHUB_TOKEN。
  - 清理空白字符，确保令牌有效性。
- 环境构建
  - 仅在显式解析到令牌时注入 GITHUB_TOKEN，避免污染系统 gh 凭据。
  - 删除 GH_TOKEN，确保子进程使用显式令牌。

```mermaid
flowchart TD
Start(["解析令牌"]) --> CheckPlugin["检查插件环境 GITHUB_TOKEN"]
CheckPlugin --> |存在| UsePlugin["使用插件令牌"]
CheckPlugin --> |不存在| CheckEnv["检查进程环境 GH_TOKEN/GITHUB_TOKEN"]
CheckEnv --> Clean["清理空白字符"]
Clean --> BuildEnv["构建 gh CLI 环境<br/>仅注入 GITHUB_TOKEN"]
UsePlugin --> BuildEnv
BuildEnv --> End(["返回环境"])
```

图表来源
- [gh-cli-env.ts:17-25](file://packages/api/src/infrastructure/github/gh-cli-env.ts#L17-L25)
- [gh-cli-env.ts:33-45](file://packages/api/src/infrastructure/github/gh-cli-env.ts#L33-L45)

章节来源
- [gh-cli-env.ts:17-25](file://packages/api/src/infrastructure/github/gh-cli-env.ts#L17-L25)
- [gh-cli-env.ts:33-45](file://packages/api/src/infrastructure/github/gh-cli-env.ts#L33-L45)

### 自我登录解析器
- 功能概述
  - 缓存当前 GitHub 登录身份，按令牌指纹判断是否需要刷新。
  - 避免重复调用外部工具，提升性能与稳定性。
- 关键点
  - 配置登录优先于缓存登录，确保管理员强制覆盖。
  - 并发请求共享 in-flight 状态，避免重复刷新。

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Resolver as "GitHubSelfLoginResolver"
participant Token as "令牌指纹"
participant External as "外部登录解析"
Caller->>Resolver : refreshIfNeeded()
Resolver->>Resolver : 检查配置登录
alt 配置登录存在
Resolver-->>Caller : 返回配置登录
else 无配置登录
Resolver->>Resolver : 比较令牌指纹
alt 缓存有效
Resolver-->>Caller : 返回缓存登录
else 需要刷新
Resolver->>External : 解析当前登录
External-->>Resolver : 返回登录
Resolver-->>Caller : 更新缓存并返回
end
end
```

图表来源
- [self-login-resolver.ts:34-92](file://packages/api/src/infrastructure/github/self-login-resolver.ts#L34-L92)

章节来源
- [self-login-resolver.ts:23-95](file://packages/api/src/infrastructure/github/self-login-resolver.ts#L23-L95)

### 仓库扫描与收件箱
- 仓库扫描（RepoScanTaskSpec）
  - 每 5 分钟轮询允许列表内的仓库，查询开放 PR/Issue。
  - 使用业务去重表（reconciliationDedup）过滤已通知事件，避免重复投递。
  - 通过 deliverConnectorMessage 投递到 per-repo 收件箱线程，触发 invokeTrigger。
- 收件箱通知格式
  - 包含事件类型、仓库名、对象编号、标题、作者、作者关联、URL 等元数据。
  - 支持 reconciliation 补偿扫描，标记基线并记录空闲周期。

```mermaid
sequenceDiagram
participant Scheduler as "调度器"
participant Scan as "RepoScanTaskSpec"
participant Dedup as "ReconciliationDedup"
participant Store as "线程绑定存储"
participant Deliver as "消息投递"
participant Trigger as "触发器"
Scheduler->>Scan : 触发轮询
Scan->>Scan : 查询开放 PR/Issue
Scan->>Dedup : 检查是否已通知
Dedup-->>Scan : 过滤结果
Scan->>Store : 获取 per-repo 收件箱线程
Store-->>Scan : 返回线程信息
Scan->>Deliver : 投递通知
Deliver-->>Scan : 投递成功
Scan->>Trigger : 触发猫执行
Trigger-->>Scan : 触发完成
```

图表来源
- [RepoScanTaskSpec.ts:103-200](file://packages/api/src/infrastructure/connectors/github-repo-event/RepoScanTaskSpec.ts#L103-L200)

章节来源
- [RepoScanTaskSpec.ts:83-200](file://packages/api/src/infrastructure/connectors/github-repo-event/RepoScanTaskSpec.ts#L83-L200)
- [repo-inbox.md:19-31](file://cat-cafe-skills/refs/repo-inbox.md#L19-L31)

### CI/CD 监控与冲突检测
- CI/CD 监控（cicd-tracking）
  - 默认每 60 秒轮询一次 PR 的状态检查聚合桶（aggregateBucket）。
  - 失败始终唤醒；成功仅在 intent=merge 时唤醒（进入 merge-gate）。
  - 去重基于 headSha:aggregateBucket，避免重复通知。
- 冲突检测
  - 基于 gh pr view 的 mergeable 状态变化进行检测。
  - fingerprint 在状态回到 MERGEABLE 时清除，避免误去重。

章节来源
- [cicd-tracking.md:8-18](file://cat-cafe-skills/refs/cicd-tracking.md#L8-L18)
- [cicd-tracking.md:66-78](file://cat-cafe-skills/refs/cicd-tracking.md#L66-L78)
- [F140-github-pr-automation.md:56-78](file://docs/features/F140-github-pr-automation.md#L56-L78)

### 代码审查反馈与噪声过滤
- Review 反馈轮询
  - 覆盖所有来源（Codex 云端 review、人类 reviewer、猫通过 gh pr review 留的 comments）。
  - 消息包含最高严重级别（P0/P1/P2），并按 decision 类型（CHANGES_REQUESTED/APPROVED/COMMENTED）附带分流操作指引。
- Setup-noise 过滤
  - 基于 bot 登录列表与上下文谓词吞掉 setup 类噪声评论，保留人类 reviewer 引用 setup 文案。
  - Rule A（自评作者跳过）与 Rule B（权威来源）合并为 Rule A-only。

章节来源
- [F140-github-pr-automation.md:65-71](file://docs/features/F140-github-pr-automation.md#L65-L71)
- [F140-github-pr-automation.md:127-139](file://docs/features/F140-github-pr-automation.md#L127-L139)
- [F140-github-pr-automation.md:140-156](file://docs/features/F140-github-pr-automation.md#L140-L156)

### PR 自动化流程与意图（intent）
- 注册 PR 追踪
  - register_pr_tracking 支持 optional intent: 'review' | 'merge'，默认 review。
  - intent 写入 task.automationState，re-register 时保留既有 intent。
- CI 成功唤醒策略
  - intent='merge' 时 CI 成功才唤醒；intent='review' 时仅投递消息不唤醒。
- 通知合流与下线邮件通道
  - 仅保留 polling 通道为唯一真相源，删除 email watcher 与相关组件。

章节来源
- [F140-github-pr-automation.md:166-180](file://docs/features/F140-github-pr-automation.md#L166-L180)
- [F140-github-pr-automation.md:181-225](file://docs/features/F140-github-pr-automation.md#L181-L225)

## 依赖分析
- 组件耦合
  - github-schedule-factories.ts 依赖 TaskStore、路由器、触发器、自动执行器等，形成高内聚低耦合的轮询层。
  - RepoScanTaskSpec 依赖 Redis 去重与线程绑定存储，确保补偿扫描与消息投递一致性。
- 外部依赖
  - GitHub CLI（gh）与 API，用于查询 PR/Issue、状态检查与仓库视图校验。
  - Redis 用于去重与线程绑定持久化。
- 循环依赖
  - 未发现循环依赖迹象；各模块职责清晰，通过接口与工厂解耦。

```mermaid
graph LR
FACT["github-schedule-factories.ts"] --> TS["TaskStore"]
FACT --> CR["ConflictRouter"]
FACT --> RR["ReviewFeedbackRouter"]
FACT --> IR["ConnectorInvokeTrigger"]
FACT --> AE["ConflictAutoExecutor"]
SCAN["RepoScanTaskSpec.ts"] --> RD["ReconciliationDedup"]
SCAN --> BS["ConnectorThreadBindingStore"]
SCAN --> DEL["deliverConnectorMessage()"]
```

图表来源
- [github-schedule-factories.ts:49-82](file://packages/api/src/domains/plugin/github-schedule-factories.ts#L49-L82)
- [RepoScanTaskSpec.ts:43-71](file://packages/api/src/infrastructure/connectors/github-repo-event/RepoScanTaskSpec.ts#L43-L71)

章节来源
- [github-schedule-factories.ts:49-82](file://packages/api/src/domains/plugin/github-schedule-factories.ts#L49-L82)
- [RepoScanTaskSpec.ts:43-71](file://packages/api/src/infrastructure/connectors/github-repo-event/RepoScanTaskSpec.ts#L43-L71)

## 性能考量
- 轮询频率与去重
  - CI/CD 轮询间隔为 60 秒，冲突与 Review 轮询遵循 TaskSpec_P1 模式，避免过度 API 调用。
  - 去重基于 headSha:aggregateBucket 与业务去重表，减少重复通知与触发。
- 资源限制
  - 仓库扫描支持分批处理与偏移轮转，避免一次性处理过多工作项。
- 令牌与环境
  - 仅在必要时注入令牌，降低凭据泄露风险；令牌指纹缓存减少外部调用次数。

## 故障排除指南
- Webhook 配置
  - 确保公网可达的 webhook endpoint，配置 X-Hub-Signature-256 与 GITHUB_WEBHOOK_SECRET。
  - 配置 GITHUB_REPO_ALLOWLIST 与 GITHUB_REPO_INBOX_CAT_ID，三者齐全后 GitHubRepoWebhookHandler 才会注册到路由。
- 令牌与权限
  - GITHUB_TOKEN 需具备仓库读取与 PR 状态查询权限；GITHUB_MCP_PAT 用于 GitHub MCP 工具与 review 内容抓取。
  - 若 gh auth status 不可用，优雅降级并记录警告，不中断系统运行。
- Redis 依赖
  - repo-scan 依赖 Redis（去重、线程绑定、消息投递），若未配置则调度条目处于 pending 状态，待环境完备后自动启用。
- 常见问题
  - webhook 重复或丢失：依赖 reconciliation 补偿扫描；若某仓库从未收到 webhook，则 repo-scan 跳过并记录告警。
  - Review 反馈噪声：启用 Setup-noise 过滤与 Rule A-only，避免 bot 评论与 setup 文案干扰。

章节来源
- [repo-inbox.md:226-257](file://cat-cafe-skills/refs/repo-inbox.md#L226-L257)
- [cicd-tracking.md:95-102](file://cat-cafe-skills/refs/cicd-tracking.md#L95-L102)
- [github-schedule-factories.ts:145-180](file://packages/api/src/domains/plugin/github-schedule-factories.ts#L145-L180)

## 结论
GitHub 集成通过“发现-认领-追踪”三层架构，结合统一调度框架与消息投递管线，实现了对 PR 生命周期的全链路可观测与自动化。插件配置参数（GITHUB_TOKEN、GITHUB_SETUP_NOISE_BOT_LOGINS、GITHUB_MCP_PAT）在保障功能完整性的同时，强调最小权限与安全隔离。仓库扫描与收件箱机制确保新事件及时触达维护者，PR 注册与意图（intent）使 CI/CD、冲突与 Review 反馈的处理策略可按需定制。整体设计兼顾可靠性、可扩展性与安全性，适合在开源与企业环境中部署与演进。

## 附录

### 安装与配置步骤
- 基础环境
  - 安装 Node.js、pnpm、Redis，克隆仓库并执行 pnpm install 与 pnpm build。
  - 复制 .env.example 为 .env，按需配置基础设施端口与 Redis。
- 启动服务
  - 使用 pnpm start 启动前端（3003）、API（3004）与 Redis（6399）。
  - 如需后台运行，使用 --daemon；如需内存模式，使用 --memory。
- GitHub 插件启用
  - 在 Hub → System Settings → Account Configuration 中添加 GitHub CLI 认证。
  - 配置插件环境变量：GITHUB_TOKEN、GITHUB_MCP_PAT（可选）、GITHUB_SETUP_NOISE_BOT_LOGINS（可选）。
  - 配置仓库收件箱：GITHUB_REPO_ALLOWLIST、GITHUB_REPO_INBOX_CAT_ID（三者齐全后 repo-scan 才启用）。

章节来源
- [SETUP.md:32-634](file://SETUP.md#L32-L634)
- [plugin.yaml:12-24](file://plugins/github/plugin.yaml#L12-L24)
- [github-schedule-factories.ts:145-180](file://packages/api/src/domains/plugin/github-schedule-factories.ts#L145-L180)

### 环境变量参考
- GITHUB_TOKEN：用于 gh CLI 认证与 API 调用。
- GITHUB_SETUP_NOISE_BOT_LOGINS：Setup-noise 过滤使用的 bot 登录列表。
- GITHUB_MCP_PAT：GitHub MCP 工具与 review 内容抓取使用的 PAT。
- GITHUB_REPO_ALLOWLIST：允许扫描的仓库白名单（逗号分隔）。
- GITHUB_REPO_INBOX_CAT_ID：仓库收件箱通知的收件猫 ID。
- GH_TOKEN：备用令牌（优先级低于 GITHUB_TOKEN）。

章节来源
- [plugin.yaml:13-24](file://plugins/github/plugin.yaml#L13-L24)
- [gh-cli-env.ts:17-25](file://packages/api/src/infrastructure/github/gh-cli-env.ts#L17-L25)
- [repo-inbox.md:244-251](file://cat-cafe-skills/refs/repo-inbox.md#L244-L251)

### 与 Cat Cafe 技能系统的集成
- 仓库收件箱（F141）
  - opensource-ops 技能：维护者在收件箱中进行首反与路由。
  - refs/repo-inbox.md：提供通知格式与 webhook 配置指南。
- PR 信号追踪（F140）
  - merge-gate 技能：告知猫猫注册 PR 后会收到三类通知（CI + 冲突 + review feedback）。
  - receive-review 技能：补充 GitHub PR review feedback 入口的处理流程。
  - refs/pr-signals.md：新增 PR Signals 通知格式、处理策略与配置说明。
- CI/CD 跟踪（F133）
  - cicd-tracking.md：定义 CI/CD 状态迁移去重与生命周期事件，指导猫猫处理策略。

章节来源
- [repo-inbox.md:88-91](file://cat-cafe-skills/refs/repo-inbox.md#L88-L91)
- [F140-github-pr-automation.md:79-84](file://docs/features/F140-github-pr-automation.md#L79-L84)
- [cicd-tracking.md:1-145](file://cat-cafe-skills/refs/cicd-tracking.md#L1-L145)