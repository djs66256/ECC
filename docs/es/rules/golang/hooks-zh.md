---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
translated_from: hooks.md
translated_at: 2026-06-21
---

# Go 钩子 (Go Hooks)

> 该文件使用 Go 特有的内容对 [common/hooks.md](../common/hooks.md) 进行了扩展。

## PostToolUse 钩子 (PostToolUse Hooks)

在 `~/.claude/settings.json` 中进行配置：

- **gofmt/goimports**：在编辑后自动格式化 `.go` 文件
- **go vet**：在编辑 `.go` 文件后执行静态分析
- **staticcheck**：在已修改的包上执行扩展静态检查
