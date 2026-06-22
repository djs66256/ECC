---
name: compose-multiplatform-patterns
description: 适用于 KMP 项目的 Compose Multiplatform 和 Jetpack Compose 模式 —— 状态管理、导航、主题化、性能及平台特定 UI。
metadata:
  origin: ECC
translated_from: compose-multiplatform-patterns/SKILL.md
translated_at: 2026-06-22
---

# Compose Multiplatform 模式 (Compose Multiplatform Patterns)

用于在 Android、iOS、Desktop 和 Web 平台上使用 Compose Multiplatform 和 Jetpack Compose 构建共享 UI 的模式。涵盖状态管理、导航、主题化和性能优化。

## 何时使用 (When to Activate)

- 构建 Compose UI（Jetpack Compose 或 Compose Multiplatform）
- 使用 ViewModel 和 Compose 状态管理 UI 状态
- 在 KMP 或 Android 项目中实现导航
- 设计可复用的 Composable 组件和设计系统
- 优化重组（recomposition）和渲染性能

## 状态管理 (State Management)

### ViewModel + 单一状态对象 (Single State Object)

使用单一数据类（data class）来表示屏幕状态。通过 `StateFlow` 暴露并在 Compose 中收集：

```kotlin
data class ItemListState(
    val items: List<Item> = emptyList(),
    val isLoading: Boolean = false,
    val error: String? = null,
    val searchQuery: String = ""
)

class ItemListViewModel(
    private val getItems: GetItemsUseCase
) : ViewModel() {
    private val _state = MutableStateFlow(ItemListState())
    val state: StateFlow<ItemListState> = _state.asStateFlow()

    fun onSearch(query: String) {
        _state.update { it.copy(searchQuery = query) }
        loadItems(query)
    }

    private fun loadItems(query: String) {
        viewModelScope.launch {
            _state.update { it.copy(isLoading = true) }
            getItems(query).fold(
                onSuccess = { items -> _state.update { it.copy(items = items, isLoading = false) } },
                onFailure = { e -> _state.update { it.copy(error = e.message, isLoading = false) } }
            )
        }
    }
}
```

### 在 Compose 中收集状态 (Collecting State in Compose)

```kotlin
@Composable
fun ItemListScreen(viewModel: ItemListViewModel = koinViewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()

    ItemListContent(
        state = state,
        onSearch = viewModel::onSearch
    )
}

@Composable
private fun ItemListContent(
    state: ItemListState,
    onSearch: (String) -> Unit
) {
    // Stateless composable — easy to preview and test
}
```

### 事件槽模式 (Event Sink Pattern)

对于复杂屏幕，使用密封接口（sealed interface）定义事件，而不是使用多个回调 lambda：

```kotlin
sealed interface ItemListEvent {
    data class Search(val query: String) : ItemListEvent
    data class Delete(val itemId: String) : ItemListEvent
    data object Refresh : ItemListEvent
}

// In ViewModel
fun onEvent(event: ItemListEvent) {
    when (event) {
        is ItemListEvent.Search -> onSearch(event.query)
        is ItemListEvent.Delete -> deleteItem(event.itemId)
        is ItemListEvent.Refresh -> loadItems(_state.value.searchQuery)
    }
}

// In Composable — single lambda instead of many
ItemListContent(
    state = state,
    onEvent = viewModel::onEvent
)
```

## 导航 (Navigation)

### 类型安全导航 (Type-Safe Navigation, Compose Navigation 2.8+)

将路由定义为 `@Serializable` 对象：

```kotlin
@Serializable data object HomeRoute
@Serializable data class DetailRoute(val id: String)
@Serializable data object SettingsRoute

@Composable
fun AppNavHost(navController: NavHostController = rememberNavController()) {
    NavHost(navController, startDestination = HomeRoute) {
        composable<HomeRoute> {
            HomeScreen(onNavigateToDetail = { id -> navController.navigate(DetailRoute(id)) })
        }
        composable<DetailRoute> { backStackEntry ->
            val route = backStackEntry.toRoute<DetailRoute>()
            DetailScreen(id = route.id)
        }
        composable<SettingsRoute> { SettingsScreen() }
    }
}
```

### 对话框和底部弹窗导航 (Dialog and Bottom Sheet Navigation)

使用 `dialog()` 和覆盖层（overlay）模式，而不是命令式的显示/隐藏：

```kotlin
NavHost(navController, startDestination = HomeRoute) {
    composable<HomeRoute> { /* ... */ }
    dialog<ConfirmDeleteRoute> { backStackEntry ->
        val route = backStackEntry.toRoute<ConfirmDeleteRoute>()
        ConfirmDeleteDialog(
            itemId = route.itemId,
            onConfirm = { navController.popBackStack() },
            onDismiss = { navController.popBackStack() }
        )
    }
}
```

## Composable 设计 (Composable Design)

### 基于槽位的 API (Slot-Based APIs)

设计带有槽位参数（slot parameters）的 Composable 组件以提高灵活性：

```kotlin
@Composable
fun AppCard(
    modifier: Modifier = Modifier,
    header: @Composable () -> Unit = {},
    content: @Composable ColumnScope.() -> Unit,
    actions: @Composable RowScope.() -> Unit = {}
) {
    Card(modifier = modifier) {
        Column {
            header()
            Column(content = content)
            Row(horizontalArrangement = Arrangement.End, content = actions)
        }
    }
}
```

### 修饰符顺序 (Modifier Ordering)

Modifier 的顺序很重要 —— 按以下顺序应用：

```kotlin
Text(
    text = "Hello",
    modifier = Modifier
        .padding(16.dp)          // 1. 布局 (Layout: padding, size)
        .clip(RoundedCornerShape(8.dp))  // 2. 形状 (Shape)
        .background(Color.White) // 3. 绘制 (Drawing: background, border)
        .clickable { }           // 4. 交互 (Interaction)
)
```

## KMP 平台特定 UI (KMP Platform-Specific UI)

### 平台 Composable 的 expect/actual 模式

```kotlin
// commonMain
@Composable
expect fun PlatformStatusBar(darkIcons: Boolean)

// androidMain
@Composable
actual fun PlatformStatusBar(darkIcons: Boolean) {
    val systemUiController = rememberSystemUiController()
    SideEffect { systemUiController.setStatusBarColor(Color.Transparent, darkIcons) }
}

// iosMain
@Composable
actual fun PlatformStatusBar(darkIcons: Boolean) {
    // iOS handles this via UIKit interop or Info.plist
}
```

## 性能 (Performance)

### 稳定类型以实现可跳过重组 (Stable Types for Skippable Recomposition)

当类的所有属性都是稳定类型时，将其标记为 `@Stable` 或 `@Immutable`：

```kotlin
@Immutable
data class ItemUiModel(
    val id: String,
    val title: String,
    val description: String,
    val progress: Float
)
```

### 正确使用 `key()` 和 Lazy 列表

```kotlin
LazyColumn {
    items(
        items = items,
        key = { it.id }  // 稳定的 key 可实现项目复用和动画
    ) { item ->
        ItemRow(item = item)
    }
}
```

### 使用 `derivedStateOf` 延迟读取 (Defer Reads)

```kotlin
val listState = rememberLazyListState()
val showScrollToTop by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 5 }
}
```

### 避免在重组中分配对象

```kotlin
// 不好 (BAD) — 每次重组都会创建新的 lambda 和列表
items.filter { it.isActive }.forEach { ActiveItem(it, onClick = { handle(it) }) }

// 好 (GOOD) — 为每个项目设置 key，使回调保持在正确的行上
val activeItems = remember(items) { items.filter { it.isActive } }
activeItems.forEach { item ->
    key(item.id) {
        ActiveItem(item, onClick = { handle(item) })
    }
}
```

## 主题化 (Theming)

### Material 3 动态主题 (Material 3 Dynamic Theming)

```kotlin
@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            if (darkTheme) dynamicDarkColorScheme(LocalContext.current)
            else dynamicLightColorScheme(LocalContext.current)
        }
        darkTheme -> darkColorScheme()
        else -> lightColorScheme()
    }

    MaterialTheme(colorScheme = colorScheme, content = content)
}
```

## 应避免的反模式 (Anti-Patterns to Avoid)

- 在 ViewModel 中使用 `mutableStateOf`，而 `MutableStateFlow` 配合 `collectAsStateWithLifecycle` 对生命周期更安全
- 将 `NavController` 深层传递到 Composable 组件中 —— 应传递 lambda 回调
- 在 `@Composable` 函数中进行大量计算 —— 应移到 ViewModel 或 `remember {}` 中
- 使用 `LaunchedEffect(Unit)` 替代 ViewModel 初始化 —— 在某些配置下它会因配置变更而重新执行
- 在 Composable 参数中创建新的对象实例 —— 会导致不必要的重组

## 参考 (References)

参见 skill：`android-clean-architecture` 了解模块结构和分层。
参见 skill：`kotlin-coroutines-flows` 了解协程和 Flow 模式。
