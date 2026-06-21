---
inclusion: fileMatch
fileMatchPattern: "*.kt"
description: Kotlin 特定模式、协程、Compose 及 Android/KMP 最佳实践。
translated_from: kotlin-patterns.md
translated_at: 2026-06-21
---

# Kotlin 模式

> 本文档将通用模式扩展至 Kotlin 及 Android/KMP 特定内容。

## 不可变性与空安全 (Immutability & Null Safety)

- 优先使用 `val` 而非 `var` — 默认使用 `val`，仅在需要可变性时使用 `var`
- 使用 `data class` 表示值类型；在公开 API 中使用不可变集合
- 绝不使用 `!!` — 优先使用 `?.`、`?:`、`requireNotNull()` 或 `checkNotNull()`

```kotlin
// 错误
val name = user!!.name

// 正确
val name = user?.name ?: "Unknown"
```

## 密封类型 (Sealed Types)

使用密封类/接口来建模封闭的状态层级结构：

```kotlin
sealed interface UiState<out T> {
    data object Loading : UiState<Nothing>
    data class Success<T>(val data: T) : UiState<T>
    data class Error(val message: String) : UiState<Nothing>
}
```

始终对密封类型使用穷尽式 `when` — 不使用 `else` 分支。

## ViewModel 模式 (ViewModel Pattern)

单一状态对象、事件接收器、单向数据流：

```kotlin
data class ScreenState(
    val items: List<Item> = emptyList(),
    val isLoading: Boolean = false
)

class ScreenViewModel(private val useCase: GetItemsUseCase) : ViewModel() {
    private val _state = MutableStateFlow(ScreenState())
    val state = _state.asStateFlow()

    fun onEvent(event: ScreenEvent) {
        when (event) {
            is ScreenEvent.Load -> load()
            is ScreenEvent.Delete -> delete(event.id)
        }
    }
}
```

## UseCase 模式 (UseCase Pattern)

单一职责、`operator fun invoke`：

```kotlin
class GetItemUseCase(private val repository: ItemRepository) {
    suspend operator fun invoke(id: String): Result<Item> {
        return repository.getById(id)
    }
}
```

## 依赖注入 (Dependency Injection)

优先使用构造器注入。使用 Koin（KMP 平台）或 Hilt（仅 Android）：

```kotlin
// Koin
val dataModule = module {
    single<ItemRepository> { ItemRepositoryImpl(get(), get()) }
    factory { GetItemsUseCase(get()) }
    viewModelOf(::ItemListViewModel)
}
```

## 协程模式 (Coroutine Patterns)

- 在 ViewModel 中使用 `viewModelScope`，使用 `coroutineScope` 进行结构化子任务
- 当子任务失败应相互独立时使用 `supervisorScope`
- 绝不捕获 `CancellationException` — 始终重新抛出

## expect/actual (KMP)

用于平台特定实现：

```kotlin
// commonMain
expect fun platformName(): String

// androidMain
actual fun platformName(): String = "Android"

// iosMain
actual fun platformName(): String = "iOS"
```

## 安全性 (Security)

- 绝不将秘密嵌入 `BuildConfig` 或资源文件中 — 值可从 APK 中提取
- 使用 `EncryptedSharedPreferences` 或 Android KeyStore（Android）、Keychain（iOS）或服务端代理来管理运行时秘密
- 对 Room/SQLDelight 使用参数化查询
- 配置 `network_security_config.xml` 以阻止明文流量

## 测试 (Testing)

- 使用 `kotlin.test` 进行多平台测试，使用 JUnit 进行 Android 特定测试
- 使用 Turbine 测试 Flow 和 StateFlow
- 使用 `runTest` 与 `kotlinx-coroutines-test` 进行协程测试
- 优先使用手写的假实现 (Fakes) 而非模拟框架 (Mocking Frameworks)

```kotlin
@Test
fun `loading state emitted then data`() = runTest {
    val repo = FakeItemRepository()
    val viewModel = ItemListViewModel(GetItemsUseCase(repo))

    viewModel.state.test {
        assertEquals(ItemListState(), awaitItem())
        viewModel.onEvent(ItemListEvent.Load)
        assertTrue(awaitItem().isLoading)
    }
}
```

## 参考 (Reference)

参见 agent：`kotlin-reviewer`、`kotlin-build-resolver`，用于 Kotlin 特定代码审查和构建错误解析。
