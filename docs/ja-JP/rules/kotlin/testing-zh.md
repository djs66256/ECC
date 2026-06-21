---
paths:
  - "**/*.kt"
  - "**/*.kts"
translated_from: testing.md
translated_at: 2026-06-21
---

# Kotlin 测试

> 此文件使用 Kotlin 和 Android/KMP 特定的内容扩展了 [common/testing.md](../common/testing.md)。

## 测试框架

- **kotlin.test** — 用于多平台 (KMP)（`@Test`、`assertEquals`、`assertTrue`）
- **JUnit 4/5** — 用于 Android 特定测试
- **Turbine** — 用于 Flow 和 StateFlow 测试
- **kotlinx-coroutines-test** — 用于协程测试（`runTest`、`TestDispatcher`）

## 使用 Turbine 进行 ViewModel 测试

```kotlin
@Test
fun `loading state emitted then data`() = runTest {
    val repo = FakeItemRepository()
    repo.addItem(testItem)
    val viewModel = ItemListViewModel(GetItemsUseCase(repo))

    viewModel.state.test {
        assertEquals(ItemListState(), awaitItem())     // 初始状态
        viewModel.onEvent(ItemListEvent.Load)
        assertTrue(awaitItem().isLoading)               // 加载中
        assertEquals(listOf(testItem), awaitItem().items) // 加载完成
    }
}
```

## 优先使用 Fake 而非 Mock

优先使用手写的 Fake 而非 Mocking 框架：

```kotlin
class FakeItemRepository : ItemRepository {
    private val items = mutableListOf<Item>()
    var fetchError: Throwable? = null

    override suspend fun getAll(): Result<List<Item>> {
        fetchError?.let { return Result.failure(it) }
        return Result.success(items.toList())
    }

    override fun observeAll(): Flow<List<Item>> = flowOf(items.toList())

    fun addItem(item: Item) { items.add(item) }
}
```

## 协程测试

```kotlin
@Test
fun `parallel operations complete`() = runTest {
    val repo = FakeRepository()
    val result = loadDashboard(repo)
    advanceUntilIdle()
    assertNotNull(result.items)
    assertNotNull(result.stats)
}
```

使用 `runTest` — 自动推进虚拟时间，并提供 `TestScope`。

## Ktor MockEngine

```kotlin
val mockEngine = MockEngine { request ->
    when (request.url.encodedPath) {
        "/api/items" -> respond(
            content = Json.encodeToString(testItems),
            headers = headersOf(HttpHeaders.ContentType, ContentType.Application.Json.toString())
        )
        else -> respondError(HttpStatusCode.NotFound)
    }
}

val client = HttpClient(mockEngine) {
    install(ContentNegotiation) { json() }
}
```

## Room/SQLDelight 测试

- Room：对于内存测试使用 `Room.inMemoryDatabaseBuilder()`
- SQLDelight：对于 JVM 测试使用 `JdbcSqliteDriver(JdbcSqliteDriver.IN_MEMORY)`

```kotlin
@Test
fun `insert and query items`() = runTest {
    val driver = JdbcSqliteDriver(JdbcSqliteDriver.IN_MEMORY)
    Database.Schema.create(driver)
    val db = Database(driver)

    db.itemQueries.insert("1", "Sample Item", "description")
    val items = db.itemQueries.getAll().executeAsList()
    assertEquals(1, items.size)
}
```

## 测试命名

使用反引号包裹的描述性名称：

```kotlin
@Test
fun `search with empty query returns all items`() = runTest { }

@Test
fun `delete item emits updated list without deleted item`() = runTest { }
```

## 测试结构

```
src/
├── commonTest/kotlin/            # 共享测试（ViewModel、UseCase、Repository）
├── androidUnitTest/kotlin/       # Android 单元测试（JUnit）
├── androidInstrumentedTest/kotlin/  # 仪器化测试（Room、UI）
└── iosTest/kotlin/               # iOS 特定测试
```

最低测试覆盖率：对所有功能进行 ViewModel + UseCase 测试。
