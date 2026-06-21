---
description: "扩展通用规则的 Swift 编码风格"
globs: ["**/*.swift", "**/Package.swift"]
alwaysApply: false
translated_from: swift-coding-style.md
translated_at: 2026-06-21
---

# Swift 编码风格 (Swift Coding Style)

> 此文件以 Swift 特定内容扩展了通用编码风格规则。

## 格式化

- **SwiftFormat** 用于自动格式化，**SwiftLint** 用于风格强制执行
- `swift-format` 已随 Xcode 16+ 捆绑，可作为替代方案

## 不可变性

- 优先使用 `let` 而非 `var` —— 将所有内容定义为 `let`，仅在编译器要求时才改为 `var`
- 默认使用具有值语义的 `struct`；仅在需要标识或引用语义时才使用 `class`

## 命名

遵循 [Apple API 设计指南 (Apple API Design Guidelines)](https://www.swift.org/documentation/api-design-guidelines/)：

- 在使用点保持清晰 —— 省略不必要的词语
- 根据方法属性和属性的角色命名，而非其类型
- 对常量优先使用 `static let` 而非全局常量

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

启用 Swift 6 严格并发检查。优先使用：

- 跨隔离边界传递数据时使用 `Sendable` 值类型
- 共享可变状态使用 Actors
- 结构化并发（`async let`、`TaskGroup`）而非非结构化的 `Task {}`
