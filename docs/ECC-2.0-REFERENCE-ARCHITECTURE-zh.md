# ECC 2.0 参考架构 (ECC 2.0 Reference Architecture)

当前执行镜像：
[`ECC-2.0-GA-ROADMAP.md`](ECC-2.0-GA-ROADMAP.md)。

本文档将 2026 年 5 月的参考扫描转化为具体的 ECC 待办事项形态。它不是第二份策略备忘录：以下每一个参考压力都应落地为适配器、检查、可观测信号、安全策略、PR 审查面或发布就绪门控。

## 参考基线 (Reference Baseline)

快照日期：2026-05-12。

| 参考项目 | 对 ECC 2.0 的主要压力 | 具体的 ECC 差异 |
| --- | --- | --- |
| [`stablyai/orca`](https://github.com/stablyai/orca) | 基于工作区树（worktree）的原生多 Agent IDE，支持终端、源码管理、GitHub 集成、SSH、通知、设计/浏览器模式、账户切换以及按工作区树隔离的上下文。 | 将工作区树生命周期、审查状态、通知状态和账户/提供者身份视为一等适配器信号。 |
| [`superset-sh/superset`](https://github.com/superset-sh/superset) | 桌面 AI Agent 工作区，支持并行执行、工作区树隔离、差异审查、工作区预设以及广泛的 CLI Agent 兼容性。 | 添加工作区预设分类法，并使 ECC2 会话/工作区树状态具备足够的可导出性，以供外部编辑器消费。 |
| [`standardagents/dmux`](https://github.com/standardagents/dmux) | Tmux/工作区树编排、生命周期钩子、多选 Agent 控制、智能合并、文件浏览器、通知和清理。 | 补充 harness 矩阵中的生命周期钩子覆盖范围，并定义合并/冲突队列事件。 |
| [`aidenybai/ghast`](https://github.com/aidenybai/ghast) | 原生 macOS 终端多路复用器，支持按 cwd 分组的工作区、面板、标签页、拖放、搜索和通知。 | 保留终端原生人体工学体验，同时增加 cwd/会话分组以及可搜索的交接/会话记录。 |
| [`jarrodwatts/claude-hud`](https://github.com/jarrodwatts/claude-hud) | 始终可见的 Claude Code 状态栏，显示上下文、工具、Agent、待办事项以及基于转录的活动记录。 | 规范 ECC HUD/状态载荷，涵盖上下文、成本、工具调用、活跃 Agent、待办事项、队列状态、检查和风险。 |
| [`stanford-iris-lab/meta-harness`](https://github.com/stanford-iris-lab/meta-harness) | 自动搜索特定任务的 harness 设计：应存储、检索和展示什么内容。 | 将 ECC 改进循环拆分为场景规格、提议者追踪、验证者结果和已提升的 playbook。 |
| [`greyhaven-ai/autocontext`](https://github.com/greyhaven-ai/autocontext) | 使用追踪记录、报告、工件、数据集、playbook 和角色分离的评估者进行递归 harness 改进。 | 在修改已安装的 harness 资产之前，先存储可复用的追踪记录和 playbook。 |
| [`NousResearch/hermes-agent`](https://github.com/NousResearch/hermes-agent) | 自改进操作 Shell，支持记忆、技能、调度器、网关、子 Agent、终端后端和迁移工具。 | 保持 ECC 在本地、SSH、容器和托管终端后端之间的可移植性，同时不隐藏底层命令。 |
| [`anthropics/claude-code`](https://github.com/anthropics/claude-code), [`sst/opencode`](https://github.com/sst/opencode), Zed, Codex, Cursor, Gemini | 不同的 Agent harness 暴露不同的钩子、插件接口、会话存储、配置文件和审查循环。 | 维护一份公开的适配器合规性矩阵，而不是将某个 harness 视为规范用户体验。 |
| 本地 Claude Code 源码审查 | 会话、工具、权限、钩子、远程、分析、任务和上下文建议等接口比公开的 CLI UX 所暗示的更加结构化。 | 围绕会话消息、权限请求、工具进度、上下文压力和摘要状态来建模状态和风险事件。 |

## 架构形态 (Architecture Shape)

ECC 2.0 应成为一个 harness 操作系统，而不仅仅是一个命令、Agent 和技能的目录。

```text
┌──────────────────────────────────────────────────────────────┐
│ 操作者表面 (Operator Surface)                                │
│ CLI、插件、TUI、HUD/状态栏、发布门控、PR 检查                │
├──────────────────────────────────────────────────────────────┤
│ Harness 适配器层 (Harness Adapter Layer)                     │
│ Claude Code、Codex、OpenCode、Cursor、Gemini、Zed、dmux、   │
│ Orca、Superset、Ghast、纯终端                                │
├──────────────────────────────────────────────────────────────┤
│ 工作区树、会话和队列运行时 (Worktree, Session, And Queue Runtime) │
│ 工作区树、面板、会话、待办事项、检查、合并/冲突              │
│ 队列、通知状态、所有权、交接导出                              │
├──────────────────────────────────────────────────────────────┤
│ 可观测性和评估循环 (Observability And Evaluation Loop)       │
│ JSONL 追踪记录、状态快照、风险分类账、harness 审计、         │
│ 场景规格、验证者、已提升的 playbook、RAG 数据集              │
├──────────────────────────────────────────────────────────────┤
│ 安全和商业平台 (Security And Commercial Platform)            │
│ AgentShield 策略/SARIF、ECC Tools 检查、计费、               │
│ Linear/GitHub 同步、企业报告                                 │
└──────────────────────────────────────────────────────────────┘
```

## 参考-待办映射 (Reference-To-Backlog Map)

### 工作区树和会话编排 (Worktree And Session Orchestration)

借鉴自 Orca、Superset、dmux 和 Ghast：

- 工作区树生命周期事件：创建、恢复、暂停、停止、差异对比、审查、PR、合并就绪、冲突、过时、关闭、抢救。
- 按仓库、分支、cwd、任务、所有者和 harness 进行会话分组。
- 工作区预设：发布通道、PR 分类通道、文档通道、安全通道和测试编写通道。
- 通知：CI 阻塞、脏工作区树、合并冲突、过时审查和已完成自治运行。
- 审查循环：能够注释差异和 PR，同时不剥夺维护者的所有权。

仓库工作：

- `everything-claude-code`：扩展适配器合规性矩阵和公开评分卡入口。
- `ecc2`：在添加托管遥测之前，通过稳定的本地负载暴露会话/工作区树状态。
- `ECC-Tools`：消费相同的生命周期事件，用于 PR 检查、问题路由和 Linear 同步。

验证：

- `npm run harness:audit -- --format json`
- `npm run observability:ready`
- 针对适配器矩阵从文档迁移到数据后的目标测试

### HUD、状态和可观测性 (HUD, Status, And Observability)

借鉴自 Claude HUD 和 Claude Code 源码审查：

- 上下文压力：使用情况、压缩风险、大结果警告和摘要状态。
- 工具活动：当前活跃工具、最近使用的工具、持续时间、风险操作和权限请求。
- Agent 活动：活跃的子 Agent、委派任务、分支/工作区树和等待状态。
- 队列活动：开放的 PR/问题、CI 状态、过时/冲突批次、审查状态和已关闭-过时抢救积压。
- 成本/风险：令牌成本估算、破坏性操作风险、钩子/MCP 风险和安全扫描状态。

仓库工作：

- 保持 `docs/architecture/observability-readiness.md` 作为面向操作者的就绪门控。
- 定义一个版本化的 HUD/状态 JSON 契约，使 ECC2 和 ECC Tools 都能消费。
- 在构建可视化 UI 之前，将 `loop-status`、`session-inspect`、harness 审计和风险分类账的示例导出添加到 fixture 目录中。

验证：

- `npm run observability:ready`
- 每个状态载荷的 fixture 验证
- 跨平台冒烟测试（针对读取会话历史的命令）

### 自改进 Harness 循环 (Self-Improving Harness Loop)

借鉴自 Meta-Harness、Autocontext 和 Hermes Agent：

- 将循环分为观察、提议、验证、提升和回滚。
- 每个提议的改进都以追踪记录加工件的形式存储，而不仅仅是最终变更后的文件。
- 只有在验证者证明某个 playbook 能在不扩大影响范围的前提下改善场景后，才将其提升。
- 使用 RAG/参考集来管理经过验证的 ECC 模式、团队历史、CI 失败、审查结果、harness 配置质量和安全决策。

仓库工作：

- `everything-claude-code`：记录场景规格、验证者契约和 playbook 提升规则。
- `ECC-Tools`：将分析器发现映射到 PR 评论、检查运行和 Linear 任务，同时不淹没工作区。
- `agentshield`：将提示注入和配置风险发现输入回归测试套件。

当前原型：

- `docs/architecture/evaluator-rag-prototype.md` 定义了只读评估者/RAG 工件契约。
- `examples/evaluator-rag-prototype/` 记录了针对过时 PR 抢救的第一个场景规格、追踪记录、报告、候选 playbook 和验证者结果。

验证：

- 只读原型，能够发出追踪记录、报告、候选 playbook 和验证者结果。
- 回归 fixture，证明糟糕的提议会被拒绝。

### AgentShield 企业安全平台 (AgentShield Enterprise Security Platform)

AgentShield 应从实用的扫描器发展为企业级安全平台。

待办事项形态：

- 策略模式：组织基线、规则严重性、所有者、例外、过期时间、证据和审计轨迹。
- SARIF 输出：用于 GitHub 代码扫描。
- 策略包：OSS、团队、企业、受监管、高风险钩子/MCP 和 CI 强制执行。
- 供应链情报：MCP 包、npm/pip 来源证明、CVE、域名抢注和依赖信誉。
- 提示注入语料库和回归基准测试。
- JSON 以及面向高管的 HTML/PDF 报告输出。

验证：

- 模式单元测试
- SARIF fixture 测试
- 策略包黄金测试
- 来自公开问题历史记录的误报回归测试

### ECC Tools 商业和审查平台 (ECC Tools Commercial And Review Platform)

ECC Tools 应成为计费、深度分析、PR 检查和 Linear 进度跟踪的 GitHub 原生层。

待办事项形态：

- 在任何支付公告之前完成原生 GitHub Marketplace 计费审计：套餐、席位、组织/账户映射、订阅状态、超额行为、降级/取消行为及故障模式。
- 深度分析器：范围与 GitGuardian、Dependabot、CodeRabbit 和 Greptile 的有用部分相当，涵盖安全证据、依赖风险、CI/CD 建议、PR 审查行为、配置质量、令牌/成本风险和 harness 漂移。
- RAG/参考集：涵盖经过验证的 ECC 模式、历史 PR 结果、依赖公告、CI 失败、审查决策和团队特定约定。
- Linear 同步：将发现映射到项目状态、里程碑证据和面向所有者的待办问题，同时不耗尽问题限制。

验证：

- 检查运行 fixture 测试
- 计费 webhook 重放测试
- 分析器黄金 PR fixture
- Linear 同步试运行 fixture

### 关闭-过时抢救通道 (Closed-Stale Salvage Lane)

关闭过时 PR 可以保持公开队列的可用性，但不应因为贡献者没有时间变基而丢失有益的工作。

执行规则：

1. 使用清晰的礼貌评论关闭过时、冲突或已废弃的 PR。
2. 将其记录在抢救分类账中，包含源 PR、作者、关闭原因、有用的文件/概念、风险和推荐的维护者操作。
3. 在清理批次完成后，手动检查每个已关闭 PR 的差异。
4. 仅在补丁仍然可以干净应用且不破坏当前架构时才进行精选。否则在新的维护者分支中重新实现有用的想法。
5. 在提交正文或 PR 正文中保留归属信息。
6. 当有用的工作落地时，在原 PR 上评论反馈，链接到维护者 PR 或合并的提交。
7. 将分类账项标记为已落地、已取代、Linear 跟踪或无操作。

所需的安全防护：

- 绝不盲目精选生成的变动、批量本地化或依赖包主版本变更。
- 偏好小的维护者 PR，而非一个巨大的抢救分支。
- 运行与正常代码、文档或目录变更相同的验证门控。
- 即使最终实现被重写，也要保留贡献者的署名。

## 近期实施顺序 (Near-Term Implementation Order)

1. 扩展 harness 适配器矩阵和公开评分卡入口。
2. 在 rc.1 发布前，使用最新的最终提交证据保持发布/名称/插件发布检查清单的时效性。
3. 定义 HUD/状态 JSON 契约和 fixture 目录。
4. 启动 AgentShield 策略模式及 SARIF fixture。
5. 审计 ECC Tools 计费和检查运行接口。
6. 将遗留文件夹和已关闭的过时 PR 清点到抢救分类账中。
7. 以小的、署名维护者 PR 的形式移植有用的过时工作。

## 非目标 (Non-Goals)

- 在本地事件模型变得有用且可测试之前部署托管遥测。
- 在没有验证者证据的情况下自动修改用户的 harness 配置。
- 将任何一个 Agent harness 视为规范接口。
- 在命令、包、市场、计费证据足够新鲜之前发布版本或支付公告。
