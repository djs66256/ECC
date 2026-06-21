---
name: kotlin-coroutines-flows
description: 面向 Android 和 KMP 的 Kotlin 协程与 Flow 模式 —— 结构化并发、Flow 操作符、StateFlow、错误处理、测试。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Kotlin 协程 & Flow

面向 Android 和 Kotlin Multiplatform 项目的结构化并发、基于 Flow 的响应式流以及协程测试模式。

## 何时激活

- 使用 Kotlin 协程编写异步代码
- 对响应式数据使用 Flow、StateFlow 或 SharedFlow
- 处理并发操作（并行加载、防抖、重试）
- 测试协程和 Flow
- 管理协程作用域与取消

## 结构化并发

### 作用域层次

```
Application
  └── viewModelScope (ViewModel)
        └── coroutineScope { } (结构化子协程)
              ├── async { } (并发任务)
              └── async { } (并发任务)
```

始终使用结构化并发 —— 绝对不要使用 `GlobalScope`：

```kotlin
// 错误做法
GlobalScope.launch { fetchData() }

// 正确做法 —— 作用域绑定到 ViewModel 生命周期
viewModelScope.launch { fetchData() }

// 正确做法 —— 作用域绑定到 Composable 生命周期
LaunchedEffect(key) { fetchData() }
```

### 并行分解

并行任务使用 `coroutineScope` + `async`：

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

### SupervisorScope

当子协程的失败不应取消兄弟协程时，使用 `supervisorScope`：

```kotlin
suspend fun syncAll() = supervisorScope {
    launch { syncItems() }       // 此处的失败不会取消 syncStats
    launch { syncStats() }
    launch { syncSettings() }
}
```

## Flow 模式

### 冷流 —— 从一次性操作到流的转换

```kotlin
fun observeItems(): Flow<List<Item>> = flow {
    // 每当数据库发生变化时重新发射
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

`WhileSubscribed(5_000)` 会在最后一个订阅者离开后保持上游活跃 5 秒钟 —— 从而让配置变更无需重新启动即可存活。

### 合并多个 Flow

```kotlin
val uiState: StateFlow<HomeState> = combine(
    itemRepository.observeItems(),
    settingsRepository.observeTheme(),
    userRepository.observeProfile()
) { items, theme, profile ->
    HomeState(items = items, theme = theme, profile = profile)
}.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), HomeState())
```

### Flow 操作符

```kotlin
// 搜索输入的防抖
searchQuery
    .debounce(300)
    .distinctUntilChanged()
    .flatMapLatest { query -> repository.search(query) }
    .catch { emit(emptyList()) }
    .collect { results -> _state.update { it.copy(results = results) } }

// 指数退避重试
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

// 在 Composable 中收集
LaunchedEffect(Unit) {
    viewModel.effects.collect { effect ->
        when (effect) {
            is Effect.ShowSnackbar -> snackbarHostState.showSnackbar(effect.message)
            is Effect.NavigateTo -> navController.navigate(effect.route)
        }
    }
}
```

## 调度器

```kotlin
// CPU 密集型任务
withContext(Dispatchers.Default) { parseJson(largePayload) }

// IO 密集型任务
withContext(Dispatchers.IO) { database.query() }

// 主线程（UI）—— viewModelScope 中默认使用
withContext(Dispatchers.Main) { updateUi() }
```

在 KMP 中请使用 `Dispatchers.Default` 和 `Dispatchers.Main`（所有平台均可用）。`Dispatchers.IO` 仅适用于 JVM/Android —— 在其他平台上请使用 `Dispatchers.Default` 或通过依赖注入提供。

## 取消

### 协作式取消

长时间运行的循环需要检查取消状态：

```kotlin
suspend fun processItems(items: List<Item>) = coroutineScope {
    for (item in items) {
        ensureActive()  // 若已取消则抛出 CancellationException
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
        _state.update { it.copy(isLoading = false) }  // 即使被取消也始终执行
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
        assertEquals(ItemListState(), awaitItem())  // 初始值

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

### Flow 的 Fake 实现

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

## 应避免的反模式

- 使用 `GlobalScope` —— 协程会泄露，且没有结构化取消
- 在没有作用域的情况下在 `init {}` 内收集 Flow —— 应使用 `viewModelScope.launch`
- 使用可变集合配合 `MutableStateFlow` —— 始终使用不可变副本：`_state.update { it.copy(list = it.list + newItem) }`
- 捕获 `CancellationException` —— 应让其传播以实现正确的取消
- 使用 `flowOn(Dispatchers.Main)` 来收集 —— 收集调度器就是调用方的调度器
- 在 `@Composable` 中不使用 `remember` 创建 `Flow` —— 每次重组都会重新创建流

## 参考

技能：`compose-multiplatform-patterns` —— 参见 Flow 的 UI 消费。
技能：`android-clean-architecture` —— 参见各层中协程的角色。
