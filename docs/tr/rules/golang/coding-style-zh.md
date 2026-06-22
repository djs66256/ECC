---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
translated_from: coding-style.md
translated_at: 2026-06-22
---
# Go 编码风格

> 该文件扩展了 [common/coding-style.md](../common/coding-style.md)，补充了 Go 特有的内容。

## 格式化

- **gofmt** 和 **goimports** 是强制性的 — 无需争论风格

## 设计原则

- 接受接口 (Interface)，返回结构体 (Struct)
- 保持接口 (Interface) 小巧（1-3 个方法）

## 错误处理

始终使用 context (上下文) 包装错误：

```go
if err != nil {
    return fmt.Errorf("failed to create user: %w", err)
}
```

## 参考

有关全面的 Go 惯用写法 (idiom) 和模式 (pattern)，请参阅技能：`golang-patterns` 文件。
