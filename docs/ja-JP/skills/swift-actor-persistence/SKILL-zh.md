---
name: swift-actor-persistence
description: 使用 Swift actor 实现线程安全的数据持久化——结合内存缓存和文件后备存储，从设计上消除数据竞争。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 用于线程安全持久化的 Swift Actor

使用 Swift 的 actor 构建线程安全的数据持久化层（persistence layer）的模式。结合内存缓存（memory cache）和文件后备存储（file-backed storage），利用 actor 模型在编译时消除数据竞争（data race）。

## 启动条件

* 在 Swift 5.5 及更高版本中构建数据持久化层时
* 需要对共享可变状态进行线程安全访问时
* 希望消除手动同步（锁、DispatchQueue）时
* 构建具有本地存储的离线优先（offline-first）应用时

## 核心模式

### 基于 Actor 的仓库

Actor 模型保证串行化访问——由编译器强制执行，无数据竞争。

```swift
public actor LocalRepository<T: Codable & Identifiable> where T.ID == String {
    private var cache: [String: T] = [:]
    private let fileURL: URL

    public init(directory: URL = .documentsDirectory, filename: String = "data.json") {
        self.fileURL = directory.appendingPathComponent(filename)
        // Synchronous load during init (actor isolation not yet active)
        self.cache = Self.loadSynchronously(from: fileURL)
    }

    // MARK: - Public API

    public func save(_ item: T) throws {
        let previous = cache[item.id]
        cache[item.id] = item
        do {
            try persistToFile()
        } catch {
            // 磁盘写入失败时回滚缓存以保持一致性
            cache[item.id] = previous
            throw error
        }
    }

    public func delete(_ id: String) throws {
        let previous = cache[id]
        cache[id] = nil
        do {
            try persistToFile()
        } catch {
            // 磁盘写入失败时回滚缓存以保持一致性
            cache[id] = previous
            throw error
        }
    }

    public func find(by id: String) -> T? {
        cache[id]
    }

    public func loadAll() -> [T] {
        Array(cache.values)
    }

    // MARK: - Private

    private func persistToFile() throws {
        let data = try JSONEncoder().encode(Array(cache.values))
        try data.write(to: fileURL, options: .atomic)
    }

    private static func loadSynchronously(from url: URL) -> [String: T] {
        guard let data = try? Data(contentsOf: url),
              let items = try? JSONDecoder().decode([T].self, from: data) else {
            return [:]
        }
        return Dictionary(uniqueKeysWithValues: items.map { ($0.id, $0) })
    }
}
```

### 使用方法

由于 Actor 的隔离机制，所有调用自动变为异步：

```swift
let repository = LocalRepository<Question>()

// Read — fast O(1) lookup from in-memory cache
let question = await repository.find(by: "q-001")
let allQuestions = await repository.loadAll()

// Write — updates cache and persists to file atomically
try await repository.save(newQuestion)
try await repository.delete("q-001")
```

### 与 @Observable ViewModel 的组合使用

```swift
@Observable
final class QuestionListViewModel {
    private(set) var questions: [Question] = []
    private let repository: LocalRepository<Question>

    init(repository: LocalRepository<Question> = LocalRepository()) {
        self.repository = repository
    }

    func load() async {
        questions = await repository.loadAll()
    }

    func add(_ question: Question) async throws {
        try await repository.save(question)
        questions = await repository.loadAll()
    }
}
```

## 重要的设计决策

| 决策 | 理由 |
|----------|-----------|
| 使用 Actor（而非 class + 锁） | 编译器强制保证线程安全，无需手动同步 |
| 内存缓存 + 文件持久化 | 从缓存快速读取，向磁盘持久写入 |
| 初始化时同步加载 | 避免异步初始化的复杂性 |
| 以 ID 为键的字典 | 通过标识符实现 O(1) 查找 |
| 泛型 `Codable & Identifiable` | 适用于任何模型类型，可复用 |
| 原子文件写入（`.atomic`） | 防止崩溃时的部分写入 |

## 最佳实践

* **跨越 Actor 边界的所有数据使用 `Sendable` 类型**
* **最小化 Actor 的公开接口**——仅暴露领域操作，而非持久化细节
* **使用 `.atomic` 写入**——防止写入过程中应用崩溃导致数据损坏
* **在 `init` 中同步加载**——对于本地文件，异步初始化器带来的复杂度远超过其微小的收益
* **与 `@Observable` ViewModel 结合使用**——实现响应式 UI 更新

## 应避免的反模式

* 在 Swift 新的并发代码中使用 `DispatchQueue` 或 `NSLock` 替代 Actor
* 将内部缓存字典暴露给外部调用方
* 初始化后允许外部修改文件 URL（应仅在初始化时设置）
* 忘记所有 Actor 方法调用都需要 `await`——调用方需要处理异步上下文
* 使用 `nonisolated` 绕过 Actor 隔离（本末倒置）

## 使用场景

* iOS/macOS 应用的本地数据存储（用户数据、设置、缓存内容）
* 离线优先（offline-first）架构，稍后与服务器同步
* 应用多个部分并发访问的共享可变状态
* 将基于 `DispatchQueue` 的传统线程安全机制迁移到现代 Swift 并发处理
