---
paths:
  - "**/*.kt"
  - "**/*.kts"
translated_from: patterns.md
translated_at: 2026-06-22
---
# Kotlin 模式

> 本文扩展了 [common/patterns.md](../common/patterns.md) 中与 Kotlin 及 Android/KMP 相关的内容。

## 依赖注入 (Dependency Injection)

优先使用构造函数注入。推荐 Koin（KMP）或 Hilt（仅限 Android）：

```kotlin
// Koin — 声明模块
val dataModule = module {
    single<ItemRepository> { ItemRepositoryImpl(get(), get()) }
    factory { GetItemsUseCase(get()) }
    viewModelOf(::ItemListViewModel)
}

// Hilt — 注解
@HiltViewModel
class ItemListViewModel @Inject constructor(
    private val getItems: GetItemsUseCase
) : ViewModel()
```

## ViewModel 模式 (ViewModel Pattern)

单一状态对象、事件汇（event sink）、单向数据流：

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

## 仓库模式 (Repository Pattern)

- `suspend` 函数返回 `Result<T>` 或自定义错误类型
- 响应式流使用 `Flow`
- 协调本地与远程数据源

```kotlin
interface ItemRepository {
    suspend fun getById(id: String): Result<Item>
    suspend fun getAll(): Result<List<Item>>
    fun observeAll(): Flow<List<Item>>
}
```

## 用例模式 (UseCase Pattern)

单一职责，使用 `operator fun invoke`：

```kotlin
class GetItemUseCase(private val repository: ItemRepository) {
    suspend operator fun invoke(id: String): Result<Item> {
        return repository.getById(id)
    }
}

class GetItemsUseCase(private val repository: ItemRepository) {
    suspend operator fun invoke(): Result<List<Item>> {
        return repository.getAll()
    }
}
```

## expect/actual（KMP）

用于平台特定实现：

```kotlin
// commonMain
expect fun platformName(): String
expect class SecureStorage {
    fun save(key: String, value: String)
    fun get(key: String): String?
}

// androidMain
actual fun platformName(): String = "Android"
actual class SecureStorage {
    actual fun save(key: String, value: String) { /* EncryptedSharedPreferences */ }
    actual fun get(key: String): String? = null /* ... */
}

// iosMain
actual fun platformName(): String = "iOS"
actual class SecureStorage {
    actual fun save(key: String, value: String) { /* Keychain */ }
    actual fun get(key: String): String? = null /* ... */
}
```

## 协程模式 (Coroutine Patterns)

- 在 ViewModel 中使用 `viewModelScope`，在结构化子任务中使用 `coroutineScope`
- 将冷 Flow 转为 StateFlow 时使用 `stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), initialValue)`
- 当子任务失败应互不影响时，使用 `supervisorScope`

## 带 DSL 的构建器模式 (Builder Pattern with DSL)

```kotlin
class HttpClientConfig {
    var baseUrl: String = ""
    var timeout: Long = 30_000
    private val interceptors = mutableListOf<Interceptor>()

    fun interceptor(block: () -> Interceptor) {
        interceptors.add(block())
    }
}

fun httpClient(block: HttpClientConfig.() -> Unit): HttpClient {
    val config = HttpClientConfig().apply(block)
    return HttpClient(config)
}

// 使用
val client = httpClient {
    baseUrl = "https://api.example.com"
    timeout = 15_000
    interceptor { AuthInterceptor(tokenProvider) }
}
```

## 参考资料 (References)

参见 skill：`kotlin-coroutines-flows` 了解协程模式的详细内容。
参见 skill：`android-clean-architecture` 了解模块与分层模式。
