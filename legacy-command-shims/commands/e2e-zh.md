---
description: 用于 e2e-testing 技能的旧版斜杠入口垫片。建议直接使用该技能。
translated_from: e2e.md
translated_at: 2026-06-22
---

# E2E 命令（旧版垫片）

仅在你仍然调用 `/e2e` 时使用此命令。维护中的工作流位于 `skills/e2e-testing/SKILL.md`。

## 规范入口

- 建议直接使用 `e2e-testing` 技能。
- 仅保留此文件作为兼容性入口点。

## 参数

`$ARGUMENTS`

## 委派

应用 `e2e-testing` 技能。
- 为请求的用户流程生成或更新 Playwright 覆盖率。
- 除非用户明确要求运行整个测试套件，否则只运行相关测试。
- 捕获常规产物并报告失败、不稳定风险及后续修复，无需在此重复完整的技能主体。
