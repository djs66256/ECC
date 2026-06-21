---
paths:
  - "**/*.swift"
  - "**/Package.swift"
translated_from: coding-style.md
translated_at: 2026-06-21
---

# Swift 编码风格

> 此文件通过 Swift 特定内容扩展了 [common/coding-style.md](../common/coding-style.md)。

## 格式化

- 使用 **SwiftFormat** 进行自动格式化，使用 **SwiftLint** 进行风格强制
- Xcode 16+ 内置了 `swift-format` 作为替代方案

## 不可变性

- 优先使用 `let` 而非 `var` — 默认全部用 `let` 定义，仅在编译器要求时才改为 `var`
- 默认使用值语义的 `struct`，仅在需要身份标识或引用语义时才使用 `class`

## 命名

遵循 [Apple API 设计指南](https://www.swift.org/documentation/api-design-guidelines/)：

- 在使用点上保持清晰 — 省略不必要的单词
- 方法和属性应根据其**角色**而非类型命名
- 对常量使用 `static let` 而非全局常量

## 错误处理

使用类型化 throws（Swift 6+）和模式匹配：

```swift
func load(id: String) throws(LoadError) -> Item {
    guard let data = try? read(from: path) else {
        throw .fileNotFound(id)
    }
    return try decode(data)
}
```

## 并发

启用 Swift 6 的严格并发检查。优先使用：

- 跨越隔离边界的数据使用 `Sendable` 值类型
- 共享可变状态使用 actor
- 结构化并发（`async let`、`TaskGroup`）而非非结构化 `Task {}`
