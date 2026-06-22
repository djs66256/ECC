---
paths:
  - "**/*.swift"
  - "**/Package.swift"
translated_from: coding-style.md
translated_at: 2026-06-22
---

# Swift 编码风格 (Swift Coding Style)

> 此文件以 Swift 特定内容扩展了 [通用编码风格 (common coding style)](../common/coding-style.md)。

## 格式 (Formatting)

- **SwiftFormat** 用于自动格式化，**SwiftLint** 用于风格检查
- `swift-format` 已随 Xcode 16+ 捆绑提供，可作为替代方案

## 不可变性 (Immutability)

- 优先使用 `let` 而非 `var` —— 默认将所有内容定义为 `let`，仅在编译器要求时才改为 `var`
- 默认使用具有值语义的 `struct`；仅在需要标识或引用语义时才使用 `class`

## 命名 (Naming)

遵循 [Apple API 设计指南 (Apple API Design Guidelines)](https://www.swift.org/documentation/api-design-guidelines/)：

- 在使用点保持清晰 —— 省略不必要的词汇
- 方法和属性应根据其角色命名，而非其类型
- 对于常量优先使用 `static let` 而非全局常量

## 错误处理 (Error Handling)

使用类型化抛出 (typed throws, Swift 6+) 和模式匹配：

```swift
func load(id: String) throws(LoadError) -> Item {
    guard let data = try? read(from: path) else {
        throw .fileNotFound(id)
    }
    return try decode(data)
}
```

## 并发 (Concurrency)

启用 Swift 6 严格并发检查。优先使用：

- `Sendable` 值类型用于跨越隔离边界的数据
- Actors 用于共享可变状态
- 结构化并发（`async let`、`TaskGroup`）优于非结构化 `Task {}`
