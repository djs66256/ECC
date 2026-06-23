---
name: kotlin-coroutines-flows
description: 适用于 Android 和 KMP 的 Kotlin 协程 (Coroutines) 与 Flow 模式 — 结构化并发 (Structured Concurrency)、Flow 操作符、StateFlow、错误处理和测试。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# Kotlin 协程与 Flow

适用于 Android 和 Kotlin 跨平台 (Kotlin Multiplatform) 项目的结构化并发 (Structured Concurrency)、基于 Flow 的响应式流 (Reactive Streams) 以及协程 (Coroutine) 测试模式。

## 何时激活

- 使用 Kotlin 协程 (Coroutines) 编写异步代码时
- 使用 Flow、StateFlow 或 SharedFlow 处理响应式数据时
- 处理并发操作（并行加载、防抖、重试）时
- 测试协程 (Coroutines) 和 Flow 时
- 管理协程作用域 (Coroutine Scope) 和取消 (Cancellation) 时

## 结构化并发 (Structured Concurrency)

### 作用域层级 (Scope Hierarchy)

```
Application
  └── viewModelScope (ViewModel)
        └── coroutineScope { } (structured child)
              ├── async { } (concurrent task)
              └── async { } (concurrent task)
```

始终使用结构化并发 (Structured Concurrency) — 绝不使用 `GlobalScope`：

```kotlin
// BAD
GlobalScope.launch { fetchData() }

// GOOD — scoped to ViewModel lifecycle
viewModelScope.launch { fetchData() }

// GOOD — scoped to composable lifecycle
LaunchedEffect(key) { fetchData() }
```

### 并行分解 (Parallel Decomposition)

使用 `coroutineScope` + `async` 进行并行工作：

```kotlin
suspend fun loadDashboard(): Dashboard = coroutineScope {
    val items = async { itemRepository.getRecent() }
    val stats = async { statsRepository.getToday() }
    val profile = async { userRepository.getCurrent() }
    Dashboard(
        items = items.await(),
        stats = stats.await(),
        profile = profile.await()
    )
}
```

### 监督作用域 (SupervisorScope)

当子协程失败时不应取消兄弟协程，请使用 `supervisorScope`：

```kotlin
suspend fun syncAll() = supervisorScope {
    launch { syncItems() }       // failure here won't cancel syncStats
    launch { syncStats() }
    launch { syncSettings() }
}
```

## Flow 模式 (Flow Patterns)

### 冷流 (Cold Flow) — 从一次性到流式转换

```kotlin
fun observeItems(): Flow<List<Item>> = flow {
    // Re-emits whenever the database changes
    itemDao.observeAll()
        .map { entities -> entities.map { it.toDomain() } }
        .collect { emit(it) }
}
```

### 用于 UI 状态的 StateFlow

```kotlin
class DashboardViewModel(
    observeProgress: ObserveUserProgressUseCase
) : ViewModel() {
    val progress: StateFlow<UserProgress> = observeProgress()
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5_000),
            initialValue = UserProgress.EMPTY
        )
}
```

`WhileSubscribed(5_000)` 会在最后一个订阅者离开后保持上游活跃 5 秒——这允许在配置变更时不重启。

### 组合多个 Flow

```kotlin
val uiState: StateFlow<HomeState> = combine(
    itemRepository.observeItems(),
    settingsRepository.observeTheme(),
    userRepository.observeProfile()
) { items, theme, profile ->
    HomeState(items = items, theme = theme, profile = profile)
}.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), HomeState())
```

### Flow 操作符 (Flow Operators)

```kotlin
// Debounce search input
searchQuery
    .debounce(300)
    .distinctUntilChanged()
    .flatMapLatest { query -> repository.search(query) }
    .catch { emit(emptyList()) }
    .collect { results -> _state.update { it.copy(results = results) } }

// Retry with exponential backoff
fun fetchWithRetry(): Flow<Data> = flow { emit(api.fetch()) }
    .retryWhen { cause, attempt ->
        if (cause is IOException && attempt < 3) {
            delay(1000L * (1 shl attempt.toInt()))
            true
        } else {
            false
        }
    }
```

### 用于一次性事件的 SharedFlow

```kotlin
class ItemListViewModel : ViewModel() {
    private val _effects = MutableSharedFlow<Effect>()
    val effects: SharedFlow<Effect> = _effects.asSharedFlow()

    sealed interface Effect {
        data class ShowSnackbar(val message: String) : Effect
        data class NavigateTo(val route: String) : Effect
    }

    private fun deleteItem(id: String) {
        viewModelScope.launch {
            repository.delete(id)
            _effects.emit(Effect.ShowSnackbar("Item deleted"))
        }
    }
}

// Collect in Composable
LaunchedEffect(Unit) {
    viewModel.effects.collect { effect ->
        when (effect) {
            is Effect.ShowSnackbar -> snackbarHostState.showSnackbar(effect.message)
            is Effect.NavigateTo -> navController.navigate(effect.route)
        }
    }
}
```

## 调度器 (Dispatchers)

```kotlin
// CPU-intensive work
withContext(Dispatchers.Default) { parseJson(largePayload) }

// IO-bound work
withContext(Dispatchers.IO) { database.query() }

// Main thread (UI) — default in viewModelScope
withContext(Dispatchers.Main) { updateUi() }
```

在 KMP 中，使用 `Dispatchers.Default` 和 `Dispatchers.Main`（在所有平台上均可用）。`Dispatchers.IO` 仅限 JVM/Android —— 其他平台请使用 `Dispatchers.Default` 或通过依赖注入提供。

## 取消 (Cancellation)

### 协作式取消 (Cooperative Cancellation)

长时间运行的循环必须检查取消状态：

```kotlin
suspend fun processItems(items: List<Item>) = coroutineScope {
    for (item in items) {
        ensureActive()  // throws CancellationException if cancelled
        process(item)
    }
}
```

### 使用 try/finally 进行清理

```kotlin
viewModelScope.launch {
    try {
        _state.update { it.copy(isLoading = true) }
        val data = repository.fetch()
        _state.update { it.copy(data = data) }
    } finally {
        _state.update { it.copy(isLoading = false) }  // always runs, even on cancellation
    }
}
```

## 测试

### 使用 Turbine 测试 StateFlow

```kotlin
@Test
fun `search updates item list`() = runTest {
    val fakeRepository = FakeItemRepository().apply { emit(testItems) }
    val viewModel = ItemListViewModel(GetItemsUseCase(fakeRepository))

    viewModel.state.test {
        assertEquals(ItemListState(), awaitItem())  // initial

        viewModel.onSearch("query")
        val loading = awaitItem()
        assertTrue(loading.isLoading)

        val loaded = awaitItem()
        assertFalse(loaded.isLoading)
        assertEquals(1, loaded.items.size)
    }
}
```

### 使用 TestDispatcher 进行测试

```kotlin
@Test
fun `parallel load completes correctly`() = runTest {
    val viewModel = DashboardViewModel(
        itemRepo = FakeItemRepo(),
        statsRepo = FakeStatsRepo()
    )

    viewModel.load()
    advanceUntilIdle()

    val state = viewModel.state.value
    assertNotNull(state.items)
    assertNotNull(state.stats)
}
```

### 模拟 Flow (Faking Flows)

```kotlin
class FakeItemRepository : ItemRepository {
    private val _items = MutableStateFlow<List<Item>>(emptyList())

    override fun observeItems(): Flow<List<Item>> = _items

    fun emit(items: List<Item>) { _items.value = items }

    override suspend fun getItemsByCategory(category: String): Result<List<Item>> {
        return Result.success(_items.value.filter { it.category == category })
    }
}
```

## 需避免的反模式 (Anti-Patterns to Avoid)

- 使用 `GlobalScope` —— 协程泄漏，无结构化取消
- 在没有作用域的情况下在 `init {}` 中收集 Flow —— 应使用 `viewModelScope.launch`
- 使用 `MutableStateFlow` 持有可变集合 —— 始终使用不可变副本：`_state.update { it.copy(list = it.list + newItem) }`
- 捕获 `CancellationException` —— 让它传播以正确取消
- 使用 `flowOn(Dispatchers.Main)` 进行收集 —— 收集调度器是调用方的调度器
- 在没有 `remember` 的情况下在 `@Composable` 中创建 `Flow` —— 每次重组都会重新创建 Flow

## 参考资料

查看技能 (skill)：`compose-multiplatform-patterns` 了解 UI 中 Flow 的消费方式。
查看技能 (skill)：`android-clean-architecture` 了解协程在各层中的位置。
