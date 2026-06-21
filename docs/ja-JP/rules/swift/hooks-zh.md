---
paths:
  - "**/*.swift"
  - "**/Package.swift"
translated_from: hooks.md
translated_at: 2026-06-21
---

# Swift 钩子 (Swift Hooks)

> 此文件使用 Swift 特有的内容扩展了 [common/hooks.md](../common/hooks.md)。

## PostToolUse 钩子 (PostToolUse Hooks)

在 `~/.claude/settings.json` 中配置：

- **SwiftFormat**: 在编辑 `.swift` 文件后自动格式化
- **SwiftLint**: 在编辑 `.swift` 文件后执行 lint 检查
- **swift build**: 在编辑后对变更的包进行类型检查

## 警告 (Warnings)

对 `print()` 语句标记警告 — 在生产代码中应使用 `os.Logger` 或结构化日志记录 (structured logging) 代替。
