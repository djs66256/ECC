---
paths:
  - "**/*.swift"
  - "**/Package.swift"
translated_from: patterns.md
translated_at: 2026-06-21
---
# Swift 模式

> 该文件使用 Swift 特定内容扩展了 [common/patterns.md](../common/patterns.md)。

## 协议导向设计 (Protocol-Oriented Design)

定义小而专注的协议。使用协议扩展提供共享默认实现:

```swift
protocol Repository: Sendable {
    associatedtype Item: Identifiable & Sendable
    func find(by id: Item.ID) async throws -> Item?
    func save(_ item: Item) async throws
}
```

## 值类型 (Value Types)

- 对数据传输对象和模型使用结构体
- 使用带关联值的枚举来建模不同的状态:

```swift
enum LoadState<T: Sendable>: Sendable {
    case idle
    case loading
    case loaded(T)
    case failed(Error)
}
```

## Actor 模式

对于共享可变状态，使用 actor 替代锁和调度队列:

```swift
actor Cache<Key: Hashable & Sendable, Value: Sendable> {
    private var storage: [Key: Value] = [:]

    func get(_ key: Key) -> Value? { storage[key] }
    func set(_ key: Key, value: Value) { storage[key] = value }
}
```

## 依赖注入 (Dependency Injection)

通过默认参数注入协议 —— 生产环境使用默认实现，测试时注入 mock:

```swift
struct UserService {
    private let repository: any UserRepository

    init(repository: any UserRepository = DefaultUserRepository()) {
        self.repository = repository
    }
}
```

## 参考

关于基于 actor 的持久化模式，请参考 skill: `swift-actor-persistence`。
关于基于协议的 DI 和测试，请参考 skill: `swift-protocol-di-testing`。
