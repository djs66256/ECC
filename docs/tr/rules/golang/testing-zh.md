---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
translated_from: testing.md
translated_at: 2026-06-22
---
# Go 测试

> 此文件通过 Go 特定内容扩展了 [common/testing.md](../common/testing.md)。

## 框架 (Framework)

使用标准 `go test` 进行**表驱动测试 (Table-driven tests)**。

## 竞态检测 (Race Detection)

始终使用 `-race` 标志运行：

```bash
go test -race ./...
```

## 覆盖率 (Coverage)

```bash
go test -cover ./...
```

## 参考 (Reference)

有关详细的 Go 测试模式 (patterns) 和辅助函数 (helpers)，请参阅 skill：`golang-testing` 文件。
