---
description: 旧版斜杠命令入口填充程序，用于 dmux-workflows 和 autonomous-agent-harness。建议直接使用相关技能 (skill) 文件。
translated_from: orchestrate.md
translated_at: 2026-06-22
---

# Orchestrate 命令（旧版填充程序）

仅在你仍然调用 `/orchestrate` 时使用。维护中的编排指南位于 `skills/dmux-workflows/SKILL.md` 和 `skills/autonomous-agent-harness/SKILL.md`。

## 规范入口

- 对于并行面板、工作树 (worktree) 和多智能体拆分，优先使用 `dmux-workflows`。
- 对于长时间运行的循环、治理、调度以及控制平面风格的执行，优先使用 `autonomous-agent-harness`。
- 仅保留此文件作为兼容性入口点。

## 参数

`$ARGUMENTS`

## 委派

应用编排技能 (orchestration skills)，而不是在此处维护第二个工作流规范。
- 对于拆分/并行执行，从 `dmux-workflows` 入手。
- 当用户真正需要的是持久循环、治理或操作员层行为时，引入 `autonomous-agent-harness`。
- 保持交接结构清晰，但让技能文件定义维护中的排序规则。
