---
description: "补充通用规则的 Python 钩子"
globs: ["**/*.py", "**/*.pyi"]
alwaysApply: false
translated_from: python-hooks.md
translated_at: 2026-06-21
---
# Python 钩子 (Python Hooks)

> 本文件使用 Python 特定内容扩展通用钩子规则。

## PostToolUse 钩子 (PostToolUse Hooks)

在 `~/.claude/settings.json` 中配置：

- **black/ruff**：编辑后自动格式化 `.py` 文件
- **mypy/pyright**：编辑 `.py` 文件后运行类型检查

## 警告 (Warnings)

- 警告编辑文件中的 `print()` 语句（建议使用 `logging` 模块替代）
