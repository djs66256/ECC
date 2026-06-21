---
description: "Go 钩子，扩展通用规则"
globs: ["**/*.go", "**/go.mod", "**/go.sum"]
alwaysApply: false
translated_from: golang-hooks.md
translated_at: 2026-06-21
---
# Go 钩子 (Go Hooks)

> 本文件以 Go 语言相关内容扩展通用钩子规则。

## PostToolUse 钩子 (PostToolUse Hooks)

在 `~/.claude/settings.json` 中配置：

- **gofmt / goimports**：编辑后自动格式化 `.go` 文件
- **go vet**：编辑 `.go` 文件后运行静态分析
- **staticcheck**：对修改过的包运行扩展静态检查
