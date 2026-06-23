---
name: swift-protocol-di-testing
description: 基于协议的依赖注入（Protocol-based dependency injection），用于编写可测试的 Swift 代码 —— 通过聚焦的协议和 Swift Testing 来模拟文件系统、网络和外部 API。
metadata:
  origin: ECC
  translated_from: SKILL.md
  translated_at: "2026-06-22"
---

# Swift 基于协议的依赖注入测试（Protocol-Based Dependency Injection for Testing）

将外部依赖（文件系统、网络、iCloud）抽象成小型、聚焦的协议（protocol），从而使 Swift 代码可测试的模式。实现无需 I/O 的确定性测试。

## 何时激活

- 编写访问文件系统、网络或外部 API 的 Swift 代码时
- 需要测试错误处理路径，但又不想触发真实的失败场景时
- 构建需要在不同环境（应用、测试、SwiftUI 预览）中工作的模块时
- 使用 Swift 并发（concurrency）（actor、Sendable）设计可测试架构时

## 核心模式

### 1. 定义小型、聚焦的协议

每个协议只处理一个外部关注点。

```swift
// File system access
public protocol FileSystemProviding: Sendable {
    func containerURL(for purpose: Purpose) -> URL?
}

// File read/write operations
public protocol FileAccessorProviding: Sendable {
    func read(from url: URL) throws -> Data
    func write(_ data: Data, to url: URL) throws
    func fileExists(at url: URL) -> Bool
}

// Bookmark storage (e.g., for sandboxed apps)
public protocol BookmarkStorageProviding: Sendable {
    func saveBookmark(_ data: Data, for key: String) throws
    func loadBookmark(for key: String) throws -> Data?
}
```

### 2. 创建默认（生产环境）实现

```swift
public struct DefaultFileSystemProvider: FileSystemProviding {
    public init() {}

    public func containerURL(for purpose: Purpose) -> URL? {
        FileManager.default.url(forUbiquityContainerIdentifier: nil)
    }
}

public struct DefaultFileAccessor: FileAccessorProviding {
    public init() {}

    public func read(from url: URL) throws -> Data {
        try Data(contentsOf: url)
    }

    public func write(_ data: Data, to url: URL) throws {
        try data.write(to: url, options: .atomic)
    }

    public func fileExists(at url: URL) -> Bool {
        FileManager.default.fileExists(atPath: url.path)
    }
}
```

### 3. 创建用于测试的模拟实现

```swift
public final class MockFileAccessor: FileAccessorProviding, @unchecked Sendable {
    public var files: [URL: Data] = [:]
    public var readError: Error?
    public var writeError: Error?

    public init() {}

    public func read(from url: URL) throws -> Data {
        if let error = readError { throw error }
        guard let data = files[url] else {
            throw CocoaError(.fileReadNoSuchFile)
        }
        return data
    }

    public func write(_ data: Data, to url: URL) throws {
        if let error = writeError { throw error }
        files[url] = data
    }

    public func fileExists(at url: URL) -> Bool {
        files[url] != nil
    }
}
```

### 4. 使用默认参数注入依赖

生产代码使用默认实现；测试时注入模拟（mock）对象。

```swift
public actor SyncManager {
    private let fileSystem: FileSystemProviding
    private let fileAccessor: FileAccessorProviding

    public init(
        fileSystem: FileSystemProviding = DefaultFileSystemProvider(),
        fileAccessor: FileAccessorProviding = DefaultFileAccessor()
    ) {
        self.fileSystem = fileSystem
        self.fileAccessor = fileAccessor
    }

    public func sync() async throws {
        guard let containerURL = fileSystem.containerURL(for: .sync) else {
            throw SyncError.containerNotAvailable
        }
        let data = try fileAccessor.read(
            from: containerURL.appendingPathComponent("data.json")
        )
        // Process data...
    }
}
```

### 5. 使用 Swift Testing 编写测试

```swift
import Testing

@Test("Sync manager handles missing container")
func testMissingContainer() async {
    let mockFileSystem = MockFileSystemProvider(containerURL: nil)
    let manager = SyncManager(fileSystem: mockFileSystem)

    await #expect(throws: SyncError.containerNotAvailable) {
        try await manager.sync()
    }
}

@Test("Sync manager reads data correctly")
func testReadData() async throws {
    let mockFileAccessor = MockFileAccessor()
    mockFileAccessor.files[testURL] = testData

    let manager = SyncManager(fileAccessor: mockFileAccessor)
    let result = try await manager.loadData()

    #expect(result == expectedData)
}

@Test("Sync manager handles read errors gracefully")
func testReadError() async {
    let mockFileAccessor = MockFileAccessor()
    mockFileAccessor.readError = CocoaError(.fileReadCorruptFile)

    let manager = SyncManager(fileAccessor: mockFileAccessor)

    await #expect(throws: SyncError.self) {
        try await manager.sync()
    }
}
```

## 最佳实践

- **单一职责（Single Responsibility）**：每个协议只处理一个关注点 —— 不要创建包含大量方法的"上帝协议（god protocol）"
- **Sendable 一致性（Sendable conformance）**：当协议跨越 actor 边界使用时必须遵循
- **默认参数（Default parameters）**：让生产代码默认使用真实实现；只有测试才需要指定模拟（mock）对象
- **错误模拟（Error simulation）**：在模拟对象中设计可配置的错误属性，用于测试失败路径
- **仅模拟边界（Only mock boundaries）**：模拟外部依赖（文件系统、网络、API），而不是内部类型

## 需避免的反模式

- 创建一个涵盖所有外部访问的单一大型协议
- 模拟没有外部依赖的内部类型
- 使用 `#if DEBUG` 条件编译代替正确的依赖注入（dependency injection）
- 在与 actor 一起使用时忘记添加 `Sendable` 一致性
- 过度设计：如果某个类型没有外部依赖，则不需要为其创建协议

## 何时使用

- 任何涉及文件系统、网络或外部 API 的 Swift 代码
- 测试在真实环境中难以触发的错误处理路径
- 构建需要在应用、测试和 SwiftUI 预览上下文中工作的模块
- 使用 Swift 并发（actor、结构化并发）且需要可测试架构的应用
