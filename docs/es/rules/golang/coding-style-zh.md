---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
translated_from: coding-style.md
translated_at: 2026-06-21
---
# Go 代码风格

> 此文件基于 [common/coding-style.md](../common/coding-style.md) 扩展，包含 Go 专属内容。

## 格式化

- **gofmt** 和 **goimports** 是必须的——无需争论风格问题

## 设计原则

- 接受接口 (interface)，返回结构体 (struct)
- 保持接口小巧（1-3 个方法）

## 错误处理

始终使用上下文包装错误：

```go
if err != nil {
    return fmt.Errorf("failed to create user: %w", err)
}
```

## 参考

参见技能：`golang-patterns` 了解完整的 Go 语言习惯用法和模式。
