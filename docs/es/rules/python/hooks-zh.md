---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: hooks.md
translated_at: 2026-06-21
---
# Python 钩子 (Hooks)

> 此文件扩展了 [common/hooks.md](../common/hooks.md) 中针对 Python 的特定内容。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **black/ruff**：编辑后自动格式化 `.py` 文件
- **mypy/pyright**：编辑 `.py` 文件后执行类型检查

## 注意事项

- 对已编辑文件中的 `print()` 语句发出警告（改用 `logging` 模块）
