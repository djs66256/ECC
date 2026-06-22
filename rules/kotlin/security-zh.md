---
paths:
  - "**/*.kt"
  - "**/*.kts"
translated_from: security.md
translated_at: 2026-06-22
---

# Kotlin 安全规范 (Kotlin Security)

> 本文是对 [common/security.md](../common/security.md) 的扩展，补充了 Kotlin 及 Android/KMP 相关的内容。

## 密钥管理 (Secrets Management)

- 切勿在源代码中硬编码 API 密钥、令牌或凭据
- 使用 `local.properties`（已加入 git 忽略）管理本地开发密钥
- 对发布版本使用由 CI 密钥生成的 `BuildConfig` 字段
- 运行时密钥存储使用 `EncryptedSharedPreferences`（Android）或 Keychain（iOS）

```kotlin
// 错误做法
val apiKey = "sk-abc123..."

// 正确做法 — 从 BuildConfig 获取（构建时生成）
val apiKey = BuildConfig.API_KEY

// 正确做法 — 运行时从安全存储获取
val token = secureStorage.get("auth_token")
```

## 网络安全 (Network Security)

- 仅使用 HTTPS——配置 `network_security_config.xml` 以阻止明文流量
- 对敏感端点使用 OkHttp `CertificatePinner` 或 Ktor 的等效机制进行证书绑定
- 为所有 HTTP 客户端设置超时——切勿使用默认值（可能为无限等待）
- 使用前验证并清理所有服务器响应

```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <base-config cleartextTrafficPermitted="false" />
</network-security-config>
```

## 输入校验 (Input Validation)

- 在处理或发送至 API 之前，验证所有用户输入
- 对 Room/SQLDelight 使用参数化查询——切勿将用户输入拼接到 SQL 中
- 对用户输入中的文件路径进行清理，防止路径遍历攻击

```kotlin
// 错误做法 — SQL 注入
@Query("SELECT * FROM items WHERE name = '$input'")

// 正确做法 — 参数化
@Query("SELECT * FROM items WHERE name = :input")
fun findByName(input: String): List<ItemEntity>
```

## 数据保护 (Data Protection)

- 在 Android 上使用 `EncryptedSharedPreferences` 存储敏感键值数据
- 使用 `@Serializable` 并指定显式字段名——避免泄露内部属性名称
- 不再使用时及时从内存中清除敏感数据
- 对序列化类使用 `@Keep` 或 ProGuard 规则，防止名称混淆

## 身份验证 (Authentication)

- 将令牌存储在安全存储中，而非明文的 SharedPreferences
- 实现令牌刷新机制，正确处理 401/403 响应
- 登出时清除所有认证状态（令牌、缓存用户数据、Cookie）
- 对敏感操作使用生物识别认证（`BiometricPrompt`）

## ProGuard / R8

- 为所有序列化模型（`@Serializable`、Gson、Moshi）保留规则
- 为基于反射的库（Koin、Retrofit）保留规则
- 测试发布版本——混淆可能会静默破坏序列化

## WebView 安全 (WebView Security)

- 除非明确需要，否则禁用 JavaScript：`settings.javaScriptEnabled = false`
- 在 WebView 中加载前验证 URL
- 切勿暴露可访问敏感数据的 `@JavascriptInterface` 方法
- 使用 `WebViewClient.shouldOverrideUrlLoading()` 控制导航
