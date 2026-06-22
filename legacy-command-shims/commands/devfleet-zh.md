---
description: claude-devfleet 技能的旧版斜杠命令入口兼容层。建议直接使用该技能。
translated_from: devfleet.md
translated_at: 2026-06-22
---

# DevFleet（旧版兼容层）

仅当你仍然调用 `/devfleet` 时使用此文件。维护中的工作流位于 `skills/claude-devfleet/SKILL.md`。

## 规范入口

- 优先直接使用 `claude-devfleet` 技能。
- 在逐步淘汰命令优先用法的过渡期间，保留此文件仅作为兼容性入口点。

## 参数

`$ARGUMENTS`

## 委派

应用 `claude-devfleet` 技能。
- 根据用户描述制定计划，展示 DAG（有向无环图），并在分发前获取批准，除非用户已表示可以继续进行。
- 对于长时间任务，优先使用轮询状态而非阻塞等待。
- 从结构化任务报告中报告任务 ID、变更文件、失败项及后续步骤。
