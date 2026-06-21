---
paths:
  - "**/*.kt"
  - "**/*.kts"
translated_from: coding-style.md
translated_at: 2026-06-21
---
# Kotlin 编码风格 (Kotlin Coding Style)

> 此文件是对 [common/coding-style.md](../common/coding-style.md) 的扩展，增加了 Kotlin 特定的内容。

## 格式化 (Formatting)

- 使用 **ktlint** 或 **Detekt** 强制执行代码风格
- 遵循官方 Kotlin 代码风格（在 `gradle.properties` 中设置 `kotlin.code.style=official`）

## 不可变性 (Immutability)

- 优先使用 `val` 而非 `var` — 默认使用 `val`，仅在需要可变性时使用 `var`
- 值类型使用 `data class`；公开 API 使用不可变集合（`List`、`Map`、`Set`）
- 状态更新采用写时复制：`state.copy(field = newValue)`

## 命名 (Naming)

遵循 Kotlin 惯例：
- `camelCase` — 函数和属性
- `PascalCase` — 类、接口、对象、类型别名
- `SCREAMING_SNAKE_CASE` — 常量（`const val` 或 `@JvmStatic`）
- 接口前缀根据行为命名，不使用 `I`：使用 `Clickable` 而非 `IClickable`

## 空安全 (Null Safety)

- 不使用 `!!` — 优先使用 `?.`、`?:`、`requireNotNull()` 或 `checkNotNull()`
- 作用域内的空安全操作使用 `?.let {}`
- 对于可能没有合理结果的函数，返回可空类型

```kotlin
// 不好的做法 (BAD)
val name = user!!.name

// 好的做法 (GOOD)
val name = user?.name ?: "Unknown"
val name = requireNotNull(user) { "User must be set before accessing name" }.name
```

## 密封类型 (Sealed Types)

使用密封类/接口对封闭的状态层次结构进行建模：

```kotlin
sealed interface UiState<out T> {
    data object Loading : UiState<Nothing>
    data class Success<T>(val data: T) : UiState<T>
    data class Error(val message: String) : UiState<Nothing>
}
```

对于密封类型，始终使用穷尽的 `when` 表达式 — 不使用 `else` 分支。

## 扩展函数 (Extension Functions)

使用扩展函数进行工具操作，但需保持可发现性：
- 文件名以接收器类型命名（如 `StringExt.kt`、`FlowExt.kt`）
- 限定作用域 — 不要为 `Any` 或过于通用的类型添加扩展

## 作用域函数 (Scope Functions)

使用适当的作用域函数：
- `let` — 空检查 + 转换：`user?.let { greet(it) }`
- `run` — 使用接收器计算结果：`service.run { fetch(config) }`
- `apply` — 对象配置：`builder.apply { timeout = 30 }`
- `also` — 副作用：`result.also { log(it) }`
- 避免深层嵌套作用域函数（最多2层）

## 错误处理 (Error Handling)

- 使用 `Result<T>` 或自定义密封类型
- 包装可能抛出异常的代码时使用 `runCatching {}`
- 绝不捕获 `CancellationException` — 始终重新抛出
- 不要将 `try-catch` 用于控制流

```kotlin
// 不好的做法 — 使用异常控制流
val user = try { repository.getUser(id) } catch (e: NotFoundException) { null }

// 好的做法 — 返回可空类型
val user: User? = repository.findUser(id)
```
