---
description: 文档查找技能 (documentation-lookup) 的传统斜杠命令入口填充器。建议直接使用技能本身。
translated_from: docs.md
translated_at: 2026-06-22
---

# Docs 命令（传统填充器）

仅当你仍然习惯使用 `/docs` 时才使用此命令。维护中的工作流位于 `skills/documentation-lookup/SKILL.md`。

## 规范入口

- 建议直接使用 `documentation-lookup` 技能。
- 保留此文件仅作为兼容性入口点。

## 参数

`$ARGUMENTS`

## 委托

应用 `documentation-lookup` 技能。
- 如果缺少库或问题信息，请询问缺失的部分。
- 通过 Context7 使用实时文档，而非训练数据。
- 仅返回当前答案以及所需的最小代码/示例内容。
