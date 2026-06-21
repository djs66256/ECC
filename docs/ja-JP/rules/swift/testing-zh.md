---
paths:
  - "**/*.swift"
  - "**/Package.swift"
translated_from: testing.md
translated_at: 2026-06-21
---
# Swift 测试

> 此文件使用 Swift 特定内容扩展了 [common/testing.md](../common/testing.md)。

## 测试框架

新测试使用 **Swift Testing**（`import Testing`）。使用 `@Test` 和 `#expect`：

```swift
@Test("User creation validates email")
func userCreationValidatesEmail() throws {
    #expect(throws: ValidationError.invalidEmail) {
        try User(email: "not-an-email")
    }
}
```

## 测试隔离

每个测试获取新实例 — 通过 `init` 设置，通过 `deinit` 拆卸。测试之间不共享可变状态。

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

关于基于协议的依赖注入和通过 Swift Testing 的 Mock 模式，请参考技能：`swift-protocol-di-testing`。
