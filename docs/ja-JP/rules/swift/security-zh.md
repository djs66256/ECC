---
paths:
  - "**/*.swift"
  - "**/Package.swift"
translated_from: security.md
translated_at: 2026-06-21
---
# Swift 安全

> 此文件使用 Swift 特定内容扩展了 [common/security.md](../common/security.md)。

## 密钥管理

- 对机密数据（令牌、密码、密钥）使用 **Keychain Services** — 不要使用 `UserDefaults`
- 构建时使用环境变量或 `.xcconfig` 文件处理密钥
- 不要将密钥硬编码在源代码中 — 反编译工具可轻松提取

```swift
let apiKey = ProcessInfo.processInfo.environment["API_KEY"]
guard let apiKey, !apiKey.isEmpty else {
    fatalError("API_KEY not configured")
}
```

## 传输安全

- App Transport Security (ATS) 默认强制启用 — 请勿禁用它
- 对关键端点使用证书固定 (Certificate Pinning)
- 验证所有服务器证书

## 输入验证

- 在显示前清理所有用户输入以防止注入攻击
- 使用带验证的 `URL(string:)` 而非强制解包
- 在处理之前，验证来自外部来源（API、深度链接、剪贴板）的数据
