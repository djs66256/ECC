---
name: swift-concurrency-6-2
description: Swift 6.2 易用并发（Approachable Concurrency）——默认单线程执行，@concurrent 用于显式后台卸载，为 MainActor 类型提供隔离遵循（isolated conformances）。
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# Swift 6.2 易用并发（Approachable Concurrency）

采用 Swift 6.2 并发模型（concurrency model）的模式，代码默认单线程执行，并发显式引入。在不牺牲性能的前提下消除常见的数据竞争（data-race）错误。

## 何时启用（When to Activate）

- 将 Swift 5.x 或 6.0/6.1 项目迁移到 Swift 6.2
- 解决数据竞争安全（data-race safety）编译器错误
- 设计基于 MainActor 的应用架构
- 将 CPU 密集型任务卸载到后台线程
- 在 MainActor 隔离类型上实现协议遵循（protocol conformances）
- 在 Xcode 26 中启用易用并发构建设置

## 核心问题：隐式后台卸载（Implicit Background Offloading）

在 Swift 6.1 及更早版本中，异步函数可能会被隐式卸载到后台线程，即使在看似安全的代码中也会导致数据竞争错误：

```swift
// Swift 6.1: ERROR
@MainActor
final class StickerModel {
    let photoProcessor = PhotoProcessor()

    func extractSticker(_ item: PhotosPickerItem) async throws -> Sticker? {
        guard let data = try await item.loadTransferable(type: Data.self) else { return nil }

        // Error: Sending 'self.photoProcessor' risks causing data races
        return await photoProcessor.extractSticker(data: data, with: item.itemIdentifier)
    }
}
```

Swift 6.2 修复了这一问题：异步函数默认停留在调用方 Actor 上执行。

```swift
// Swift 6.2: OK — async stays on MainActor, no data race
@MainActor
final class StickerModel {
    let photoProcessor = PhotoProcessor()

    func extractSticker(_ item: PhotosPickerItem) async throws -> Sticker? {
        guard let data = try await item.loadTransferable(type: Data.self) else { return nil }
        return await photoProcessor.extractSticker(data: data, with: item.itemIdentifier)
    }
}
```

## 核心模式——隔离遵循（Isolated Conformances）

MainActor 类型现在可以安全地遵循非隔离协议（non-isolated protocols）：

```swift
protocol Exportable {
    func export()
}

// Swift 6.1: ERROR — crosses into main actor-isolated code
// Swift 6.2: OK with isolated conformance
extension StickerModel: @MainActor Exportable {
    func export() {
        photoProcessor.exportAsPNG()
    }
}
```

编译器确保该遵循仅在 MainActor 上使用：

```swift
// OK — ImageExporter is also @MainActor
@MainActor
struct ImageExporter {
    var items: [any Exportable]

    mutating func add(_ item: StickerModel) {
        items.append(item)  // Safe: same actor isolation
    }
}

// ERROR — nonisolated context can't use MainActor conformance
nonisolated struct ImageExporter {
    var items: [any Exportable]

    mutating func add(_ item: StickerModel) {
        items.append(item)  // Error: Main actor-isolated conformance cannot be used here
    }
}
```

## 核心模式——全局变量与静态变量（Global and Static Variables）

使用 MainActor 保护全局/静态状态（global/static state）：

```swift
// Swift 6.1: ERROR — non-Sendable type may have shared mutable state
final class StickerLibrary {
    static let shared: StickerLibrary = .init()  // Error
}

// Fix: Annotate with @MainActor
@MainActor
final class StickerLibrary {
    static let shared: StickerLibrary = .init()  // OK
}
```

### MainActor 默认推断模式（MainActor Default Inference Mode）

Swift 6.2 引入了一种默认推断 MainActor 的模式——无需手动标注：

```swift
// With MainActor default inference enabled:
final class StickerLibrary {
    static let shared: StickerLibrary = .init()  // Implicitly @MainActor
}

final class StickerModel {
    let photoProcessor: PhotoProcessor
    var selection: [PhotosPickerItem]  // Implicitly @MainActor
}

extension StickerModel: Exportable {  // Implicitly @MainActor conformance
    func export() {
        photoProcessor.exportAsPNG()
    }
}
```

此模式为可选启用，推荐用于应用、脚本及其他可执行目标（executable targets）。

## 核心模式——用于后台任务的 @concurrent

当需要真正的并行（parallelism）时，使用 `@concurrent` 显式卸载：

> **重要提示：** 此示例需要启用易用并发构建设置——SE-0466（MainActor 默认隔离）和 SE-0461（NonisolatedNonsendingByDefault）。启用后，`extractSticker` 保留在调用方的 Actor 上，使得可变状态（mutable state）访问变得安全。**未启用这些设置时，此代码存在数据竞争**——编译器会标记它。

```swift
nonisolated final class PhotoProcessor {
    private var cachedStickers: [String: Sticker] = [:]

    func extractSticker(data: Data, with id: String) async -> Sticker {
        if let sticker = cachedStickers[id] {
            return sticker
        }

        let sticker = await Self.extractSubject(from: data)
        cachedStickers[id] = sticker
        return sticker
    }

    // Offload expensive work to concurrent thread pool
    @concurrent
    static func extractSubject(from data: Data) async -> Sticker { /* ... */ }
}

// Callers must await
let processor = PhotoProcessor()
processedPhotos[item.id] = await processor.extractSticker(data: data, with: item.id)
```

使用 `@concurrent`：
1. 将包含类型标记为 `nonisolated`
2. 在函数上添加 `@concurrent`
3. 如果尚未异步，添加 `async`
4. 在调用处添加 `await`

## 关键设计决策（Key Design Decisions）

| 决策 | 理由 |
|----------|-----------|
| 默认单线程 | 大多数自然编写的代码是无数据竞争的；并发是可选加入的 |
| 异步停留在调用方 Actor | 消除了导致数据竞争错误的隐式卸载 |
| 隔离遵循 | MainActor 类型可以遵循协议而无需不安全的变通方案 |
| `@concurrent` 显式选择加入 | 后台执行是刻意的性能选择，而非偶然发生 |
| MainActor 默认推断 | 减少应用目标的样板 `@MainActor` 标注 |
| 可选启用 | 非破坏性迁移路径（Non-breaking migration path）——逐步启用功能 |

## 迁移步骤（Migration Steps）

1. **在 Xcode 中启用**：构建设置中的 Swift Compiler > Concurrency 部分
2. **在 SPM 中启用**：在包清单中使用 `SwiftSettings` API
3. **使用迁移工具**：通过 swift.org/migration 自动修改代码
4. **从 MainActor 默认值开始**：为应用目标启用推断模式
5. **在需要处添加 `@concurrent`**：先分析性能，再卸载热点路径
6. **彻底测试**：数据竞争问题变为编译时错误

## 最佳实践（Best Practices）

- **从 MainActor 开始**——先编写单线程代码，后续再优化
- **仅在 CPU 密集型任务中使用 `@concurrent`**——图像处理、压缩、复杂计算
- **启用 MainActor 推断模式**用于主要单线程的应用目标
- **卸载前先分析性能**——使用 Instruments 查找实际瓶颈
- **使用 MainActor 保护全局变量**——全局/静态可变状态需要 Actor 隔离
- **使用隔离遵循**而非 `nonisolated` 变通方案或 `@Sendable` 包装器
- **逐步迁移**——在构建设置中逐个启用功能

## 应避免的反模式（Anti-Patterns to Avoid）

- 对每个异步函数都应用 `@concurrent`（大多数不需要后台执行）
- 在不理解隔离的情况下使用 `nonisolated` 来抑制编译器错误
- 在 Actor 提供相同安全性时仍保留旧的 `DispatchQueue` 模式
- 在并发相关的 Foundation Models 代码中跳过 `model.availability` 检查
- 与编译器对抗——如果它报告数据竞争，代码确实存在并发问题
- 假设所有异步代码都在后台运行（Swift 6.2 默认行为：停留在调用方 Actor）

## 何时使用（When to Use）

- 所有新的 Swift 6.2+ 项目（易用并发是推荐的默认模式）
- 从 Swift 5.x 或 6.0/6.1 并发迁移现有应用
- 在采用 Xcode 26 时解决数据竞争安全编译器错误
- 构建以 MainActor 为中心的应用架构（大多数 UI 应用）
- 性能优化——将特定的繁重计算卸载到后台
