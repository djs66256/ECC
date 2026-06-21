---
description: "扩展通用规则的 Go 测试"
globs: ["**/*.go", "**/go.mod", "**/go.sum"]
alwaysApply: false
translated_from: golang-testing.md
translated_at: 2026-06-21
---
# Go 测试

> 本文件以 Go 相关内容扩展通用测试规则。

## 测试框架

使用标准库 `go test`，采用**表格驱动测试（table-driven tests）**。

## 竞态检测

始终使用 `-race` 标志运行：

```bash
go test -race ./...
```

## 覆盖率

```bash
go test -cover ./...
```

## 参考

查看技能 `golang-testing` 了解详细的 Go 测试模式和辅助工具。
