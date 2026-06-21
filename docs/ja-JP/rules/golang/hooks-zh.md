---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
translated_from: hooks.md
translated_at: 2026-06-21
---
# Go 钩子

> 此文件使用 Go 特定的内容扩展了 [common/hooks.md](../common/hooks.md)。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **gofmt/goimports**: 编辑后自动格式化 `.go` 文件
- **go vet**: 在 `.go` 文件编辑后执行静态分析
- **staticcheck**: 对更改的包执行扩展静态检查
