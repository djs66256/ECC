---
description: "扩展通用规则的 Swift 钩子"
globs: ["**/*.swift", "**/Package.swift"]
alwaysApply: false
translated_from: swift-hooks.md
translated_at: 2026-06-21
---

# Swift 钩子

> 此文件使用 Swift 特定内容扩展通用钩子规则。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **SwiftFormat**：编辑后自动格式化 `.swift` 文件
- **SwiftLint**：编辑 `.swift` 文件后运行 lint 检查
- **swift build**：编辑后对修改的包进行类型检查

## 警告

标记 `print()` 语句——在生产代码中应使用 `os.Logger` 或结构化日志代替。
