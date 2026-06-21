# Evaluator RAG 原型 (Evaluator RAG Prototype)

ECC 2.0 需要一个能够自我改进的 harness 循环，使其可以从实际工作中学习，而不会盲目突变用户的 Claude、Codex、OpenCode、dmux、Zed 或终端配置。本原型为该循环定义了最小的只读工件集。

该 fixture 集位于 [`examples/evaluator-rag-prototype/`](../../examples/evaluator-rag-prototype/)。初始内容来源于 2026 年 5 月的过期 PR 清理与 salvage 通道，因为该通道拥有真实的输入、真实被接受的工作和真实被拒绝的工作。该语料库现在还包括一个计费/Marketplace 就绪场景，以确保发布文案不会将试运行发布证据或路线图意图视为实时计费状态。一个 CI 故障诊断场景在 agent 提议修复红色检查项之前增加了日志优先的工作流。一个 harness 配置质量场景确保 MCP、插件、hook、命令、agent 和适配器建议在突变设置指南之前绑定到适配器矩阵。一个 AgentShield 策略例外场景基于 SARIF/报告证据、所有者字段、过期状态以及修复与例外的决策来对安全例外进行门控。一个技能质量证据场景要求在技能修正能够被提升之前，提供观察到的失败或反馈证据、可工作的示例、参考集差距和验证命令。一个深度分析器证据场景要求在仓库或提交分析行为可以改变之前，提供分析器语料库用例、预期输出对比和风险分类证明。

## 参考压力 (Reference Pressure)

- Meta-Harness：将 harness 本身视为一个实验，包含场景规格、验证器结果和已提升的 playbook。
- Autocontext：在变更已安装的 agent 资产之前，存储追踪、报告、工件和可复用的改进。
- Claude HUD：暴露上下文、工具、待办事项、agent 活动、检查和风险，以便评估者可以在事后判断一次运行。
- Hermes Agent：保持技能、记忆、类似调度器的后续跟进和终端网关行为明确可见，而不是隐藏本地命令。
- dmux、Orca、Superset 和 Ghast：保留工作树/会话状态，以便并行 agent 工作可以被比较、恢复或干净地关闭。
- ECC Tools：将评估者发现路由到 PR 评论、检查运行和 Linear 积压项中，而不淹没 GitHub。

## 工件契约 (Artifact Contract)

每个评估者/RAG 运行是只读的，直到验证器提升一个 playbook。

| 工件 | 用途 | Fixture |
| --- | --- | --- |
| 场景规格 (Scenario spec) | 声明目标、允许的证据、禁止的操作以及通过/失败门控。 | `scenario.json` |
| 追踪 (Trace) | 捕获观察、检索、提议、验证和提升事件。 | `trace.json` |
| 报告 (Report) | 总结评分、证据覆盖范围、风险和推荐的下一个行动。 | `report.json` |
| 候选 playbook (Candidate playbook) | 描述可后续复用的、由维护者拥有的工作流。 | `candidate-playbook.md` |
| 验证器结果 (Verifier result) | 以具体原因和回滚说明接受或拒绝候选。 | `verifier-result.json` |

该原型有意将检索与行动分离。一次运行可以检索已关闭的 PR diff、Linear 状态、CI 历史和本地文档，但不能在评估者通过过程中关闭、合并、发布、打标签或重写配置。

## 阶段模型 (Phase Model)

1. 观察当前队列、脏工作树、分支状态、开放的 PR/议题、讨论、CI 状态和发布门控。
2. 检索相关参考证据：过期 salvage 分类账行、先前的维护者 PR、当前文档、分析器发现、CI 故障和 harness 适配器规则。
3. 提出一个或多个 playbook，附带来源归属和预期的验证门控。
4. 对照明确的接受和拒绝规则验证每个 playbook。
5. 仅提升能够改善场景且不扩大影响范围的候选。
6. 记录回滚指南和未解决的需人工审查的遗留项。

## 首个场景 (First Scenario)

第一个场景是 `stale-pr-salvage-maintainer-branch`。

它模拟了 Affaan 在 2026 年 5 月清理期间设定的规则：关闭过期 PR 是队列卫生，而不是丢失有用的工作。有用的已关闭 PR 工作应移植到维护者拥有的 PR 中并附带归属/反向链接，而生成的搅动、批量本地化和有歧义的翻译工作则不应纳入盲目的 cherry-pick。

验证器接受一个维护者 salvage 分支，该分支：

- 注明来源 PR 的归属；
- 避免原始私有上下文和个人路径；
- 不导入未经翻译审查的过期批量本地化；
- 记录持久的分类账更新；
- 运行与普通代码、文档或目录变更相同的验证门控；
- 将发布出版操作保持为需批准门控。

验证器拒绝一个盲目的 cherry-pick 提议，如果该提议：

- 整体导入过期的翻译/文档搅动；
- 跳过当前的目录/安装架构；
- 缺乏归属；
- 缺乏测试或分类账更新；
- 突变发布或插件发布状态。

## 语料库 Fixtures

根 fixture 文件保留了原始的 `stale-pr-salvage-maintainer-branch` 原型。当其他场景复用相同的五工件契约时，可以放在子目录中。

当前语料库：

- `stale-pr-salvage-maintainer-branch`：通过维护者拥有的分支（带有归属和验证）恢复有用的已关闭 PR 工作。
- `billing-marketplace-readiness`：在公开文案声称计费、App 和 Marketplace 功能已上线之前验证其就绪状态。
- `ci-failure-diagnosis`：要求失败的作业日志、变更文件范围以及指定的回归测试命令，然后才能提升 CI 修复 playbook。
- `harness-config-quality`：要求适配器状态、安装/上手路径、验证命令、风险说明和配置保留行为，然后才能提升 harness 设置建议。
- `agentshield-policy-exception`：要求 AgentShield SARIF 或报告证据、策略包来源、所有者/工单/范围/过期字段以及过期例外执行，然后才能提升策略例外。
- `skill-quality-evidence`：要求聚焦的技能范围、观察到的失败或用户反馈证据、示例/参考集覆盖、验证命令和发布安全性，然后才能提升技能修正。
- `deep-analyzer-evidence`：要求维护良好的分析器语料库用例、预期输出对比、代表性仓库/提交历史以及回归测试命令，然后才能提升深度分析行为。

## ECC Tools 映射

ECC Tools 已经标记了检索、嵌入、排序和评估者变更方面缺失的 RAG/评估者证据。本原型为这些检查提供了一个目标形状：

- `scenario.json` 映射到分析器语料库输入。
- `trace.json` 映射到黄金追踪和运行遥测。
- `report.json` 映射到 PR 评论摘要和 Linear 积压项摘要。
- `candidate-playbook.md` 映射到建议的后续 PR 正文。
- `verifier-result.json` 映射到通过/失败检查运行证据。

未来的 ECC Tools 工作应在添加托管检索或模型驱动的评判之前将这些工件作为 fixture 形状进行消费。在引入任何付费 API 或向量存储之前，本地原型足以验证该契约。

## 提升规则 (Promotion Rules)

候选可以被提升的条件是：

- 验证器结果为 `accepted`（已接受）；
- 至少有一个被拒绝的候选证明了验证器可以说"不"；
- 每个来源 PR 或参考工件都有归属；
- 提议的操作由维护者拥有且可逆；
- 验证命令已命名；
- 未解决的翻译、发布、计费或出版项在被单独批准之前继续保持阻塞状态。

## 下一步扩展 (Next Expansion)

本地评估者/RAG 语料库现已覆盖当前的证据桶。未来的工作应在添加托管检索、向量存储、模型驱动的评判或自动化检查运行提升之前，从 ECC Tools 消费这些 fixtures。
