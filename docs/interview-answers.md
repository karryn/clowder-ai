# Cat Café (Clowder AI) 面试题回答汇总

> 本文档系统整理各大厂面试中关于猫猫项目的高频问题与深度回答。

---

## 一、整体架构与技术亮点

### 1. 猫猫的整体架构设计除了 multi-agent 还有什么技术亮点？

猫猫的架构远不止 multi-agent，核心亮点包括六层纵深架构：

1. **六层任务隔离体系**：Git worktree（文件级）→ 端口 & Redis 偏移（服务级）→ Profile 环境变量（配置级）→ Thread 编排（编排级）→ 调度器重叠守卫 & Pipeline Ledger（运行级）→ Electron 进程边界（桌面级）
2. **本地优先记忆系统（F102）**：SQLite + FTS5 全文检索 + vec0 向量检索 + RRF 融合排序，项目级物理隔离（每个项目独立 `evidence.sqlite`）
3. **自进化机制（F100）**：三模式闭环（Scope Guard / Process Evolution / Knowledge Evolution），五级知识成熟度阶梯（Episode → Pattern → Draft → Validated → Standard）
4. **Skills 框架**：manifest.yaml 单一真相源 + 三层渐进式加载（常驻元数据 → SKILL.md 正文 → refs/assets 按需读取），40+ 专业技能按需注入
5. **A2A 通信协议**：@mention 行首路由 + 多提及状态机 + 回调目标回流，非 Google A2A 协议的自研轻量方案
6. **愿景驱动开发**：不是需求驱动，而是 CVO（Chief Vision Officer，人类共创者）守护愿景，猫猫自主判断如何执行

### 2. 架构分层设计的原因

```
Layer 1: Identity & Provider — 猫=身份/引擎映射（布偶=Claude, 缅因=GPT, 暹罗=Gemini）
Layer 2: Governance & SOP — 协作纪律、流程门禁、愿景守护
Layer 3: Collaboration Semantics — A2A @mention路由、跨族review、CVO终裁
Layer 4: Unified Execution Plane — InvocationQueue统一入队、自动执行/暂停/恢复/取消
Layer 5: Shared State / Memory — Thread/Task/Session、evidence.sqlite、Knowledge Feed
Layer 6: Runtime / Tools / Storage — React+Zustand、Provider Adapters、MCP Servers、Redis/SQLite/git
```

**为什么这样分层**：每一层只关心自己的事，上层不需要知道下层怎么实现。比如 Layer 3 的路由不需要知道 Layer 6 用的是 Redis 还是 Memory 模式。这种关注点分离让系统可以渐进演进——替换存储不影响路由，新增猫猫不影响协作协议。

### 3. 和 Claude Code 的架构差异

| 维度 | Claude Code | Cat Café |
|------|------------|----------|
| **Agent 数量** | 单 agent | 多 agent 对等协作 |
| **身份系统** | 无持久身份 | 每只猫有独立身份、人格、记忆，跨 session 持续 |
| **记忆** | 项目级 CLAUDE.md | 五层记忆（短期全文 → 摘要 → 证据库 → 全局知识 → 自进化知识） |
| **协作模式** | 单人单 agent | @mention 路由 + 球权模型 + 跨族 review |
| **模型绑定** | Claude only | 多模型混用（Claude 写码、GPT review、Gemini 设计） |
| **自进化** | 无 | 三模式闭环 + 五级阶梯 |
| **平台层** | CLI | CLI + Web + Desktop (Electron) |

---

## 二、记忆系统

### 1. 记忆系统为什么设计成五层架构？

五层设计是为了解决**不同时间尺度和不同粒度的知识召回问题**：

| 层级 | 内容 | 生命周期 | 解决的问题 |
|------|------|----------|-----------|
| **L0 短期** | 当前 session 全文消息 | 单次会话 | 实时对话连贯性 |
| **L1 摘要** | LSM 分层摘要（L0实时拼接、L1抽取式、L2 Rollup） | 跨 session | 长对话不丢失关键结论 |
| **L2 证据库** | evidence.sqlite（docs/decisions/features/lessons） | 项目生命周期 | 精准检索项目知识 |
| **L3 全局知识** | global_knowledge.sqlite + Skills + 家规 | 跨项目 | 猫猫出征新项目带走经验 |
| **L4 自进化** | Episode Card → Method Card → Skill Draft | 永久 | 从经验中学习方法论 |

**为什么不是单层 RAG**：单层 RAG 把所有知识等同对待，无法区分"刚才说的"和"上周验证过的架构决策"。五层设计让**高权威知识（验证过的架构决策）天然比低权威知识（聊天消息）权重更高**。

### 2. 低权威记忆如何晋级？聊天消息能变成架构决策吗？

可以，但需要走**知识对象化生产线**：

```
聊天消息/协作经验 → Episode Card（原始记录）→ Dual Distillation（蒸馏）→ Eval Ledger（A/B验证）→ 五级阶梯晋升
```

具体流程：
1. **Episode Card**：记录高价值协作的 6 类 context（任务情境/证据地图/推理转折/人类提示点/边界与克制/后续动作）
2. **Dual Distillation**：蒸馏成 **Skill Draft**（步骤稳定的流程）或 **Method Card**（高风险/跨领域方法论）
3. **Eval Ledger**：Replay A/B 验证——同模型版本 + 同 prompt skeleton + 低温固定采样 + paired comparison
4. **五级阶梯晋升**：L0(Episode) → L1(Pattern, ≥2相似episode) → L2(Draft, smoke gate ≥3通过) → L3(Validated, ≥6 uses, ≥2 agents, ≥80%有效) → L4(Standard, ≥12 uses, CVO批准)

**核心原则**：聊天消息不会直接变成决策，必须经过蒸馏+验证+晋升。过时的知识通过 `superseded_by` 字段标记，避免"过时高相似决策比查不到更危险"的问题。

### 3. 记忆的治理与合并——冲突怎么办？

- **真相源分层**：索引（evidence.sqlite）= 编译产物可重建；工作流状态（markers/*.yaml）= git-tracked 持久存储；知识真相源 = docs/*.md 文件
- **冲突解决**：`supersedes` / `invalidates` 关系类型 + `superseded_by` 字段，新知识显式覆盖旧知识
- **Marker 状态机**：`captured → normalized → approved → materialized → indexed`（+ `rejected` / `needs_review` 分支）
- **联邦检索不混写**：`KnowledgeResolver` 融合全局只读 + 项目读写两个 SQLite index，用 RRF rank fusion，全局层不会被项目层污染

### 4. 向量用的什么？为什么用向量？

- **Embedding 模型**：Qwen3-Embedding-0.6B（主方案）+ multilingual-e5-small（兜底），MRL 维度可调（默认 768 维）
- **为什么选 Qwen3**：C-MTEB 66.33 远超 MiniLM，中英混排核心场景表现优秀，统一 Qwen 技术栈
- **为什么需要向量**：纯 BM25/FTS5 只能做词法匹配，无法处理语义相似（"性能优化" vs "提升速度"）和跨语言检索（英文 query 命中中文文档）。向量检索补充语义召回通道
- **检索架构**：lexical（BM25）+ semantic（向量 NN）+ hybrid（RRF 融合），支持 fail-open 降级（embedding 不可用时退化为 lexical）

### 5. grep 先验知识 vs BM25 + 向量

- **grep**：精确字符串匹配，适合已知关键词/标识符搜索，零误召回但无泛化能力
- **BM25（FTS5）**：统计加权全文检索，能处理同义词和频率信号，但无法理解语义
- **向量检索**：语义空间近邻搜索，能捕获"意思相近但措辞不同"的内容，但精确度不如 BM25

Cat Café 的做法是**三路融合**：
```
hybrid mode = lexical(BM25) 候选池 ∩ semantic(向量 NN) → RRF rank fusion → 最终排序
```
BM25 候选池大小 = max(limit×4, 20) cap 100，确保向量检索有足够候选。这不是二选一，而是互补。

### 6. 短期记忆全文加载 vs 长期记忆压缩匹配

- **短期记忆**：当前 session 全文加载（受 per-cat context budget 限制），保证对话连贯性
- **长期记忆**：多层压缩策略——
  - LSM 分层摘要（L0 实时拼接、L1 抽取式摘要、L2 Rollup）
  - evidence.sqlite 索引检索（按需召回，不是全量加载）
  - Smart Window 机制：上下文压力 >80% 时注入 briefing，对旧消息做 burst detection + tombstone（墓碑摘要）+ evidence recall

### 7. 摘要只在结束时做还是过程中也做？过程中总结会不会失忆？

**过程中也在做**。LSM 分层摘要设计：
- **L0 实时拼接**：当前 session 内的消息实时拼接
- **L1 抽取式摘要**：定时对已完成的 thread 做抽取式摘要（不是生成式，避免幻觉）
- **L2 Rollup**：多个 L1 摘要合并为更高层概括

**防失忆机制**：
- **Tombstone（墓碑）**：被压缩掉的内容不是丢弃，而是生成摘要占位符，猫可以知道"这里曾经讨论过什么"
- **Evidence Recall**：关键信息被提取到 evidence.sqlite，即使消息被压缩，知识仍然可检索
- **Carry Over**：`summary_state` 表有 `carry_over` 字段，确保重要上下文跨压缩保留

---

## 三、Multi-Agent 协作

### 1. multi-agent 到底如何决策？为什么拉新 agent 进来会有这样的决策？

Cat Café 的 multi-agent **没有 Boss Agent**，采用对等协作 + 球权模型：

**决策机制**：
1. **用户发消息** → InvocationQueue 统一入队（user/agent/multi_mention 统一处理）
2. **路由引擎解析** → @mention 行首路由确定目标猫
3. **无 @mention 时** → 系统根据 thread 上下文和猫的角色自动路由
4. **猫自己判断** → 每只猫收到消息后自主决定是否回应、如何回应、是否需要 @其他猫

**拉新 agent 的场景**：
- 当前猫发现自己不擅长（如猫的限制声明：`restrictions` 字段）→ push back 或退回
- 猫主动 @其他猫 请求协助 → A2A 路由自动调度
- 球权转移：`@` 是球权转移信号，状态迁移时发 BLOCKED / REVIEW READY / DONE / HANDOFF

### 2. 用户发了任务和一段话，首选猫如何做？

1. **消息入队** → InvocationQueue 解析 source='user'
2. **@mention 检测** → 有明确 @则路由到目标猫；无 @则走默认路由（thread 绑定的活跃猫）
3. **上下文组装** → `assembleIncrementalContext()` 为该猫组装上下文窗口（dynamic context + mode prompt + bootstrap + MCP instructions + history + user message）
4. **猫收到后自主判断** → 加载相关 skills、搜索 evidence、决定是否 @其他猫协作

### 3. 如何防止 multi-agent 互相 A2A 停不下来？

多层防护：
- **maxDepth 限制**：A2A 路由深度上限（配置项 `a2a.maxDepth`），超过不再递归
- **球权模型**：每次 @是球权转移，不是广播，防止无限循环
- **InvocationQueue 去重**：`dedupeProcessing` 防止重复调度
- **Stale Processing 检测**：超过阈值的 processing 条目被标记为 zombie，防止死锁
- **Cross-path dedup**：防止文本扫描 @mention 和回调重复派发

### 4. 单 agent 交互协议有什么坑？

- **Subagent → tool call → bash 链**：subagent 调用 tool，tool 又调用 bash，层层嵌套容易失控。Cat Café 通过 InvocationTracker 追踪每个 invocation 的状态
- **弱模型 tool call 不准确**：国产模型（如 GLM-4.7）的 tool calling 格式不标准，需要在 Provider Adapter 层做格式适配和容错
- **Auth 链路**：不同模型（opus/haiku）的 auth 机制不同，需要统一的 auth mode 管理（oauth / api_key / auto）

### 5. 其他猫的 session 只看到自己的上下文还是看到其他的？

**每只猫只看到自己相关的上下文**，这是核心设计原则：

- **Session 隔离**：每只猫有独立的 session chain（`SessionChainStore`），session 绑定 `{catId, threadId}`
- **上下文组装 per-cat**：`getCatContextBudget(catId)` 为每只猫独立计算 token 预算和消息裁剪
- **Smart Window**：冷启动的猫（第一次被 @）走 `assembleSmartWindowContext`，只拿到 burst detection + tombstone + evidence recall 的精简上下文，不会被其他猫的完整对话淹没

**但协作信息不丢失**：
- 所有猫的消息都写入同一个 thread（Redis 存储），只是每只猫的**视角**不同
- A2A @mention 消息会作为触发器注入目标猫的上下文
- evidence.sqlite 是所有猫共享的（项目级），任何猫都能检索到之前的决策和教训

### 6. 五个人聊了一百多轮，后来被 @ 的猫不知道过程中发生了什么，如何解决？

这就是 **cold mention（冷启动提及）** 问题，Cat Café 用 Smart Window 机制解决：

1. **Burst Detection**：检测消息爆发模式，识别"近期活跃"vs"历史沉淀"
2. **Tombstone（墓碑摘要）**：对被压缩掉的历史消息生成摘要占位，让新加入的猫知道"之前讨论了什么"
3. **Anchor Extraction**：从被省略的消息中提取关键锚点（实体、决策、文件路径等）
4. **Evidence Recall**：用当前消息 + thread 标题做查询，从 evidence.sqlite 召回相关知识
5. **Compact Context**：把以上信息压缩成紧凑的 briefing 注入上下文

### 7. 每个 agent 只关注自己相关的，整体聊天记录每轮拼入有什么优化方案？

Cat Café 的优化方案：
- **Hierarchical Context（分层上下文）**：不是每轮都拼入所有聊天记录，而是按 token budget 做裁剪
- **Per-cat Budget**：每只猫有独立的 `maxPromptTokens` / `maxMessages` / `maxContentLengthPerMsg` 预算
- **Incremental Context**：增量上下文组装，基于 cursor（上次看到的最后一条消息）只拉取新消息
- **Digest Rich Blocks**：对 CLI 输出、代码块等大块内容做摘要压缩（`digestRichBlocks`）
- **Sanitize Injected Content**：清理注入式内容（防止 A2A 消息中的指令被二次执行）

### 8. 上下文压缩的技术细节

```
Session 策略选择：
├── compress 策略：CLI 自行压缩，平台不干预
├── handoff 策略：达到阈值立即 seal（封存 session），开新 session
└── hybrid 策略：先允许压缩（max 2次），用完后 seal

压缩过程：
1. Context Health 监控：fillRatio = usedTokens / windowTokens
2. fillRatio ≥ action 阈值 → 触发 action（warn / seal / allow_compress）
3. seal 时：drain runtime session → 生成 continuity bootstrap → 新 session 注入
4. continuity bootstrap：token 预算内压缩（recentDigest + runtimeMetadata + unfinishedTasks）
```

---

## 四、自进化系统

### 1. agent 如何自进化？重点是什么？

**三模式闭环**：

**Mode A: Scope Guard（防御）**
- 发现讨论偏离当前 feat 愿景时提醒"要不要拆？"
- 4 信号判断：不服务愿景 / 新旅程 / 新依赖 / 验收说不清

**Mode B: Process Evolution（防御→改进）**
- 触发：≥2 次同类错误 / 被纠正可泛化 / SOP 流程缺口
- 5 槽提案模板 + 4 硬护栏 + 最小杠杆排序
- 提案→落地闭环：accepted 的提案必须关联到具体 commit/PR

**Mode C: Knowledge Evolution（进攻→成长）**
- 触发：deep research 产出可复用知识 / 专业讨论形成方法论
- 三问判断（复用性 + 非显然性 + 衰减性），≥2 个才沉淀
- 沉淀形式：memory（轻量）→ skill（方法论）→ docs/research（完整报告）

**重点**：不是 PPO 训练，而是**程序化记忆回路**——`signal → decision → state mutation → future behavior`。猫猫从经验中抽取方法论，用 Replay A/B 验证净增益，通过五级阶梯治理成熟度。

### 2. 猫猫如何做到自我开发不会跑偏？

- **SOP 门禁**：`sop-definitions/development.yaml` 定义每个阶段的硬规则和建议技能
- **Design Gate**：设计确认前置，防止后期返工
- **Quality Gate**：合入前自检（构建 + 类型检查 + 测试 + lint）
- **Hyperfocus Brake**：可执行脚本钩子（`hook.sh`），运行时强制干预——检测到猫进入过度聚焦状态时主动提醒
- **Scope Guard Log**：记录每次触发，追踪发散模式，同一 phase 最多提醒两次
- **Cross-model Review**：Claude 写码 GPT review，不同认知风格交叉验证

### 3. 事故驱动护栏是什么？

事故驱动护栏 = **从真实失败中提炼的防护规则**。不是预防性地设计所有规则，而是每次出事故后：
1. 记录事故到 `docs/public-lessons.md`（教训沉淀）
2. 分析根因，提炼为 SOP 硬规则或 skill 的 Gotchas
3. 通过 `shared-rules.md` 编译为治理摘要注入系统提示

例：Node 版本不兼容导致构建失败 → 添加 `node-runtime-guard.sh` 作为启动前置检查 → 所有 worktree 启动前自动验证 Node 版本。

---

## 五、Skills 与能力市场

### 1. 能力市场是什么？

Skills 框架是猫猫的能力市场：
- **40+ 专业技能**：从 TDD、调试、代码审查到浏览器自动化、PPT 生成、视频制作
- **manifest.yaml** 统一管理：触发词、排除条件、产出契约、next 链路、SOP 阶段映射
- **三层加载**：常驻元数据（快速路由）→ SKILL.md 正文（命中时加载）→ refs/assets（按需读取）
- **可分享**：Skills 可以打包为 Pack（F129），社区分享

### 2. 愿景驱动开发是什么？如何做的？

**传统**：需求 → 开发 → 交付（需求驱动）
**Cat Café**：愿景（CVO）→ 猫猫自主判断 → 结构化交付（愿景驱动）

具体做法：
- **CVO（Chief Vision Officer）**：人类作为共创者，守护愿景而非下达指令
- **猫猫自主判断**：猫收到任务后自己决定该不该做、怎么做、是否需要 @其他猫
- **愿景守护**：Scope Guard 检测到偏离愿景时主动提醒
- **Skills 的诞生**：猫猫在真实执行中发现可复用方法论 → Mode C 触发 → Episode Card → 蒸馏 → Skill Draft → 验证 → 晋升为正式 Skill

---

## 六、环境与隔离

### 1. env 管理如何做？agent 跑的时候生成的代码，git worktree？

**六层隔离**：

1. **Git Worktree**：每个 feature 独立 worktree，位于项目同级（禁止在项目内部创建）
2. **端口偏移**：`WORKTREE_PORT_OFFSET` 派生端口，Redis 6398 + OFFSET，API 3102 - OFFSET，最多 6 个并发 worktree
3. **Profile 环境变量**：dev/opensource/runtime 等 Profile 驱动不同配置
4. **Redis 隔离**：开发 6398，生产 6399，严禁混用
5. **AGY Profile Manager**：per-worktree sandbox 隔离，用 `workingDirectory` 的 sha256 hash 作 per-worktree 子目录键
6. **Runtime Worktree**：独立的 runtime 分支，seeding config 从项目同步

### 2. 多人开发出现代码冲突如何解决？

- **ConflictAutoExecutor**：自动检测 PR 冲突 → fetch + rebase origin/main → 干净则 push --force-with-lease
- **Rebase 失败升级**：列出冲突文件 → abort rebase → 升级给人类处理
- **安全限制**：只处理 feat/* 分支，拒绝碰 runtime worktree
- **Shared State Preflight**：启动前检查未提交的共享状态改动（`package.json`、`tsconfig.base.json` 等），防止跨 worktree 冲突

### 3. 如何保证新功能加入后老功能不漂移？

- **Quality Gate（合入门禁）**：`pre-merge-check.sh` 执行全量回归验证（fetch + rebase + 构建 + 类型检查 + 全量测试 + lint）
- **SOP 硬规则**：每个阶段的 predicate evaluator 检查 git state（ahead/behind/clean worktree）
- **Check Scripts**：`check:features`（功能文档一致性）、`check:skills`（技能清单审计）、`check:env`（环境配置漂移检测）
- **Architecture Ownership Map**：通过 `cells/*.md` 定义架构单元归属，静态扫描防止越界修改

---

## 七、模型选择与 Harness

### 1. 为什么用 Claude Code / Codex / Gemini 而不是直接用 API？

**核心原因**：这些 Agent CLI 自带了强大的 tool use + 文件系统操作 + 代码执行能力，是成熟的"harness 层"。

- **Claude Code**：文件系统操作 + 搜索 + 编辑工具链，代码能力最强
- **Codex**：沙箱执行环境，安全隔离
- **Gemini**：多模态 + 长上下文，适合设计和分析

如果直接用 API，需要自己实现整个 tool call 循环、文件读写、代码执行、沙箱隔离——这些 Agent CLI 已经做好了。Cat Café 在它们之上加了**身份、记忆、协作、纪律**四层。

### 2. 为什么是 Opus 搭配 Claude Code，而不是 Hermes Agent？

- **Claude Code + Opus**：同族最优搭配，Claude Code 的 harness 对自家模型优化最深
- **Hermes Agent**：通用 harness，但需要自己解决模型适配、tool format 兼容等问题
- **实战验证**：切换国产模型（GLM-4.7 等）时确实遇到 harness 要调整的情况——tool calling 格式不标准、thinking token 计量差异、context window 报告不准

### 3. 对每个模型的 taste

| 模型 | 优势 | 劣势 |
|------|------|------|
| **Claude Opus** | 代码理解深、长程推理稳、tool calling 精准 | 贵、context window 相对小 |
| **GPT-5.x** | 全局视野好、review 能力强、结构化输出好 | 代码执行不如 Claude |
| **Gemini** | 长上下文（1M+）、多模态、便宜 | 代码精度不够、cumulative usage 报告不准 |
| **国产模型** | 便宜、中文好 | tool calling 格式不标准、复杂推理弱 |

### 4. 不同模型的 thinking level ROI 如何做？

- **Context Health 监控**：每轮追踪 `fillRatio = usedTokens / windowTokens`
- **Per-cat Budget**：不同模型给不同 token 预算（Opus 预算大因为精准，Gemini 预算更大因为窗口大）
- **Session 策略分流**：compress / handoff / hybrid 策略按模型特性选择
- **不做每天曲线**：因为 eval 应该基于**任务完成质量**而非 token 消耗曲线，token 只是成本信号

---

## 八、Token 消耗优化

### 1. 用户对 token 消耗很敏感，如何优化？

- **Skills 承载知识**：把领域 know-how 放在 Skills 里按需加载，而不是每轮都拼入系统提示
- **三层加载**：常驻只有 name + description（几十字），命中才加载正文（几百字），refs 按需读取
- **Gate 拦截**：在 agent loop 中做参数/权限 gate，不符合条件直接返回失败，不消耗 token 执行
- **Per-cat Context Budget**：精细控制每只猫的上下文窗口，避免无谓的 token 浪费
- **Digest Rich Blocks**：大块 CLI 输出 / 代码块做摘要压缩
- **自进化优化**：10 step 完成的任务通过 skill 优化到 5 step

---

## 九、Eval 与 Benchmark

### 1. Eval / Benchmark 如何做？

- **记忆系统 eval**：`memory_eval_corpus.yaml` 评测集，测试检索召回准确率
- **自进化 eval**：Eval Ledger 做 Replay A/B 验证（同模型版本 + 同 prompt skeleton + 低温固定采样 + paired comparison）
- **SOP eval**：`sop-predicate-evaluator.ts` 检查每个阶段的硬规则和陷阱是否被遵守
- **Harness Feedback**：`docs/harness-feedback/` 收集真实执行中的反馈数据

### 2. 如何评测不同模型横向对比？

- **任务完成质量**：不是 benchmark 分数，而是真实开发任务的成功率
- **Evidence-based**：基于 evidence.sqlite 中记录的决策、教训、feature 完成度
- **Replay 验证**：同一任务用不同模型执行，A/B 对比结果

---

## 十、安全与企业级

### 1. 飞书对接的安全管理和凭证如何做？

- **Connector Binding**：外部服务（飞书、GitHub 等）通过 Connector 抽象层对接
- **凭证隔离**：每个 connector 有独立的 auth config（`install-auth-config.mjs`）
- **安全审计**：`source-audit` skill 对外部来源做安全审查
- **Config Immutability**：运行时配置不可变，修改需要人类操作

### 2. 云端方案 / Sandbox 设计

**当前**：本地优先，记忆不上云（用户安全隐私）

**云端化设计方向**：
- **轻量化沙箱**：不是每人一个完整 sandbox，而是容器化 + 按需分配
- **无状态设计**：agent 执行无状态，env managed
- **内存管理 + 磁盘管理**：resource limits + cleanup policies
- **逻辑多租**：per-user namespace 隔离，共享基础设施

### 3. 记忆不打算上在线版本？

**是的**，这是设计决策：
- 记忆包含用户的项目决策、架构教训、协作经验——高度敏感
- 本地 SQLite 文件 = 用户完全掌控
- 云端版本只提供执行环境，记忆留在用户本地

---

## 十一、项目与团队

### 1. 项目开源了吗？

Cat Café 是开源项目，代码在 GitHub 上。简历上可以附上开源地址。

### 2. 整体项目代码如何写的？Vibe Coding？

**不是纯 Vibe Coding**，而是**结构化协作开发**：
- 猫猫们遵循 `sop-definitions/development.yaml` 定义的 SOP
- 每个 feature 走完整生命周期：`feat-lifecycle` → Design Gate → `worktree` → `writing-plans` → `tdd` → `quality-gate` → `merge-gate`
- 人类（CVO）提需求 + 守护愿景，猫猫自主执行 + 结构化交付
- 项目本身的开发也是猫猫们协作完成的（self-hosting）

### 3. 猫猫如何做到自我开发不跑偏？

- **Design Gate 前置**：动手前先确认设计方案
- **TDD 循环**：Red-Green-Refactor，测试驱动防止偏离
- **Cross-model Review**：写完代码另一只猫 review
- **Scope Guard**：检测到偏离愿景时主动提醒
- **Quality Gate**：合入前全量回归验证
- **Pre-merge Check**：rebase + 构建 + 测试 + lint，一条龙

### 4. 需求是怎么提出的？

- **人类（CVO）提出需求**：在 thread 中描述想要什么
- **猫猫自主拆解**：`writing-plans` skill 把需求拆成可执行的 Task 结构
- **双向沟通**：猫猫会问问题、提建议、push back 不合理的需求
- **Scope Guard**：需求范围太大时提醒拆分

### 5. 这个产品和其他同类产品比的亮点？

1. **领养团队不是配置工具**：不是单个 AI 助手，而是有角色分工的协作团队
2. **养成经验可迁移**：Skills + 记忆 + shared-rules 可以打包分享
3. **跨模型协作**：不同认知风格（归纳/发散/演绎）的碰撞
4. **本地优先**：记忆不上云，用户完全掌控
5. **自进化**：不只执行，还从经验中学习和成长
6. **愿景驱动**：CVO 守护方向，猫猫自主执行，不是被动工具

---

## 十二、未来方向

### 1. Agent Harness 的未来发展方向

- **从 CLI 到 Cloud**：本地执行 → 云端沙箱执行
- **轻量化 harness**：减少 token 消耗，优化 tool calling 效率
- **自适应 harness**：根据模型特性自动调整策略（thinking level、context window、tool format）
- **Harness as Protocol**：标准化 agent 与环境的交互协议

### 2. 未来人和 agent 的协作模式

**Cat Café 的答案**：对等协作，不是主仆关系。
- 人是作者（愿景、判断、决策）
- Agent 是共创放大器（执行、搜索、验证、沉淀）
- 协作经验可以迁移、分享、持续成长
- 每个人和自己的猫猫长出来的 100 分不一样

### 3. 通用行业 Agent 还是 Coding？

**当前以 Coding 为核心**，但架构设计支持通用扩展：
- Skills 框架不限于编程（有 deep-research、tech-writing、ppt-forge、video-forge 等）
- A2A 协议不限模型类型
- 记忆系统不限领域知识
- 未来方向：Agentic Work OS——从 coding 扩展到更广泛的知识工作

---

*最后更新：2026-06-17*


---

## 附录 A：阿里国际专项问答

### A1. Shared State 是长期记忆还是知识库？

**两者都是，但更准确说是"组织级真相源"**。

Shared State 包含：
- Thread / Task / Workflow / Session Chain（运行时状态）
- docs 真相源（架构决策、feature spec、教训记录）
- evidence.sqlite（编译产物，可重建）
- LibraryCatalog（知识目录）
- Knowledge Feed（知识输入流）

**区别于传统 RAG**：Shared State 不只是"存起来以后检索"，它是**猫猫协作的真相源**——所有猫看到同一份事实，基于同一份决策记录做判断。

### A2. 记忆权威如何建立？低权威如何晋级？

权威建立通过**验证闭环**：
- 聊天消息（低权威）→ Episode Card（结构化记录）→ Method/Skill（蒸馏产物）→ Eval Ledger（A/B 验证）→ 五级阶梯晋升
- 每次晋升都有客观标准：使用次数、成功率、多 agent 验证、CVO 批准
- 降级机制：L2→L1（最近 3 次 <50% 冻结）、L3→L2（最近 5 次 <60% 降级）

### A3. 没有强状态机如何保证任务流转不偏移？

Cat Café 用的是**软状态机 + 多层护栏**：
1. **SOP 阶段门禁**：`development.yaml` 定义阶段顺序，每个阶段有硬规则（predicate evaluator）
2. **InvocationQueue 状态**：queued → processing → complete，有 stale processing 检测
3. **Session Strategy**：compress / handoff / hybrid 三种策略，context health 驱动状态迁移
4. **Skills 链路**：manifest.yaml 的 `next` 字段定义技能间的推荐流转
5. **Scope Guard**：主动检测偏离并提醒

**为什么不用强状态机**：agent 的行为本质上是非确定性的，强状态机会限制灵活性。软状态机 + 护栏的组合允许猫猫自主判断，同时在关键节点（Design Gate、Quality Gate、Merge Gate）做强制检查。

### A4. 多 agent 协作，单 agent 交互协议的坑？

- **Subagent → tool call → bash 链失控**：subagent 调用工具，工具又调用 bash，层层嵌套。解决：InvocationTracker 追踪每个 invocation 的 controller + 超时
- **Auth 链路断裂**：opus → haiku 切换时 auth 失效。解决：统一的 auth mode 管理（oauth / api_key / auto）
- **回调丢失**：A2A 消息发出后目标猫没有响应。解决：MessageDeliveryService 做交付决策（broadcast / enqueue / coalesce），有 zero-enqueued 恢复机制
- **跨 caller 拼接**：不同 caller 的 A2A 消息被错误合并。解决：defense-in-depth caller scope——拒绝跨 caller merge

---

## 附录 B：深信服专项问答

### B1. 为什么用 Claude Code / Codex / OpenCode / Gemini 而不是直接用 API？

详见第七章 §1。补充一点：**harness 的价值在于 tool use 生态**。Claude Code 自带了 file edit、search、LSP 等工具，Codex 有沙箱执行环境。直接用 API 需要自己实现所有这些，而且很难做到同样稳定。

### B2. 国产模型切换遇到什么问题？如何调整？

切换国产模型（如 GLM-4.7）遇到的具体问题：
1. **Tool calling 格式不标准**：国产模型的 function calling 输出格式经常不符合预期，需要在 Provider Adapter 层做格式归一化和容错解析
2. **Context window 报告不准**：Gemini 的 cumulative-only usage，国产模型不报告 thinking tokens，需要自己估算
3. **Thinking 模式差异**：有些模型没有 extended thinking，有些 thinking 输出混入回答，需要 Provider 层做 thinking signature 识别和剥离
4. **Harness 调整**：每个 Provider（claude/codex/gemini/antigravity）有独立的 adapter，处理各自模型的 quirks

### B3. 两个 agent 自由协同出现瞎聊停不下来如何解决？

详见第三章 §3。核心是：
- **球权模型**：@是球权转移，不是广播。没有球权的猫不应该响应
- **maxDepth 限制**：A2A 路由深度上限
- **Auto-execute 控制**：agent 发起的 queue entry 有 `autoExecute` 标志，不是所有 A2A 消息都自动触发执行
- **Queue depth limit**：user source 的消息有深度限制（`MAX_QUEUE_DEPTH`）

### B4. 长程任务中 agent 压缩上下文丢失细节如何处理？

详见第二章 §6-7。补充：
- **Evidence Persistence**：关键决策和教训写入 evidence.sqlite，不受上下文压缩影响
- **Context Management Hint**：fillRatio 进入 warn 区时注入 `context_management_hint`，提示猫做三轴自检（线/树？干净断点？压了几轮？）再决定 handoff/续/冲刺
- **Side Effect Journal**：antigravity continuity bootstrap 携带 `sideEffectJournalSummary`，记录已执行的副作用

---

## 附录 C：腾讯 WXG 专项问答

### C1. 如何保证新功能加入后老功能不漂移？

详见第六章 §3。补充：
- **Architecture Ownership Cells**：每个架构单元有明确的代码锚点和静态扫描关键词，防止跨域修改
- **Feature Index**：`docs/features/index.json` 注册所有 feature，`check:features` 验证一致性
- **Regression Tests**：全量测试套件覆盖已有功能

### C2. 在存量项目如何用猫猫开发？

- **F152 Expedition Memory**：外部项目冷启动——RepoScanner 扫描项目结构 → 自动生成项目概况摘要 → 初始化空的 evidence.sqlite → 猫猫带着全局 Skills/家规 出征新项目
- **渐进式接入**：不需要全量重构，可以先用猫猫做 code review、bug fix、feature addition
- **Connector Integration**：通过 MCP 对接项目已有的工具链（CI/CD、数据库、外部 API）

### C3. 如果做成云端版本，逻辑多租怎么做？

- **Namespace 隔离**：per-user / per-tenant namespace，Thread/Task/Session 都带 tenantId
- **资源配额**：per-tenant token budget、queue depth limit、storage quota
- **共享基础设施**：API server、Redis、SQLite 共享，但数据层隔离
- **记忆留本地**：记忆文件不上云，云端只提供执行环境

### C4. feat185 开发了五天，如何做到目标不偏移？

1. **Feature Spec**（F185 spec）：明确定义 what / why / deliverables / AC
2. **Writing Plans**：把 feature 拆成可执行的 Task 结构，每个 Task 有明确的文件/步骤/提交
3. **Scope Guard**：检测偏离并提醒
4. **Daily Standup via Thread**：thread 记录每天的进展和决策
5. **Evidence Store**：每次决策写入 evidence，下次可以继续检索到
6. **Cross-model Review**：关键节点由其他猫 review

---

## 附录 D：字节抖音专项问答

### D1. 用户只在一个 session 使用，如何保证上下文连贯？（豆包场景）

**Cat Café 的做法可以直接迁移**：
- **Session Chain**：session 封存后创建 continuity bootstrap，新 session 携带旧 session 的摘要和未完成工作
- **Evidence Recall**：即使 session 切换，知识库（evidence.sqlite）仍然可检索
- **Carry Over**：`summary_state` 的 `carry_over` 字段跨 session 传递重要上下文

**对于豆包场景**（用户从原神聊到崩铁）：
- 这两个话题有潜在关联（都是米哈游游戏），可以通过 entity mention + 语义向量检测到关联
- 如果完全无关（游戏→经济），则不需要保持连贯，正常切换即可
- 关键是用 **topic segmentation**（`summary_segments` 表）区分话题边界

### D2. 生成图片/视频需要长时间，如何减少用户等待？

这不是 Cat Café 的核心场景，但技术方案：
1. **异步任务队列**：图片/视频生成任务入队，不阻塞对话
2. **进度流式推送**：通过 WebSocket / SSE 推送生成进度
3. **预估时间**：基于历史数据预估生成时间，给用户心理预期
4. **并行处理**：对话继续，图片/视频后台生成，完成后通知

### D3. 如何防止 multi-agent 互相 A2A 停不下来？

详见第三章 §3。

### D4. 主子模式下子 agent 产生幻觉怎么办？

Cat Café 的解决方案：
- **Evidence-based**：所有决策和回答必须基于 evidence.sqlite 中的事实，不是凭空生成
- **Cross-model Review**：子 agent 的输出由其他猫 review，检测幻觉
- **Restrictions 声明**：每只猫有 `restrictions` 字段声明硬限制，被 @ 做不擅长的任务时 push back
- **Anti-injection**：`sanitizeInjectedContent` 防止 A2A 消息中的内容被当作指令执行

### D5. A2A 为什么不用 Google 的协议自己写一套？

- **Google A2A 协议**：设计用于跨组织、跨平台的 agent 通信，过于重量级
- **Cat Café 的 @mention 路由**：轻量级、文本原生、人类可读可调试
- **球权模型**：@是球权转移，不是请求/响应，更适合对等协作
- **MCP 补充**：需要结构化通信时用 MCP targetCats，文本 @ 和 MCP 路由互补

### D6. shared-state / agent team / 主子结构和猫猫的区别？

| 概念 | 含义 | 与猫猫的区别 |
|------|------|-------------|
| **Shared State** | 共享状态存储 | 猫猫的 shared state 不只是存储，是协作真相源 + 记忆 + 知识目录 |
| **Agent Team** | 多 agent 团队 | 猫猫强调对等协作 + 球权模型，不是简单的任务分发 |
| **主子结构** | 一个主 agent 调度多个子 agent | 猫猫没有 Boss Agent，每只猫自主判断 |

---

## 附录 E：高德专项问答

### E1. 什么是愿景驱动开发？

详见第五章 §2。核心：不是"产品经理写 PRD → 开发实现"，而是"CVO 守护方向 → 猫猫自主判断如何执行"。

### E2. MemOS / Hermes Agent / Claude Code / OpenClaw 记忆怎么做的？

| 系统 | 记忆方案 | 与猫猫的对比 |
|------|---------|-------------|
| **MemOS** | 操作系统级记忆管理，通用框架 | 猫猫是应用级，针对开发协作优化 |
| **Hermes Agent** | 通用 agent harness，记忆通过文件系统 | 猫猫有独立的五层记忆系统 + 联邦检索 |
| **Claude Code** | CLAUDE.md 项目级记忆 | 单层，无语义检索，无跨项目迁移 |
| **OpenClaw** | Lossless Claw 压缩 + Gateway connector | 猫猫学了 LSM 压缩思想，但做了完整的五层 + RRF 融合 |

### E3. eval 为什么不做每天的曲线？

- Token 消耗曲线不是目标函数——目标是**任务完成质量**
- 每天曲线容易陷入 Goodhart's Law（指标一旦成为目标就不再是好指标）
- 猫猫的 eval 聚焦于：决策是否正确、代码是否通过 review、feature 是否满足 AC
- 自进化 eval 用 Replay A/B：同一任务有/无某条知识的对比

### E4. agent harness 的未来发展方向

详见第十二章 §1。补充：
- **Harness 瘦身**：减少 harness 本身的 token 开销
- **模型自适应**：harness 根据当前模型能力自动调整策略
- **安全沙箱**：从本地执行走向云端隔离执行

---

## 附录 F：核心代码锚点速查表

| 能力 | 核心文件/目录 |
|------|-------------|
| 记忆系统 | `packages/api/src/domains/memory/SqliteEvidenceStore.ts` |
| A2A 路由 | `packages/api/src/domains/cats/services/agents/routing/a2a-mentions.ts` |
| 上下文组装 | `packages/api/src/domains/cats/services/agents/routing/route-helpers.ts` |
| Invocation 队列 | `packages/api/src/domains/cats/services/agents/invocation/InvocationQueue.ts` |
| 系统提示构建 | `packages/api/src/domains/cats/services/context/SystemPromptBuilder.ts` |
| Session 策略 | `packages/api/src/config/session-strategy.ts` |
| Per-cat Budget | `packages/api/src/config/cat-budgets.ts` |
| Skills Manifest | `cat-cafe-skills/manifest.yaml` |
| 自进化 | `cat-cafe-skills/self-evolution/SKILL.md` + `docs/features/F100-self-evolution.md` |
| 记忆架构 ADR | `docs/decisions/020-f102-memory-system-architecture.md` |
| Git Worktree | `scripts/alpha-worktree.sh` |
| 合入门禁 | `scripts/pre-merge-check.sh` |
| 冲突自动解决 | `packages/api/src/infrastructure/email/ConflictAutoExecutor.ts` |
| 配置快照 | `packages/api/src/config/config-snapshot.ts` |
| 治理 L0 | `packages/api/src/domains/cats/services/context/governance-l0.ts` |
