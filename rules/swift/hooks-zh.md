---
paths:
  - "**/*.swift"
  - "**/Package.swift"
translated_from: hooks.md
translated_at: 2026-06-22
---

# Swift 钩子

> 本文件使用 Swift 特定的内容扩展了 [common/hooks.md](../common/hooks.md)。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **SwiftFormat**：编辑后自动格式化 `.swift` 文件
- **SwiftLint**：编辑 `.swift` 文件后运行 lint 检查
- **swift build**：编辑后对修改的包进行类型检查

## 警告

标记 `print()` 语句——在生产代码中应使用 `os.Logger` 或结构化日志代替。
