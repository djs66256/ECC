---
description: "扩展通用规则的 Kotlin 模式"
globs: ["**/*.kt", "**/*.kts", "**/build.gradle.kts"]
alwaysApply: false
translated_from: kotlin-patterns.md
translated_at: 2026-06-21
---
# Kotlin 模式

> 本文件在通用模式规则基础上扩展了 Kotlin 专有内容。

## 密封类 (Sealed Classes)

对于穷尽类型层次结构，使用密封类/接口：

```kotlin
sealed class Result<out T> {
    data class Success<T>(val data: T) : Result<T>()
    data class Failure(val error: AppError) : Result<Nothing>()
}
```

## 扩展函数 (Extension Functions)

在不使用继承的情况下添加行为，限定在使用范围内：

```kotlin
fun String.toSlug(): String =
    lowercase().replace(Regex("[^a-z0-9\\s-]"), "").replace(Regex("\\s+"), "-")
```

## 作用域函数 (Scope Functions)

- `let`：转换可空值或作用域结果
- `apply`：配置对象
- `also`：副作用
- 避免嵌套作用域函数

## 依赖注入 (Dependency Injection)

在 Ktor 项目中使用 Koin 进行依赖注入：

```kotlin
val appModule = module {
    single<UserRepository> { ExposedUserRepository(get()) }
    single { UserService(get()) }
}
```

## 参考

查看技能：`kotlin-patterns` 获取全面的 Kotlin 模式，包括协程、DSL 构建器和委托。
