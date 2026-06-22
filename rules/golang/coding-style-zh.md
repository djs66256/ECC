---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
translated_from: coding-style.md
translated_at: 2026-06-22
---
# Go 编码风格

> 本文件在 [common/coding-style.md](../common/coding-style.md) 的基础上扩展了 Go 特定的内容。

## 格式化

- **gofmt** 和 **goimports** 是强制性的 —— 无需争论样式问题

## 设计原则

- 接收接口（interface），返回结构体（struct）
- 保持接口小巧（1-3 个方法）

## 错误处理

始终用上下文包装错误：

```go
if err != nil {
    return fmt.Errorf("failed to create user: %w", err)
}
```

## 参考资料

参见技能：`golang-patterns` 以了解全面的 Go 惯用语法和模式。
