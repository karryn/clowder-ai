# 首席愿景官(CVO)模式

<cite>
**本文档引用的文件**
- [F087: 猫猫训练营（CVO Bootcamp）](file://docs/features/F087-cvo-bootcamp.md)
- [F110: 训练营愿景引导增强 — CVO 需求挖掘 + SOP 显式加载](file://docs/features/F110-bootcamp-vision-elicitation.md)
- [Cat Café 开源计划](file://docs/features/F059-open-source-plan.md)
- [Cat Café 愿景](file://docs/VISION.md)
- [共享规则（家规）](file://cat-cafe-skills/refs/shared-rules.md)
- [愿景救援（Vision Rescue）](file://cat-cafe-skills/vision-rescue/SKILL.md)
- [协作思维（Collaborative Thinking）](file://cat-cafe-skills/collaborative-thinking/SKILL.md)
- [特性生命周期（Feat Lifecycle）](file://cat-cafe-skills/feat-lifecycle/SKILL.md)
- [开发 SOP 定义](file://sop-definitions/development.yaml)
- [SOP 定义说明](file://sop-definitions/README.md)
- [视频创作 SOP 框架](file://sop-definitions/stubs/video-cocreation.yaml)
- [技术文章 SOP 框架](file://sop-definitions/stubs/tech-article.yaml)
- [开源计划（F059）](file://docs/features/F059-open-source-plan.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件系统化阐述 Clowder AI 的首席愿景官（Chief Vision Officer, CVO）模式。CVO 不是传统意义上的管理者或程序员，而是团队的愿景制定者与协作者：负责表达愿景、做出关键决策、塑造团队文化、共同创作并保持存在感。CVO 模式通过「训练营」和「SOP 显式加载」两大机制，将愿景引导、需求挖掘、协作规范与质量闭环有机融合，改变人机协作范式，让每个用户都能在与 AI 团队的共创中，从「有想法但做不出来」走向「能带着团队把它做出来」。

## 项目结构
Clowder AI 的 CVO 模式以「愿景 + 协作 + SOP」为核心，围绕以下关键文档与技能展开：
- 愿景与哲学：Cat Café 愿景、开源计划、共享规则（家规）
- 训练营与引导：CVO Bootcamp、Bootcamp 愿景引导增强
- 协作框架：协作思维、特性生命周期
- SOP 体系：开发 SOP 定义、SOP 框架模板
- 决策与救援：愿景救援（绝境反转）

```mermaid
graph TB
subgraph "愿景与哲学"
VISION["Cat Café 愿景"]
OPEN_SOURCE["开源计划F059"]
SHARED_RULES["共享规则家规"]
end
subgraph "训练营与引导"
BOOTCAMP["CVO BootcampF087"]
VISION_ELICIT["Bootcamp 愿景引导增强F110"]
end
subgraph "协作框架"
COLLAB_THINK["协作思维Skill"]
FEAT_LIFECYCLE["特性生命周期Skill"]
end
subgraph "SOP 体系"
DEV_SOP["开发 SOP 定义"]
SOP_STUBS["SOP 框架模板"]
end
subgraph "决策与救援"
VISION_RESCUE["愿景救援Vision Rescue"]
end
VISION --> BOOTCAMP
OPEN_SOURCE --> BOOTCAMP
SHARED_RULES --> BOOTCAMP
BOOTCAMP --> VISION_ELICIT
VISION_ELICIT --> COLLAB_THINK
VISION_ELICIT --> FEAT_LIFECYCLE
DEV_SOP --> FEAT_LIFECYCLE
SOP_STUBS --> DEV_SOP
COLLAB_THINK --> VISION_RESCUE
```

**图表来源**
- [Cat Café 愿景:1-55](file://docs/VISION.md#L1-L55)
- [CVO Bootcamp（F087）:1-297](file://docs/features/F087-cvo-bootcamp.md#L1-L297)
- [Bootcamp 愿景引导增强（F110）:1-197](file://docs/features/F110-bootcamp-vision-elicitation.md#L1-L197)
- [共享规则（家规）:1-796](file://cat-cafe-skills/refs/shared-rules.md#L1-L796)
- [协作思维（Skill）:1-132](file://cat-cafe-skills/collaborative-thinking/SKILL.md#L1-L132)
- [特性生命周期（Skill）:1-420](file://cat-cafe-skills/feat-lifecycle/SKILL.md#L1-L420)
- [开发 SOP 定义:1-150](file://sop-definitions/development.yaml#L1-L150)
- [SOP 定义说明:1-20](file://sop-definitions/README.md#L1-L20)
- [愿景救援（Vision Rescue）:1-147](file://cat-cafe-skills/vision-rescue/SKILL.md#L1-L147)

**章节来源**
- [Cat Café 愿景:1-55](file://docs/VISION.md#L1-L55)
- [CVO Bootcamp（F087）:1-297](file://docs/features/F087-cvo-bootcamp.md#L1-L297)
- [Bootcamp 愿景引导增强（F110）:1-197](file://docs/features/F110-bootcamp-vision-elicitation.md#L1-L197)
- [共享规则（家规）:1-796](file://cat-cafe-skills/refs/shared-rules.md#L1-L796)

## 核心组件
- CVO 角色定位：用户是 CVO，不是甲方路由器。CVO 负责表达愿景、判断结果、持续纠偏，授权 AI 团队自主行动，只在关键决策点介入。
- 训练营（Bootcamp）：通过「新手引导 + 游戏化任务」，让用户在真实 feat lifecycle 中体验 CVO 能力，包括表达愿景、判断方案、纠偏、协调冲突与复盘总结。
- 愿景引导增强（F110）：在 Bootcamp Phase 5 中引入结构化采访流程、隐藏需求发现机制与 SOP 显式加载，确保从愿景到执行的无缝衔接。
- 协作框架（Skill）：协作思维（多猫独立思考、讨论收敛）与特性生命周期（立项、设计确认、完成闭环）构成 CVO 的日常协作工具箱。
- SOP 体系：开发 SOP 定义与 SOP 框架模板为 CVO 提供标准化的执行路径与质量门禁，确保每一步都有「证据 + 可验证」。

**章节来源**
- [共享规则（家规）:101-103](file://cat-cafe-skills/refs/shared-rules.md#L101-L103)
- [CVO Bootcamp（F087）:15-297](file://docs/features/F087-cvo-bootcamp.md#L15-L297)
- [Bootcamp 愿景引导增强（F110）:45-148](file://docs/features/F110-bootcamp-vision-elicitation.md#L45-L148)
- [协作思维（Skill）:1-132](file://cat-cafe-skills/collaborative-thinking/SKILL.md#L1-L132)
- [特性生命周期（Skill）:1-420](file://cat-cafe-skills/feat-lifecycle/SKILL.md#L1-L420)
- [开发 SOP 定义:1-150](file://sop-definitions/development.yaml#L1-L150)

## 架构总览
CVO 模式的运行架构以「愿景引导 → 协作执行 → SOP 约束 → 质量闭环」为主线，贯穿训练营与日常协作：

```mermaid
sequenceDiagram
participant User as "用户CVO"
participant Bootcamp as "训练营F087/F110"
participant Skills as "协作技能Skill"
participant SOP as "SOP 体系"
participant Runtime as "运行时Cat Cafe"
User->>Bootcamp : 表达愿景/选择任务
Bootcamp->>Skills : 结构化采访/隐藏需求挖掘
Skills->>SOP : 显式加载对应阶段 SOP
SOP->>Runtime : 触发阶段门禁/硬规则
Runtime-->>Skills : 执行结果/证据
Skills-->>Bootcamp : 收敛/决策/复盘
Bootcamp-->>User : 可验证的阶段性成果
```

**图表来源**
- [CVO Bootcamp（F087）:44-59](file://docs/features/F087-cvo-bootcamp.md#L44-L59)
- [Bootcamp 愿景引导增强（F110）:67-125](file://docs/features/F110-bootcamp-vision-elicitation.md#L67-L125)
- [协作思维（Skill）:45-73](file://cat-cafe-skills/collaborative-thinking/SKILL.md#L45-L73)
- [开发 SOP 定义:6-150](file://sop-definitions/development.yaml#L6-L150)

## 详细组件分析

### CVO 角色与职责
- 表达愿景：通过结构化采访，将用户的模糊想法转化为明确的 Feature spec，包含成功标准与需求点清单。
- 做出关键决策：在方案选择、纠偏与冲突协调中承担最终裁决，确保方向正确与质量可控。
- 塑造团队文化：倡导「面向终态、不绕路」「共创伙伴、不是木头人」「方向正确 > 执行速度」「单一真相源」「可验证才算完成」等价值观。
- 共同创作：与 AI 团队并肩工作，保持存在感，确保每一步产物都是终态基座而非脚手架。
- 保持存在感：在训练营完成后，线程仍保持引导模式，持续为用户提供帮助入口。

**章节来源**
- [共享规则（家规）:34-85](file://cat-cafe-skills/refs/shared-rules.md#L34-L85)
- [Cat Café 愿景:22-45](file://docs/VISION.md#L22-L45)
- [CVO Bootcamp（F087）:87-96](file://docs/features/F087-cvo-bootcamp.md#L87-L96)

### 训练营（Bootcamp）工作流程
- 入口与引导：Sidebar 按钮与空消息态 CTA 引导用户进入「🎓 猫猫训练营」，自动创建引导线程。
- 环境检测与配置帮助：自动检测 MCP、依赖与配置，主动协助用户解决问题。
- 任务选择与体验：提供多难度任务菜单，用户自选感兴趣的任务，体验完整 feat lifecycle。
- 真实协作：在立项、设计、开发、Review、完成与回顾等阶段，CVO 做出关键决策，AI 团队提供专业执行。
- 成就与持续帮助：通过 F075 猫猫排行榜记录关键决策时刻，训练营线程保持 pinned 状态，便于回访。

```mermaid
flowchart TD
Start(["进入训练营"]) --> EnvCheck["环境检测与配置帮助"]
EnvCheck --> TaskSelect["任务选择菜单制"]
TaskSelect --> Kickoff["立项结构化采访"]
Kickoff --> Design["设计多猫独立思考"]
Design --> Dev["实现TDD/Worktree"]
Dev --> Review["Review跨猫审阅"]
Review --> Complete["完成Merge Gate/Quality Gate"]
Complete --> Retro["回顾Feat Lifecycle Completion"]
Retro --> Achievement["成就解锁排行榜"]
Achievement --> ContinueHelp["持续帮助入口线程保持"]
ContinueHelp --> End(["完成"])
```

**图表来源**
- [CVO Bootcamp（F087）:44-96](file://docs/features/F087-cvo-bootcamp.md#L44-L96)
- [Bootcamp 愿景引导增强（F110）:112-125](file://docs/features/F110-bootcamp-vision-elicitation.md#L112-L125)

**章节来源**
- [CVO Bootcamp（F087）:42-175](file://docs/features/F087-cvo-bootcamp.md#L42-L175)
- [Bootcamp 愿景引导增强（F110）:127-148](file://docs/features/F110-bootcamp-vision-elicitation.md#L127-L148)

### 决策框架与反馈机制
- 决策框架：协作思维（Multi-mention）提供「独立思考 → 串行讨论 → 扇入综合 → 审阅补充 → CVO 反馈」的五阶段流程，确保分歧被保留与收敛。
- 显式加载 SOP：在 Bootcamp 中为每个阶段标注「此时必须加载的 SOP skill」，如 feat-lifecycle、collaborative-thinking、worktree、tdd、request-review、receive-review、merge-gate、quality-gate 等。
- 质量闭环：开发 SOP 定义包含硬规则与陷阱警示，如「Feature spec 必须有 AC + 需求点 checklist」「实现前必须 main 双向同步」「Review 请求必须附原始需求摘录」等，确保可验证完成。
- 绝境反转：当出现「投降包装」「回声室」「工具优先级不当」等信号时，使用愿景救援（Desperation Packet）六问门禁，拒绝在证据不足时宣布失败。

```mermaid
classDiagram
class 协作思维 {
+独立思考()
+串行讨论()
+扇入综合()
+审阅补充()
+CVO反馈()
}
class 开发SOP {
+kickoff_hard_rules
+impl_hard_rules
+quality_gate_hard_rules
+review_hard_rules
+merge_hard_rules
+completion_hard_rules
}
class 愿景救援 {
+六问门禁()
+拒绝投降()
+外部声音()
+不同视角伙伴()
}
协作思维 --> 开发SOP : "显式加载对应阶段SOP"
协作思维 --> 愿景救援 : "绝境时触发"
开发SOP --> 愿景救援 : "证据不足时拒绝终止"
```

**图表来源**
- [协作思维（Skill）:45-73](file://cat-cafe-skills/collaborative-thinking/SKILL.md#L45-L73)
- [开发 SOP 定义:6-150](file://sop-definitions/development.yaml#L6-L150)
- [愿景救援（Vision Rescue）:101-112](file://cat-cafe-skills/vision-rescue/SKILL.md#L101-L112)

**章节来源**
- [协作思维（Skill）:1-132](file://cat-cafe-skills/collaborative-thinking/SKILL.md#L1-L132)
- [开发 SOP 定义:1-150](file://sop-definitions/development.yaml#L1-L150)
- [愿景救援（Vision Rescue）:1-147](file://cat-cafe-skills/vision-rescue/SKILL.md#L1-L147)

### 愿景引导增强（F110）详解
- 结构化采访流程：「画面感 → 约束+成功标准 → 优先级（可选）」三轮动态制，每轮最多 2 个问题，支持「不知道」时的示例与卡片辅助。
- 隐藏需求发现：通过「基础信号 + 视觉信号」主动挖掘隐性需求，避免仅凭功能描述导致的 UX 偏差。
- SOP 显式加载：在 Bootcamp 中为每个阶段标注「此时必须加载的 SOP skill」，并用白话解释每个环节为什么需要人类判断。

**章节来源**
- [Bootcamp 愿景引导增强（F110）:45-148](file://docs/features/F110-bootcamp-vision-elicitation.md#L45-L148)

### 特性生命周期（Feat Lifecycle）与 CVO
- 立项（Kickoff）：关联检测、分配 F 编号、创建聚合文件、更新 ROADMAP、创建毛线球任务。
- 讨论（Discussion）：采访式澄清、开放讨论、落盘到 feature-discussions。
- 设计确认（Design Gate）：按功能类型分流确认，前端 UI/UX 由 CVO 审核，后端/架构由猫猫讨论后上报。
- 完成（Completion）：愿景对照、跨猫交叉验证、User Visibility Disclosure、Close Gate Report、状态更新与真相源同步。

**章节来源**
- [特性生命周期（Skill）:32-420](file://cat-cafe-skills/feat-lifecycle/SKILL.md#L32-L420)

### SOP 体系与框架模板
- 开发 SOP 定义：包含 kick-off、impl、quality-gate、review、merge、completion 等阶段的硬规则与陷阱警示，确保每步都有证据与可验证性。
- SOP 框架模板：stubs 目录提供 domain-generic 的模板（如 video-cocreation、tech-article），用于未来 SOP 域的 schema 校验与扩展。

**章节来源**
- [开发 SOP 定义:1-150](file://sop-definitions/development.yaml#L1-L150)
- [SOP 定义说明:1-20](file://sop-definitions/README.md#L1-L20)
- [视频创作 SOP 框架:1-10](file://sop-definitions/stubs/video-cocreation.yaml#L1-L10)
- [技术文章 SOP 框架:1-10](file://sop-definitions/stubs/tech-article.yaml#L1-L10)

### 愿景救援（Vision Rescue）方法论
当出现「摆动 3 轮」「投降包装成理性」「回声室」「收口冲动」等信号时，使用五步框架：
1. 识别：是否处于绝境
2. 回到第一真相源：代码 > 文档 > 博客 > 推测
3. 找外部声音：社区/开源/换关键词
4. 喊伙伴：不同方法论的人
5. 拒绝投降（除非 CVO signoff）

并以「Desperation Packet 六问门禁」作为终止判断的证据契约。

**章节来源**
- [愿景救援（Vision Rescue）:31-147](file://cat-cafe-skills/vision-rescue/SKILL.md#L31-L147)

## 依赖分析
- 从属关系：F087（CVO Bootcamp）演进自 F059（开源计划），并通过 F110（Bootcamp 愿景引导增强）完善引导能力。
- 相关特性：F075（猫猫排行榜）、F090（像素猫猫大作战）、F096（可交互富文本）等为训练营提供成就与交互基础。
- 技能依赖：Bootcamp 引导依赖协作思维、特性生命周期等技能的显式加载与执行。

```mermaid
graph LR
F059["开源计划F059"] --> F087["CVO BootcampF087"]
F087 --> F110["Bootcamp 愿景引导增强F110"]
F087 --> F075["猫猫排行榜F075"]
F087 --> F090["像素猫猫大作战F090"]
F087 --> F096["可交互富文本F096"]
F110 --> COLLAB["协作思维Skill"]
F110 --> FEAT["特性生命周期Skill"]
```

**图表来源**
- [开源计划（F059）:1-365](file://docs/features/F059-open-source-plan.md#L1-L365)
- [CVO Bootcamp（F087）:277-283](file://docs/features/F087-cvo-bootcamp.md#L277-L283)
- [Bootcamp 愿景引导增强（F110）:165-168](file://docs/features/F110-bootcamp-vision-elicitation.md#L165-L168)

**章节来源**
- [开源计划（F059）:1-365](file://docs/features/F059-open-source-plan.md#L1-L365)
- [CVO Bootcamp（F087）:277-283](file://docs/features/F087-cvo-bootcamp.md#L277-L283)
- [Bootcamp 愿景引导增强（F110）:165-168](file://docs/features/F110-bootcamp-vision-elicitation.md#L165-L168)

## 性能考量
- 人机协作效率：通过「结构化采访 + 显式加载 SOP」减少无效往返，确保每轮对话都有明确产出与证据。
- 决策成本控制：协作思维的独立思考与扇入综合避免「同角度三只猫」的回声室，降低反复试错成本。
- 质量门禁前置：开发 SOP 的硬规则与陷阱警示在早期拦截常见问题，减少后期返工。
- 可验证完成：以证据说话，避免「信心表达」导致的虚假进度，提升整体交付质量。

## 故障排查指南
- 采访流程卡顿：若用户表达困难，使用「不知道」时的示例与卡片辅助，或通过桥接仪式（庆祝就任 CVO、角色切换卡）缓解心理压力。
- 隐藏需求遗漏：遵循「基础信号 + 视觉信号」清单，主动追问「成功标准」「现有替代」「场景痛点」等关键问题。
- SOP 加载遗漏：在 Bootcamp 中为每个阶段标注「此时必须加载的 SOP skill」，并用白话解释为什么需要人类判断。
- 绝境信号误判：当出现「摆动 3 轮」「投降包装」「回声室」等信号时，立即触发愿景救援，使用六问门禁进行证据链校验。
- 质量门禁触发：若出现「Feature spec 缺失 AC + 需求点 checklist」「Review 请求未附原始需求摘录」「合入后擅自更新 runtime」等问题，依据开发 SOP 硬规则进行拦截与修正。

**章节来源**
- [Bootcamp 愿景引导增强（F110）:170-177](file://docs/features/F110-bootcamp-vision-elicitation.md#L170-L177)
- [愿景救援（Vision Rescue）:116-147](file://cat-cafe-skills/vision-rescue/SKILL.md#L116-L147)
- [开发 SOP 定义:9-150](file://sop-definitions/development.yaml#L9-L150)

## 结论
CVO 模式通过「愿景引导 + 协作执行 + SOP 约束 + 质量闭环」，将用户从「有想法但做不出来」转变为「能带着团队把它做出来」。训练营（F087/F110）提供了可迁移的养成经验，协作思维与特性生命周期构成了日常工作的工具箱，开发 SOP 体系与愿景救援确保了方向正确与可验证完成。这一模式不仅改变了人机协作方式，也为开源生态中的协作治理提供了可复用的框架。

## 附录
- 操作示例与最佳实践
  - 表达愿景：使用「画面感 → 约束+成功标准 → 优先级（可选）」三轮采访模板，每轮不超过 2 个问题。
  - 判断方案：在多猫独立思考后，基于「共识区」「分歧区」「待决事项」进行扇入综合，必要时升级 CVO 决策。
  - 纠偏与冲突协调：在实现过程中，通过「不同视角伙伴」与「外部声音」打破回声室，避免「补锅匠」式战术勤劳。
  - 绝境反转：当出现「投降包装」「现状最优」等收口语言时，立即填写 Desperation Packet 六问，拒绝在证据不足时终止。
  - 成就与复盘：在关键决策时刻解锁成就徽章，完成阶段进行回顾与反思胶囊，沉淀可复用的协作模式。

**章节来源**
- [CVO Bootcamp（F087）:151-160](file://docs/features/F087-cvo-bootcamp.md#L151-L160)
- [Bootcamp 愿景引导增强（F110）:135-148](file://docs/features/F110-bootcamp-vision-elicitation.md#L135-L148)
- [协作思维（Skill）:75-96](file://cat-cafe-skills/collaborative-thinking/SKILL.md#L75-L96)
- [愿景救援（Vision Rescue）:101-112](file://cat-cafe-skills/vision-rescue/SKILL.md#L101-L112)