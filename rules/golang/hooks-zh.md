---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
translated_from: hooks.md
translated_at: 2026-06-22
---
# Go 钩子 (Go Hooks)

> 此文件在[通用钩子文档](../common/hooks.md)基础上扩展了 Go 专属内容。

## PostToolUse 钩子 (PostToolUse Hooks)

在 `~/.claude/settings.json` 中配置：

- **gofmt/goimports**：编辑后自动格式化 `.go` 文件
- **go vet**：编辑 `.go` 文件后运行静态分析
- **staticcheck**：对修改后的包运行扩展静态检查
