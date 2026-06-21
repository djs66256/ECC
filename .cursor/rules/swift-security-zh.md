---
description: "Swift 安全规则，继承通用规则"
globs: ["**/*.swift", "**/Package.swift"]
alwaysApply: false
translated_from: swift-security.md
translated_at: 2026-06-21
---
# Swift 安全 (Swift Security)

> 本文档继承通用安全规则，补充 Swift 专属内容。

## 密钥管理 (Secret Management)

- 对敏感数据（令牌、密码、密钥）使用 **钥匙串服务 (Keychain Services)** —— 切勿使用 `UserDefaults`
- 对环境变量或 `.xcconfig` 文件用于构建时密钥
- 切勿在源码中硬编码密钥 —— 反编译工具可以轻易提取它们

```swift
let apiKey = ProcessInfo.processInfo.environment["API_KEY"]
guard let apiKey, !apiKey.isEmpty else {
    fatalError("API_KEY not configured")
}
```

## 传输安全 (Transport Security)

- 应用传输安全 (ATS) 默认强制执行 —— 请勿禁用它
- 对关键端点使用证书锁定 (certificate pinning)
- 验证所有服务器证书

## 输入验证 (Input Validation)

- 在显示之前对所有用户输入进行清理，以防注入攻击
- 使用带验证的 `URL(string:)`，而非强制解包 (force-unwrapping)
- 在处理之前验证来自外部来源（API、深度链接、剪贴板）的数据
