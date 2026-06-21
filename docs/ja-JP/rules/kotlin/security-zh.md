---
paths:
  - "**/*.kt"
  - "**/*.kts"
translated_from: security.md
translated_at: 2026-06-21
---

# Kotlin 安全性

> 此文件使用 Kotlin 及 Android/KMP 专属内容扩展了 [common/security.md](../common/security.md)。

## 密钥管理

- 不要将 API 密钥、令牌、凭证硬编码到源代码中
- 本地开发密钥使用 `local.properties`（git 忽略）
- 发布构建使用从 CI 密钥生成的 `BuildConfig` 字段
- 运行时密钥存储使用 `EncryptedSharedPreferences`（Android）或 Keychain（iOS）

```kotlin
// 错误做法
val apiKey = "sk-abc123..."

// 正确做法 — 从 BuildConfig 获取（构建时生成）
val apiKey = BuildConfig.API_KEY

// 正确做法 — 运行时从安全存储获取
val token = secureStorage.get("auth_token")
```

## 网络安全

- 仅使用 HTTPS — 配置 `network_security_config.xml` 以阻止明文流量
- 对敏感端点使用 OkHttp 的 `CertificatePinner` 或 Ktor 等效机制执行证书锁定
- 为所有 HTTP 客户端设置超时 — 不要保留默认值（可能为无限）
- 在使用前验证并清理所有服务器响应

```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <base-config cleartextTrafficPermitted="false" />
</network-security-config>
```

## 输入验证

- 在处理或发送至 API 前验证所有用户输入
- 对 Room/SQLDelight 使用参数化查询 — 不要将用户输入拼接到 SQL 中
- 清理用户输入的文件路径以防止路径遍历

```kotlin
// 错误做法 — SQL 注入
@Query("SELECT * FROM items WHERE name = '$input'")

// 正确做法 — 参数化
@Query("SELECT * FROM items WHERE name = :input")
fun findByName(input: String): List<ItemEntity>
```

## 数据保护

- 在 Android 上，对高敏感性键值数据使用 `EncryptedSharedPreferences`
- 使用带有显式字段名的 `@Serializable` — 不要泄露内部属性名
- 不再需要时从内存中清除敏感数据
- 使用 `@Keep` 或 ProGuard 规则以防止序列化类名称混淆

## 认证

- 将令牌存储在安全存储中，而非纯文本 SharedPreferences
- 实现带有适当 401/403 处理的令牌刷新机制
- 登出时清除所有认证状态（令牌、缓存的用户数据、Cookie）
- 对敏感操作使用生物识别认证（`BiometricPrompt`）

## ProGuard / R8

- 所有序列化模型（`@Serializable`、Gson、Moshi）的 Keep 规则
- 基于反射的库（Koin、Retrofit）的 Keep 规则
- 测试发布构建 — 混淆可能会静默破坏序列化

## WebView 安全性

- 除非明确需要，否则禁用 JavaScript: `settings.javaScriptEnabled = false`
- 在加载到 WebView 前验证 URL
- 不要公开访问敏感数据的 `@JavascriptInterface` 方法
- 使用 `WebViewClient.shouldOverrideUrlLoading()` 控制导航
