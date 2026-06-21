---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
translated_from: testing.md
translated_at: 2026-06-21
---
# Go 测试

> 本文是对 [common/testing.md](../common/testing.md) 的扩展，补充了 Go 特定的测试内容。

## 测试框架

使用标准 `go test` 配合**表格驱动测试 (table-driven tests)**。

## 竞态条件检测

始终使用 `-race` 标志运行：

```bash
go test -race ./...
```

## 覆盖率

```bash
go test -cover ./...
```

## 参考

查看 skill：`golang-testing` 了解详细的 Go 测试模式和辅助工具。
