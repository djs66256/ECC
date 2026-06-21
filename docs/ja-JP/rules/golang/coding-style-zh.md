---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
translated_from: coding-style.md
translated_at: 2026-06-21
---
# Go 编码风格

> 此文件以 Go 特有的内容扩展了 [common/coding-style.md](../common/coding-style.md)。

## 格式

- **gofmt** 和 **goimports** 为必需工具 — 无需讨论风格

## 设计原则

- 接收接口，返回结构体
- 保持接口规模小（1~3个方法）

## 错误处理

始终附带上下文包装错误：

```go
if err != nil {
    return fmt.Errorf("failed to create user: %w", err)
}
```

## 参考

技能: 请通过 `golang-patterns` 查看全面的 Go 惯用语法和模式。
