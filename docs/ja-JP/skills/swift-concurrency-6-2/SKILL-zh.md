---
name: swift-concurrency-6-2
description: Swift 6.2 的可访问并发——默认单线程，@concurrent 用于显式后台卸载，隔离一致性（isolated conformance）用于 MainActor 类型。
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Swift 6.2 可访问并发

采用 Swift 6.2 并发模式的代码，默认在单线程上执行，并发操作需显式引入。在不牺牲性能的前提下，消除了常见的数据竞争（data race）错误。

## 启用条件

* 将 Swift 5.x 或 6.0/6.1 项目迁移到 Swift 6.2 时
* 解决数据竞争安全性的编译器错误时
* 设计基于 MainActor 的应用架构时
* 将 CPU 密集型处理卸载到后台线程时
* 为 MainActor 隔离的类型实现协议一致性（protocol conformance）时
* 在 Xcode 26 中启用"可访问并发"构建设置时

## 核心问题：隐式后台卸载

在 Swift 6.1 及更早版本中，异步函数会隐式卸载到后台线程，即使是看起来安全的代码也可能导致数据竞争错误：

```swift
// Swift 6.1: 错误
@MainActor
final class StickerModel {
    let photoProcessor = PhotoProcessor()

    func extractSticker(_ item: PhotosPickerItem) async throws -> Sticker? {
        guard let data = try await item.loadTransferable(type: Data.self) else { return nil }

        // Error: 传递 'self.photoProcessor' 存在数据竞争风险
        return await photoProcessor.extractSticker(data: data, with: item.itemIdentifier)
    }
}
```

Swift 6.2 修复了这个问题：异步函数默认停留在调用方所在的同一个 Actor 上。

```swift
// Swift 6.2: 通过 — async 停留在 MainActor 上，无数据竞争
@MainActor
final class StickerModel {
    let photoProcessor = PhotoProcessor()

    func extractSticker(_ item: PhotosPickerItem) async throws -> Sticker? {
        guard let data = try await item.loadTransferable(type: Data.self) else { return nil }
        return await photoProcessor.extractSticker(data: data, with: item.itemIdentifier)
    }
}
```

## 核心模式——隔离一致性 (Isolated Conformance)

MainActor 类型现在可以安全地遵循非隔离协议：

```swift
protocol Exportable {
    func export()
}

// Swift 6.1: 错误 — 跨界进入 main actor 隔离代码
// Swift 6.2: 通过，使用隔离一致性
extension StickerModel: @MainActor Exportable {
    func export() {
        photoProcessor.exportAsPNG()
    }
}
```

编译器确保该一致性仅在 MainActor 上使用：

```swift
// 通过 — ImageExporter 也是 @MainActor
@MainActor
struct ImageExporter {
    var items: [any Exportable]

    mutating func add(_ item: StickerModel) {
        items.append(item)  // 安全：相同的 actor 隔离
    }
}

// 错误 — 非隔离上下文无法使用 MainActor 一致性
nonisolated struct ImageExporter {
    var items: [any Exportable]

    mutating func add(_ item: StickerModel) {
        items.append(item)  // Error: 此处不能使用 Main actor 隔离的一致性
    }
}
```

## 核心模式——全局变量与静态变量

使用 MainActor 保护全局/静态状态：

```swift
// Swift 6.1: 错误 — 非 Sendable 类型可能存在共享可变状态
final class StickerLibrary {
    static let shared: StickerLibrary = .init()  // Error
}

// 修复：添加 @MainActor 注解
@MainActor
final class StickerLibrary {
    static let shared: StickerLibrary = .init()  // OK
}
```

### MainActor 默认推断模式

Swift 6.2 引入了默认推断 MainActor 的模式——无需手动注解：

```swift
// 启用 MainActor 默认推断后：
final class StickerLibrary {
    static let shared: StickerLibrary = .init()  // 隐式 @MainActor
}

final class StickerModel {
    let photoProcessor: PhotoProcessor
    var selection: [PhotosPickerItem]  // 隐式 @MainActor
}

extension StickerModel: Exportable {  // 隐式 @MainActor 一致性
    func export() {
        photoProcessor.exportAsPNG()
    }
}
```

该模式为自愿启用，推荐用于应用、脚本及其他可执行目标。

## 核心模式——使用 @concurrent 进行后台处理

当确实需要真正的并行处理时，使用 `@concurrent` 显式卸载：

> **重要：** 此示例需要启用"可访问并发"构建设置——SE-0466（MainActor 默认隔离）和 SE-0461（默认非隔离非发送）。启用这些设置后，`extractSticker` 将停留在调用方的 Actor 上，对可变状态的访问变得安全。**未启用这些设置时，此代码存在数据竞争**——编译器会标记出来。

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

    // 将耗时操作卸载到并发线程池
    @concurrent
    static func extractSubject(from data: Data) async -> Sticker { /* ... */ }
}

// 调用方需要使用 await
let processor = PhotoProcessor()
processedPhotos[item.id] = await processor.extractSticker(data: data, with: item.id)
```

使用 `@concurrent` 需要：

1. 将容器类型标记为 `nonisolated`
2. 为函数添加 `@concurrent`
3. 如果函数还不是异步的，添加 `async`
4. 在调用方添加 `await`

## 关键设计决策

| 决策 | 理由 |
|----------|-----------|
| 默认单线程 | 最自然的代码没有数据竞争。并发是自愿启用的 |
| 异步函数停留在调用方的 Actor 上 | 消除导致数据竞争错误的隐式卸载 |
| 隔离一致性 (Isolated Conformance) | MainActor 类型无需不安全的变通方法即可遵循协议 |
| 通过 `@concurrent` 显式选择加入 | 后台执行是有意的性能选择，而非偶然行为 |
| MainActor 默认推断 | 减少应用目标中样板化的 `@MainActor` 注解 |
| 自愿启用 | 非破坏性迁移路径——逐步启用功能 |

## 迁移步骤

1. **在 Xcode 中启用**：构建设置的 Swift Compiler > Concurrency 部分
2. **在 SPM 中启用**：在包清单中使用 `SwiftSettings` API
3. **使用迁移工具**：通过 swift.org/migration 进行自动代码更改
4. **从 MainActor 默认开始**：启用应用目标的推断模式
5. **在需要的地方添加 `@concurrent`**：先进行性能分析，再卸载热点路径
6. **彻底测试**：数据竞争问题将变为编译时错误

## 最佳实践

* **从 MainActor 开始** —— 先编写单线程代码，再后续优化
* **仅为 CPU 密集型处理使用 `@concurrent`** —— 图像处理、压缩、复杂计算
* **主要为单线程的应用目标启用 MainActor 推断模式**
* **在卸载前进行性能分析** —— 使用 Instruments 找到真正的瓶颈
* **使用 MainActor 保护全局变量** —— 全局/静态可变状态需要 Actor 隔离
* **使用隔离一致性而非 `nonisolated` 变通方法或 `@Sendable` 包装器**
* **逐步迁移** —— 在构建设置中一次只启用一个功能

## 应避免的反模式

* 对所有异步函数应用 `@concurrent`（大多数不需要后台执行）
* 在不理解隔离的情况下使用 `nonisolated` 来压制编译器错误
* 在 Actor 能提供相同安全性的场合保留传统的 `DispatchQueue` 模式
* 在并发相关的 Foundation Models 代码中跳过 `model.availability` 检查
* 与编译器对抗——如果报告了数据竞争，说明代码确实存在并发问题
* 假设所有异步代码都在后台执行（Swift 6.2 默认：停留在调用方的 Actor 上）

## 使用场景

* 所有新的 Swift 6.2+ 项目（"可访问并发"是推荐的默认设置）
* 将现有应用从 Swift 5.x 或 6.0/6.1 的并发模型迁移时
* 在采用 Xcode 26 过程中解决数据竞争安全性的编译器错误时
* 构建以 MainActor 为核心的应用架构时（大多数 UI 应用）
* 性能优化——将特定的重量级计算卸载到后台时
