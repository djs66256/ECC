---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: hooks.md
translated_at: 2026-06-21
---

# Python 钩子

> 本文扩展了 [common/hooks.md](../common/hooks.md)，补充了 Python 特有的内容。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **black/ruff**：编辑后自动格式化 `.py` 文件
- **mypy/pyright**：编辑 `.py` 文件后执行类型检查

## 警告

- 对已编辑文件中的 `print()` 语句发出警告（建议改用 `logging` 模块）
