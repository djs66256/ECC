---
description: "Kotlin 安全规则，扩展通用规则"
globs: ["**/*.kt", "**/*.kts", "**/build.gradle.kts"]
alwaysApply: false
translated_from: kotlin-security.md
translated_at: 2026-06-21
---
# Kotlin 安全 (Kotlin Security)

> 本文使用 Kotlin 专属内容扩展通用安全规则。

## 密钥管理 (Secret Management)

```kotlin
val apiKey = System.getenv("API_KEY")
    ?: throw IllegalStateException("API_KEY not configured")
```

## SQL 注入防护 (SQL Injection Prevention)

始终使用 Exposed 的参数化查询：

```kotlin
// 正确：通过 Exposed DSL 参数化
UsersTable.selectAll().where { UsersTable.email eq email }

// 错误：在原始 SQL 中使用字符串插值
exec("SELECT * FROM users WHERE email = '$email'")
```

## 身份认证 (Authentication)

使用 Ktor 的 Auth 插件搭配 JWT：

```kotlin
install(Authentication) {
    jwt("jwt") {
        verifier(
            JWT.require(Algorithm.HMAC256(secret))
                .withAudience(audience)
                .withIssuer(issuer)
                .build()
        )
        validate { credential ->
            val payload = credential.payload
            if (payload.audience.contains(audience) &&
                payload.issuer == issuer &&
                payload.subject != null) {
                JWTPrincipal(payload)
            } else {
                null
            }
        }
    }
}
```

## 空安全即安全 (Null Safety as Security)

Kotlin 的类型系统可防止与空值相关的漏洞——请避免使用 `!!` 以保持这一保证。
