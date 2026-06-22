---
name: dynamic-workflow-mode
description: "为 Claude 动态工作流模式 (Dynamic Workflow Mode) 及其他自适应 Agent 框架，设计任务级自动化脚本 (task-local harness)、评估门控 (eval gate) 和可复用技能 (shared skill) 提取。"
metadata:
  origin: ECC
translated_from: dynamic-workflow-mode/SKILL.md
translated_at: 2026-06-22
---

# 动态工作流模式 (Dynamic Workflow Mode)

当编程式 Agent (coding agent) 能够生成或适配一个任务级自动化脚本 (task-local harness)，而不仅仅是遵循静态命令流程时，使用本技能。目标是将动态工作流模式转变为一个有纪律的系统：一次性工作使用临时脚本 (temporary harness)，重复性工作提取共享技能 (shared skill)，团队工作提供可观测的控制面板检查点 (control pane checkpoint)。

## 何时激活 (When To Activate)

- 用户提及动态工作流、自定义脚本、按任务配脚本 (harness-per-task)、自适应工作流或 Claude Code 动态工作流模式 (dynamic workflow mode)。
- 任务需要自定义循环、评估器 (evaluator)、爬虫 (crawler)、夹具生成器 (fixture generator)、监视器 (watcher) 或本地仪表盘 (local dashboard)。
- 多个 Agent 需要同一可重复流程，但该流程尚未被捕捉为共享技能 (shared skill)。
- 工作流需要持久的交接产物 (handoff artifact)、评估证据或合并前须经操作员批准 (operator approval)。

## 核心契约 (Core Contract)

动态工作流模式应当仅在脚本比手动执行相同步骤更便宜、更安全时，才生成任务级脚本。脚本必须包含：

- **目标 (Objective)**：它负责的结果和它明确不负责的结果。
- **输入 (Inputs)**：文件、URL、提示词、数据源、凭证策略及用户提供的约束条件。
- **输出 (Outputs)**：提交 (commit)、报告、截图、状态文件或控制面板快照。
- **评估 (Eval)**：至少一个与任务关联的通过/失败检查，而不仅仅是"它运行了"。
- **交接 (Handoff)**：一个简短产物，告知下一个操作者发生了什么、什么被阻塞了以及如何继续。

## 动态脚本决策树 (Dynamic Harness Decision Tree)

1. **一次性任务 (One-shot task)**：保持内联，不要创造脚本。
2. **输入变化的重复任务 (Repeated task with changing inputs)**：创建任务级脚本，并放在临时或项目本地工作区下。
3. **跨队友或仓库的重复任务 (Repeated task across teammates or repos)**：将模式提取为共享技能 (shared skill)。
4. **涉及外部状态、队列或审批的任务 (Task with external state, queueing, or approvals)**：在增加更多自动化之前，先添加控制面板可见性。
5. **有安全风险的任务 (Task with safety risk)**：在自主执行之前添加评估门控 (eval gate) 和人工合并门控 (human merge gate)。

## 任务级脚本模板 (Task-Local Harness Template)

在编写代码前使用此结构：

```markdown
# Dynamic Workflow Harness

Objective:
- Ship:
- Do not ship:

Inputs:
- Repo or workspace:
- External systems:
- Credentials policy:

Loop:
1. Discover current state.
2. Generate or update the smallest useful artifact.
3. Run eval checks.
4. Record status and handoff.
5. Stop on failed gate, unclear ownership, or unsafe external action.

Eval:
- Command:
- Expected pass signal:
- Failure owner:

Handoff:
- Status:
- Evidence:
- Next action:
```

## 共享技能提取 (Shared Skill Extraction)

仅当以下条件中至少有两个成立时，才将任务级脚本提升为共享技能：

- 同一工作流出现在多个会话、仓库、团队或启动任务中。
- 工作流需要特定的语言、工具或安全顺序。
- 失败反复出现，因为操作员跳过了门控或丢失了上下文。
- 工作流具有稳定的输入/输出契约。
- 工作流受益于控制面板、状态板或团队交接。

提取时，首先在 `skills/<name>/SKILL.md` 中编写技能。仅当仍然需要传统的斜杠命令入口时，才添加命令垫片 (command shim)。

## 控制面板检查点 (Control Pane Checkpoints)

当动态工作流模式暴露状态时，它才变得可团队使用。每当任务跨越多个会话时，记录这些检查点：

- **计划 (Plan)**：目标、负责人、验收标准及高危外部系统。
- **队列 (Queue)**：工作项、分配的 Agent 角色、分支/工作树及依赖关系边。
- **运行 (Run)**：活动的脚本、当前循环步骤、最近的评估结果及可用的令牌/成本信号。
- **门控 (Gate)**：测试结果、浏览器截图、安全审查及合并就绪状态。
- **交接 (Handoff)**：已完成的内容、失败的内容及需要人工决策的内容。

如果仓库启用了 ECC2 状态功能，优先通过 ECC 控制面板或基于状态存储的脚本添加或读取检查点，而不是散布未追踪的笔记。

## 评估门控 (Eval Gates)

每个动态脚本都需要一个任务特定的评估。选择最便宜且可靠的门控：

| 工作类型 | 评估门控 |
| --- | --- |
| 代码功能 | 聚焦测试、代码检查、覆盖率及一条集成路径 |
| UI/控制面板 | 带截图和溢出/错误检查的浏览器冒烟测试 |
| Agent 工作流 | 夹具记录或带预期路由的种子工作项 |
| 研究/内容 | 来源中立简报、声明检查清单及可发布提纲 |
| 集成 | 空运行命令、配置验证及无密钥扫描 |

在评估可以被另一个队友重新运行之前，不要声称动态工作流是可复用的。

## 反模式 (Anti-Patterns)

- 生成隐藏真实决策逻辑的脚本，让操作员无法了解。
- 将动态工作流模式视为跳过测试的许可。
- 创建一次性文档，而真正的产出应该是共享技能或状态产物。
- 在缺乏所有权、合并门控或冲突策略的情况下运行多个 Agent。
- 让原始私人研究数据泄漏到公开文档中。

## 输出标准 (Output Standard)

完成时提供：

- 脚本或技能路径。
- 评估命令及结果。
- 控制面板或交接产物路径。
- 下一个可复用的提取候选。
