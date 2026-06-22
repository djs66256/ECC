---
description: 验证循环技能的旧版斜杠入口垫片。建议直接使用该技能。
translated_from: verify.md
translated_at: 2026-06-22
---

# 验证命令（旧版垫片）

仅在你仍调用 `/verify` 时使用此文件。受维护的工作流位于 `skills/verification-loop/SKILL.md`。

## 规范入口

- 优先直接使用 `verification-loop` 技能。
- 保留此文件仅作为兼容性入口。

## 参数

`$ARGUMENTS`

## 委派

应用 `verification-loop` 技能。
- 根据用户请求的模式选择合适的验证深度。
- 按当前仓库的正确顺序运行构建、类型检查、代码检查、测试、安全/日志检查以及差异审查。
- 仅报告结论和阻塞项，无需在此维护另一份验证清单。
