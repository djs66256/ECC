---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
translated_from: security.md
translated_at: 2026-06-22
---
# Go 安全

> 本文对 [common/security.md](../common/security.md) 进行了 Go 语言特定的扩展。

## Secrets 管理

```go
apiKey := os.Getenv("OPENAI_API_KEY")
if apiKey == "" {
    log.Fatal("OPENAI_API_KEY not configured")
}
```

## 安全扫描

- 使用 **gosec** 进行静态安全分析：
  ```bash
  gosec ./...
  ```

## Context 与超时 (Timeout)

始终使用 `context.Context` 进行超时控制：

```go
ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
defer cancel()
```
