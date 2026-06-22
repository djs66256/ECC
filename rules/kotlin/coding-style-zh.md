---
paths:
  - "**/*.kt"
  - "**/*.kts"
translated_from: coding-style.md
translated_at: 2026-06-22
---
# Kotlin 编码风格

> 本文以 Kotlin 专属内容扩展了 [common/coding-style.md](../common/coding-style.md)。

## 格式化

- 使用 **ktlint** 或 **Detekt** 进行风格检查
- 采用官方 Kotlin 代码风格（在 `gradle.properties` 中设置 `kotlin.code.style=official`）

## 不可变性

- 优先使用 `val` 而非 `var` — 默认使用 `val`，仅在需要修改时使用 `var`
- 对值类型使用 `data class`；在公开 API 中使用不可变集合（`List`、`Map`、`Set`）
- 状态更新采用写时复制：`state.copy(field = newValue)`

## 命名

遵循 Kotlin 惯例：
- 函数和属性使用 `camelCase`
- 类、接口、对象和类型别名使用 `PascalCase`
- 常量使用 `SCREAMING_SNAKE_CASE`（`const val` 或 `@JvmStatic`）
- 接口以前缀描述行为，而非 `I`：使用 `Clickable` 而非 `IClickable`

## 空安全

- 绝不使用 `!!` — 优先使用 `?.`、`?:`、`requireNotNull()` 或 `checkNotNull()`
- 使用 `?.let {}` 进行作用域内的空安全操作
- 当函数可能没有结果时，返回可空类型

```kotlin
// 不好的做法
val name = user!!.name

// 好的做法
val name = user?.name ?: "Unknown"
val name = requireNotNull(user) { "访问名称前必须设置 User" }.name
```

## 密封类型

使用密封类/接口对封闭的状态层级进行建模：

```kotlin
sealed interface UiState<out T> {
    data object Loading : UiState<Nothing>
    data class Success<T>(val data: T) : UiState<T>
    data class Error(val message: String) : UiState<Nothing>
}
```

对密封类型始终使用穷尽的 `when` — 不要使用 `else` 分支。

## 扩展函数

使用扩展函数实现工具操作，但保持其可发现性：
- 放置在以接收者类型命名的文件中（`StringExt.kt`、`FlowExt.kt`）
- 控制作用域范围 — 不要向 `Any` 或过于通用的类型添加扩展

## 作用域函数

选择正确的作用域函数：
- `let` — 空检查 + 转换：`user?.let { greet(it) }`
- `run` — 使用接收者计算结果：`service.run { fetch(config) }`
- `apply` — 配置对象：`builder.apply { timeout = 30 }`
- `also` — 执行副作用：`result.also { log(it) }`
- 避免作用域函数深度嵌套（最多 2 层）

## 错误处理

- 使用 `Result<T>` 或自定义密封类型
- 使用 `runCatching {}` 包装可能抛出异常的代码
- 绝不捕获 `CancellationException` — 始终重新抛出
- 避免使用 `try-catch` 进行控制流

```kotlin
// 不好的做法 — 使用异常进行控制流
val user = try { repository.getUser(id) } catch (e: NotFoundException) { null }

// 好的做法 — 返回可空类型
val user: User? = repository.findUser(id)
```
