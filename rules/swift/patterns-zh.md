---
paths:
  - "**/*.swift"
  - "**/Package.swift"
translated_from: patterns.md
translated_at: 2026-06-22
---

# Swift 设计模式 (Swift Patterns)

> 本文是对 [common/patterns.md](../common/patterns.md) 的 Swift 特定扩展。

## 面向协议设计 (Protocol-Oriented Design)

定义小而专注的协议。使用协议扩展提供共享默认实现：

```swift
protocol Repository: Sendable {
    associatedtype Item: Identifiable & Sendable
    func find(by id: Item.ID) async throws -> Item?
    func save(_ item: Item) async throws
}
```

## 值类型 (Value Types)

- 使用结构体表示数据传输对象和模型
- 使用带关联值的枚举建模不同的状态：

```swift
enum LoadState<T: Sendable>: Sendable {
    case idle
    case loading
    case loaded(T)
    case failed(Error)
}
```

## Actor 模式 (Actor Pattern)

使用 Actor 管理共享可变状态，替代锁或调度队列：

```swift
actor Cache<Key: Hashable & Sendable, Value: Sendable> {
    private var storage: [Key: Value] = [:]

    func get(_ key: Key) -> Value? { storage[key] }
    func set(_ key: Key, value: Value) { storage[key] = value }
}
```

## 依赖注入 (Dependency Injection)

注入带有默认参数的协议——生产环境使用默认实现，测试时注入模拟对象：

```swift
struct UserService {
    private let repository: any UserRepository

    init(repository: any UserRepository = DefaultUserRepository()) {
        self.repository = repository
    }
}
```

## 参考 (References)

参见技能：`swift-actor-persistence` 了解基于 Actor 的持久化模式。
参见技能：`swift-protocol-di-testing` 了解基于协议的依赖注入和测试。
