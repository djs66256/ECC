---
paths:
  - "**/*.swift"
  - "**/Package.swift"
translated_from: testing.md
translated_at: 2026-06-22
---

# Swift 测试 (Swift Testing)

> 本文档是对 [common/testing.md](../common/testing.md) 的扩展，补充了 Swift 专属内容。

## 框架

新测试使用 **Swift 测试 (Swift Testing)**（`import Testing`）。使用 `@Test` 和 `#expect`：

```swift
@Test("User creation validates email")
func userCreationValidatesEmail() throws {
    #expect(throws: ValidationError.invalidEmail) {
        try User(email: "not-an-email")
    }
}
```

## 测试隔离

每个测试获得一个全新的实例——在 `init` 中设置，在 `deinit` 中清理。测试之间不共享可变状态。

## 参数化测试

```swift
@Test("Validates formats", arguments: ["json", "xml", "csv"])
func validatesFormat(format: String) throws {
    let parser = try Parser(format: format)
    #expect(parser.isValid)
}
```

## 覆盖率

```bash
swift test --enable-code-coverage
```

## 参考

参见 skill：`swift-protocol-di-testing`，了解基于协议的依赖注入和使用 Swift 测试 (Swift Testing) 的模拟模式。
