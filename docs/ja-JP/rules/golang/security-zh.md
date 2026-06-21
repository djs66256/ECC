---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
translated_from: security.md
translated_at: 2026-06-21
---
# Go 安全

> 此文件通过 Go 特定的内容扩展了 [common/security.md](../common/security.md)。

## 机密管理

```go
apiKey := os.Getenv("OPENAI_API_KEY")
if apiKey == "" {
    log.Fatal("OPENAI_API_KEY not configured")
}
```

## 安全扫描

- 使用 **gosec** 执行静态安全分析：
  ```bash
  gosec ./...
  ```

## Context 与超时

始终使用 `context.Context` 进行超时控制：

```go
ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
defer cancel()
```
