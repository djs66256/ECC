---
paths:
  - "**/*.swift"
  - "**/Package.swift"
translated_from: security.md
translated_at: 2026-06-22
---
# Swift 安全 (Swift Security)

> 本文档在 [通用/安全](../common/security.md) 的基础上补充 Swift 专属内容。

## 密钥管理 (Secret Management)

- 使用 **Keychain Services** 存储敏感数据（令牌、密码、密钥）—— 绝不要用 `UserDefaults`
- 使用环境变量或 `.xcconfig` 文件管理构建时密钥
- 切勿在源代码中硬编码密钥 —— 反编译工具可以轻易提取它们

```swift
let apiKey = ProcessInfo.processInfo.environment["API_KEY"]
guard let apiKey, !apiKey.isEmpty else {
    fatalError("API_KEY not configured")
}
```

## 传输安全 (Transport Security)

- 应用传输安全 (ATS) 默认启用 —— 不要禁用它
- 对关键端点使用证书固定（certificate pinning）
- 验证所有服务器证书

## 输入验证 (Input Validation)

- 在显示前对所有用户输入进行清理，以防止注入攻击
- 使用带验证的 `URL(string:)`，而非强制解包（force-unwrapping）
- 在处理前验证来自外部来源（API、深度链接、剪贴板）的数据
