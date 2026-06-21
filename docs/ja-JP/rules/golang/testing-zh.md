---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
translated_from: testing.md
translated_at: 2026-06-21
---
# Go 测试

> 此文件使用 Go 特定内容扩展了 [common/testing.md](../common/testing.md)。

## 框架

使用标准的 `go test` 和**表驱动测试**。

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

有关详细的 Go 测试模式和辅助工具，请参阅 `golang-testing` 技能。
