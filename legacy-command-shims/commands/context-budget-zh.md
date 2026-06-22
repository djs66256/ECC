---
description: context-budget 技能的旧版斜杠命令入口垫片。建议直接使用该技能。
translated_from: context-budget.md
translated_at: 2026-06-22
---

# 上下文预算优化器（旧版垫片）

请仅在您仍然调用 `/context-budget` 时使用此文件。维护中的工作流位于 `skills/context-budget/SKILL.md`。

## 规范入口

- 优先直接使用 `context-budget` 技能。
- 保留此文件仅作为兼容性入口点。

## 参数

$ARGUMENTS

## 委托

应用 `context-budget` 技能。
- 如果用户提供了 `--verbose`，则透传该参数。
- 除非用户另有指定，否则假设上下文窗口为 200K。
- 返回该技能的清单、问题检测和优先级化的节省报告，无需在此处重新实现扫描逻辑。
