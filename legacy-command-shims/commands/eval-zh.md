---
description: eval-harness 技能的旧版斜杠入口填充程序。建议直接使用该技能。
translated_from: eval.md
translated_at: 2026-06-22
---

# Eval 命令（旧版填充程序）

仅在你仍然调用 `/eval` 时使用此文件。维护中的工作流位于 `skills/eval-harness/SKILL.md`。

## 规范接口

- 建议直接使用 `eval-harness` 技能。
- 仅将此文件保留为兼容性入口。

## 参数

`$ARGUMENTS`

## 委托

应用 `eval-harness` 技能。
- 支持与之前相同的用户意图：定义（define）、检查（check）、报告（report）、列出（list）和清理（cleanup）。
- 保持评估以能力为先、以回归为支撑、以证据为基础。
- 使用该技能作为规范评估器，而不是维护单独的特定命令剧本。
