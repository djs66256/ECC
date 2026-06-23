---
name: team-agent-orchestration
description: "运行基于团队的编排，对代理团队使用工作项、所有权、代理看板、合并门控和控制面板交接。"
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# 团队代理编排 (Team Agent Orchestration)

当代理被当作一个团队而非单个助手来管理时，使用此技能。其目的是使基于团队的编排（team-based orchestration）变得可靠：清晰的工作项、明确的所有权、代理看板状态、分支隔离、控制面板可见性以及合并门控。

## 何时激活

- 任务跨越多个代理、工具、操控框架 (harness)、分支或工作树 (worktree)。
- 用户提及团队编排、代理看板 (agent Kanban)、小队 (squad)、指挥者 (conductor)、控制面板 (control pane)、管理器 (manager)、桌面应用、Zellij、tmux、Hermes、Devin、Codex、Claude Code 或多代理工作 (multi-agent work)。
- 项目需要在人员与代理之间共享工作流状态 (workflow state)。
- 现有的代理扇出 (agent fan-out) 虽然产生了输出但不可合并为成品。

## 运作模型

将每个代理视为一个有着狭窄契约 (narrow contract) 的队友：

- **所有者 (Owner)**：对工作项负责的人员或代理。
- **范围 (Scope)**：文件、分支、工具面以及禁止区域。
- **状态 (State)**：待办 (backlog)、就绪 (ready)、运行中 (running)、审查中 (review)、受阻 (blocked)、已合并 (merged) 或已归档 (archived)。
- **证据 (Evidence)**：测试、截图、日志、审查说明或评估报告 (eval reports)。
- **合并门控 (Merge gate)**：允许集成的确切条件。

## 代理看板 (Agent Kanban)

当工作必须在会话之间可见时，使用代理看板。

| 列 (Column) | 含义 | 退出标准 (Exit Criteria) |
| --- | --- | --- |
| Backlog (待办) | 候选工作项，尚未成形 | 验收标准已编写 |
| Ready (就绪) | 已成形并可分配 | 所有者和分支/工作树已分配 |
| Running (运行中) | 代理正在积极工作 | 存在交接产物和已变更文件 |
| Review (审查中) | 工作已完成但尚未合并 | 测试、差异审查和风险检查通过 |
| Blocked (受阻) | 需要外部输入或未通过门控 | 阻塞项有所有者和下一步行动 |
| Merged (已合并) | 已集成到主干 | PR 已合并或本地主分支已更新 |
| Archived (已归档) | 不再相关 | 已记录原因 |

每张卡片应符合此模式 (schema)：

```json
{
  "id": "agent-card-001",
  "title": "Build dynamic workflow skill",
  "owner": "codex",
  "state": "running",
  "branch": "product/dynamic-workflow-team-orchestration",
  "worktree": ".",
  "acceptance": [
    "Skill exists",
    "Tests cover required concepts",
    "Content artifact contains video and article angles"
  ],
  "merge_gate": "lint, focused tests, and catalog check pass",
  "handoff": "path/to/handoff.md"
}
```

## 基于团队的编排流程

1. **塑造看板 (Shape the board)**：将模糊的愿景转化为带有所有者和合并门控的工作项。
2. **选择执行模式 (Pick execution mode)**：单代理、动态工作流模式 (dynamic workflow mode)、dmux/tmux、工作树扇出 (worktree fan-out) 或外部桌面编排器 (external desktop orchestrator)。
3. **分配边界 (Assign boundaries)**：每张卡片一个所有者、清晰的文件范围，且在没有集成者 (integrator) 的情况下禁止重叠写入。
4. **运行代理 (Run agents)**：每个代理不仅编写代码，还需编写证据和交接说明 (handoff notes)。
5. **按序审查 (Review in sequence)**：先测试，再差异审查，然后进行安全/风险检查，最后是内容/产品打磨。
6. **有意识地合并 (Merge deliberately)**：由一名集成者解决冲突并更新控制面板或状态产物 (status artifact)。
7. **提取可复用的技能 (Extract reusable skill)**：如果卡片模式重复出现，将其提升到 `skills/` 目录中。

## 控制面板要求

一个用于团队编排的有用控制面板应展示：

- 活跃的工作项及其代理看板状态。
- 所有者、操控框架、分支、工作树以及最近一次心跳 (last heartbeat)。
- 指向交接产物、测试、截图和 PR 的链接。
- 按所有者分组的阻塞项以及解除阻塞的操作。
- 基于门控的合并就绪状态，而非凭感觉。
- 可作为共享技能的可复用工作流候选。

在操作者能够回答"谁拥有这个、变更了什么、哪个门控失败了、什么可以安全合并？"之前，不要增加更多自动化。

## 动态工作流兼容性

当某张卡片需要动态工作流模式 (dynamic workflow mode) 时：

- 将任务局部的操控框架置于卡片所有者之下。
- 将输入和输出存储在卡片上。
- 在从"运行中"转移到"审查中"之前，要求进行一次评估 (eval)。
- 仅在重复使用之后，才将操控框架提升为共享技能。

## 需要关注的失败模式

- **代理汤 (Agent soup)**：多个代理同时运行，但无所有者或合并门控。
- **隐形工作 (Invisible work)**：有用的输出仅存在于聊天记录中。
- **看板剧场 (Board theater)**：看板存在，但卡片没有验收标准。
- **重叠写入 (Overlapping writes)**：并行代理编辑同一文件而未使用工作树。
- **无产品产物 (No product artifact)**：流程产生了文档，但无可运行或可发布的产品面。

## 输出标准

每次编排通行 (orchestration pass) 完成后应产出：

- 看板/卡片变更。
- 已合并或待处理的分支。
- 测试和评估证据。
- 带有所有者和下一步行动的阻塞项。
- 新的共享技能候选。
