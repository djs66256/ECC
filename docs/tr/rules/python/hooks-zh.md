---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: hooks.md
translated_at: 2026-06-22
---
# Python Hooks

> 此文件使用 Python 特定的内容扩展了 [common/hooks.md](../common/hooks.md) 文件。

## PostToolUse Hooks (工具使用后钩子)

在 `~/.claude/settings.json` 中配置：

- **black/ruff**：编辑后自动格式化 `.py` 文件
- **mypy/pyright**：编辑 `.py` 文件后运行类型检查

## 注意事项

- 对编辑过的文件中的 `print()` 语句发出警告（改用 `logging` 模块）
