---
name: kotlin-patterns
description: Kotlin 习惯用法模式、最佳实践和约定，用于使用协程 (coroutines)、空安全 (null safety) 和 DSL 构建器构建健壮、高效且可维护的 Kotlin 应用程序
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Kotlin 开发模式

Kotlin 习惯用法模式和最佳实践，用于构建健壮、高效且可维护的应用程序。

## 何时使用

- 编写新的 Kotlin 代码
- 审查 Kotlin 代码
- 重构现有的 Kotlin 代码
- 设计 Kotlin 模块或库
- 使用 Gradle Kotlin DSL 配置构建

## 工作原理

本 skill 在七个关键领域应用 Kotlin 习惯用法约定：通过类型系统和安全调用运算符实现空安全 (null safety)；通过 `val` 和 data class (数据类) 中的 `copy()` 实现不可变性；通过密封类 (sealed class) 和接口 (interface) 实现穷举类型层次结构；通过协程 (coroutines) 和 `Flow` 实现结构化并发；通过扩展函数 (extension functions) 在不使用继承的情况下添加行为；通过使用 `@DslMarker` 和 lambda 接收者实现类型安全的 DSL 构建器；以及使用 Gradle Kotlin DSL 进行构建配置。

## 示例

**使用 Elvis 运算符实现空安全：**
```kotlin
fun getUserEmail(userId: String): String {
    val user = userRepository.findById(userId)
    return user?.email ?: "unknown@example.com"
}
```

**用于穷举结果的密封类：**
```kotlin
sealed class Result<out T> {
    data class Success<T>(val data: T) : Result<T>()
    data class Failure(val error: AppError) : Result<Nothing>()
    data object Loading : Result<Nothing>()
}
```

**使用 async/await 实现结构化并发：**
```kotlin
suspend fun fetchUserWithPosts(userId: String): UserProfile =
    coroutineScope {
        val user = async { userService.getUser(userId) }
        val posts = async { postService.getUserPosts(userId) }
        UserProfile(user = user.await(), posts = posts.await())
    }
```

## 基本原则

### 1. 空安全 (Null Safety)

Kotlin 的类型系统区分可空 (nullable) 类型和不可空 (non-nullable) 类型。应充分利用这一点。

```kotlin
// 良好：默认使用不可空类型
fun getUser(id: String): User {
    return userRepository.findById(id)
        ?: throw UserNotFoundException("User $id not found")
}

// 良好：安全调用与 Elvis 运算符
fun getUserEmail(userId: String): String {
    val user = userRepository.findById(userId)
    return user?.email ?: "unknown@example.com"
}

// 差：强制解包可空类型
fun getUserEmail(userId: String): String {
    val user = userRepository.findById(userId)
    return user!!.email // 如果为 null 则抛出 NPE
}
```

### 2. 默认不可变性 (Inmutabilidad por Defecto)

优先使用 `val` 而非 `var`，优先使用不可变集合而非可变集合。

```kotlin
// 良好：不可变数据
data class User(
    val id: String,
    val name: String,
    val email: String,
)

// 良好：使用 copy() 进行转换
fun updateEmail(user: User, newEmail: String): User =
    user.copy(email = newEmail)

// 良好：不可变集合
val users: List<User> = listOf(user1, user2)
val filtered = users.filter { it.email.isNotBlank() }

// 差：可变状态
var currentUser: User? = null // 避免全局可变状态
val mutableUsers = mutableListOf<User>() // 除非确实需要，否则避免使用
```

### 3. 表达式体与单表达式函数

使用表达式体编写简洁且可读的函数。

```kotlin
// 良好：表达式体
fun isAdult(age: Int): Boolean = age >= 18

fun formatFullName(first: String, last: String): String =
    "$first $last".trim()

fun User.displayName(): String =
    name.ifBlank { email.substringBefore('@') }

// 良好：when 作为表达式
fun statusMessage(code: Int): String = when (code) {
    200 -> "OK"
    404 -> "Not Found"
    500 -> "Internal Server Error"
    else -> "Unknown status: $code"
}

// 差：不必要的块体
fun isAdult(age: Int): Boolean {
    return age >= 18
}
```

### 4. 数据类 (Data Class) 作为值对象

对于主要包含数据的类型，使用 data class。

```kotlin
// 良好：包含 copy、equals、hashCode、toString 的 data class
data class CreateUserRequest(
    val name: String,
    val email: String,
    val role: Role = Role.USER,
)

// 良好：用于类型安全的 value class（运行时零开销）
@JvmInline
value class UserId(val value: String) {
    init {
        require(value.isNotBlank()) { "UserId cannot be blank" }
    }
}

@JvmInline
value class Email(val value: String) {
    init {
        require('@' in value) { "Invalid email: $value" }
    }
}

fun getUser(id: UserId): User = userRepository.findById(id)
```

## 密封类与接口 (Clases Selladas e Interfaces)

### 建模受限层次结构

```kotlin
// 良好：用于穷举 when 表达式的密封类
sealed class Result<out T> {
    data class Success<T>(val data: T) : Result<T>()
    data class Failure(val error: AppError) : Result<Nothing>()
    data object Loading : Result<Nothing>()
}

fun <T> Result<T>.getOrNull(): T? = when (this) {
    is Result.Success -> data
    is Result.Failure -> null
    is Result.Loading -> null
}

fun <T> Result<T>.getOrThrow(): T = when (this) {
    is Result.Success -> data
    is Result.Failure -> throw error.toException()
    is Result.Loading -> throw IllegalStateException("Still loading")
}
```

### 用于 API 响应的密封接口

```kotlin
sealed interface ApiError {
    val message: String

    data class NotFound(override val message: String) : ApiError
    data class Unauthorized(override val message: String) : ApiError
    data class Validation(
        override val message: String,
        val field: String,
    ) : ApiError
    data class Internal(
        override val message: String,
        val cause: Throwable? = null,
    ) : ApiError
}

fun ApiError.toStatusCode(): Int = when (this) {
    is ApiError.NotFound -> 404
    is ApiError.Unauthorized -> 401
    is ApiError.Validation -> 422
    is ApiError.Internal -> 500
}
```

## 作用域函数 (Scope Functions)

### 何时使用每种函数

```kotlin
// let: 转换可空或限定作用域的结果
val length: Int? = name?.let { it.trim().length }

// apply: 配置对象（返回对象本身）
val user = User().apply {
    name = "Alice"
    email = "alice@example.com"
}

// also: 执行副作用（返回对象本身）
val user = createUser(request).also { logger.info("Created user: ${it.id}") }

// run: 使用接收者执行代码块（返回结果）
val result = connection.run {
    prepareStatement(sql)
    executeQuery()
}

// with: run 的非扩展形式
val csv = with(StringBuilder()) {
    appendLine("name,email")
    users.forEach { appendLine("${it.name},${it.email}") }
    toString()
}
```

### 反模式

```kotlin
// 差：嵌套作用域函数
user?.let { u ->
    u.address?.let { addr ->
        addr.city?.let { city ->
            println(city) // 难以阅读
        }
    }
}

// 良好：直接链式安全调用
val city = user?.address?.city
city?.let { println(it) }
```

## 扩展函数 (Extension Functions)

### 在不使用继承的情况下添加功能

```kotlin
// 良好：领域特定的扩展
fun String.toSlug(): String =
    lowercase()
        .replace(Regex("[^a-z0-9\\s-]"), "")
        .replace(Regex("\\s+"), "-")
        .trim('-')

fun Instant.toLocalDate(zone: ZoneId = ZoneId.systemDefault()): LocalDate =
    atZone(zone).toLocalDate()

// 良好：集合扩展
fun <T> List<T>.second(): T = this[1]

fun <T> List<T>.secondOrNull(): T? = getOrNull(1)

// 良好：限定作用域的扩展（不污染全局命名空间）
class UserService {
    private fun User.isActive(): Boolean =
        status == Status.ACTIVE && lastLogin.isAfter(Instant.now().minus(30, ChronoUnit.DAYS))

    fun getActiveUsers(): List<User> = userRepository.findAll().filter { it.isActive() }
}
```

## 协程 (Coroutines)

### 结构化并发

```kotlin
// 良好：使用 coroutineScope 的结构化并发
suspend fun fetchUserWithPosts(userId: String): UserProfile =
    coroutineScope {
        val userDeferred = async { userService.getUser(userId) }
        val postsDeferred = async { postService.getUserPosts(userId) }

        UserProfile(
            user = userDeferred.await(),
            posts = postsDeferred.await(),
        )
    }

// 良好：当子任务可以独立失败时使用 supervisorScope
suspend fun fetchDashboard(userId: String): Dashboard =
    supervisorScope {
        val user = async { userService.getUser(userId) }
        val notifications = async { notificationService.getRecent(userId) }
        val recommendations = async { recommendationService.getFor(userId) }

        Dashboard(
            user = user.await(),
            notifications = try {
                notifications.await()
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                emptyList()
            },
            recommendations = try {
                recommendations.await()
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                emptyList()
            },
        )
    }
```

### Flow 用于响应式流

```kotlin
// 良好：带有适当错误处理的冷 Flow
fun observeUsers(): Flow<List<User>> = flow {
    while (currentCoroutineContext().isActive) {
        val users = userRepository.findAll()
        emit(users)
        delay(5.seconds)
    }
}.catch { e ->
    logger.error("Error observing users", e)
    emit(emptyList())
}

// 良好：Flow 运算符
fun searchUsers(query: Flow<String>): Flow<List<User>> =
    query
        .debounce(300.milliseconds)
        .distinctUntilChanged()
        .filter { it.length >= 2 }
        .mapLatest { q -> userRepository.search(q) }
        .catch { emit(emptyList()) }
```

### 取消与清理

```kotlin
// 良好：响应取消
suspend fun processItems(items: List<Item>) {
    items.forEach { item ->
        ensureActive() // 在执行耗时操作前检查取消状态
        processItem(item)
    }
}

// 良好：使用 try/finally 进行清理
suspend fun acquireAndProcess() {
    val resource = acquireResource()
    try {
        resource.process()
    } finally {
        withContext(NonCancellable) {
            resource.release() // 始终释放资源，即使在取消时
        }
    }
}
```

## 委托 (Delegación)

### 属性委托

```kotlin
// 惰性初始化
val expensiveData: List<User> by lazy {
    userRepository.findAll()
}

// 可观察属性
var name: String by Delegates.observable("initial") { _, old, new ->
    logger.info("Name changed from '$old' to '$new'")
}

// 由 Map 支持的属性
class Config(private val map: Map<String, Any?>) {
    val host: String by map
    val port: Int by map
    val debug: Boolean by map
}

val config = Config(mapOf("host" to "localhost", "port" to 8080, "debug" to true))
```

### 接口委托

```kotlin
// 良好：委托接口实现
class LoggingUserRepository(
    private val delegate: UserRepository,
    private val logger: Logger,
) : UserRepository by delegate {
    // 仅覆盖需要添加日志的部分
    override suspend fun findById(id: String): User? {
        logger.info("Finding user by id: $id")
        return delegate.findById(id).also {
            logger.info("Found user: ${it?.name ?: "null"}")
        }
    }
}
```

## DSL 构建器 (Builders de DSL)

### 类型安全构建器

```kotlin
// 良好：使用 @DslMarker 的 DSL
@DslMarker
annotation class HtmlDsl

@HtmlDsl
class HTML {
    private val children = mutableListOf<Element>()

    fun head(init: Head.() -> Unit) {
        children += Head().apply(init)
    }

    fun body(init: Body.() -> Unit) {
        children += Body().apply(init)
    }

    override fun toString(): String = children.joinToString("\n")
}

fun html(init: HTML.() -> Unit): HTML = HTML().apply(init)

// 使用
val page = html {
    head { title("My Page") }
    body {
        h1("Welcome")
        p("Hello, World!")
    }
}
```

### 配置 DSL

```kotlin
data class ServerConfig(
    val host: String = "0.0.0.0",
    val port: Int = 8080,
    val ssl: SslConfig? = null,
    val database: DatabaseConfig? = null,
)

data class SslConfig(val certPath: String, val keyPath: String)
data class DatabaseConfig(val url: String, val maxPoolSize: Int = 10)

class ServerConfigBuilder {
    var host: String = "0.0.0.0"
    var port: Int = 8080
    private var ssl: SslConfig? = null
    private var database: DatabaseConfig? = null

    fun ssl(certPath: String, keyPath: String) {
        ssl = SslConfig(certPath, keyPath)
    }

    fun database(url: String, maxPoolSize: Int = 10) {
        database = DatabaseConfig(url, maxPoolSize)
    }

    fun build(): ServerConfig = ServerConfig(host, port, ssl, database)
}

fun serverConfig(init: ServerConfigBuilder.() -> Unit): ServerConfig =
    ServerConfigBuilder().apply(init).build()

// 使用
val config = serverConfig {
    host = "0.0.0.0"
    port = 443
    ssl("/certs/cert.pem", "/certs/key.pem")
    database("jdbc:postgresql://localhost:5432/mydb", maxPoolSize = 20)
}
```

## 用于惰性求值的序列 (Secuencias para Evaluación Diferida)

```kotlin
// 良好：对于包含多个操作的大型集合使用序列
val result = users.asSequence()
    .filter { it.isActive }
    .map { it.email }
    .filter { it.endsWith("@company.com") }
    .take(10)
    .toList()

// 良好：生成无限序列
val fibonacci: Sequence<Long> = sequence {
    var a = 0L
    var b = 1L
    while (true) {
        yield(a)
        val next = a + b
        a = b
        b = next
    }
}

val first20 = fibonacci.take(20).toList()
```

## Gradle Kotlin DSL

### build.gradle.kts 配置

```kotlin
// 查看最新版本：https://kotlinlang.org/docs/releases.html
plugins {
    kotlin("jvm") version "2.3.10"
    kotlin("plugin.serialization") version "2.3.10"
    id("io.ktor.plugin") version "3.4.0"
    id("org.jetbrains.kotlinx.kover") version "0.9.7"
    id("io.gitlab.arturbosch.detekt") version "1.23.8"
}

group = "com.example"
version = "1.0.0"

kotlin {
    jvmToolchain(21)
}

dependencies {
    // Ktor
    implementation("io.ktor:ktor-server-core:3.4.0")
    implementation("io.ktor:ktor-server-netty:3.4.0")
    implementation("io.ktor:ktor-server-content-negotiation:3.4.0")
    implementation("io.ktor:ktor-serialization-kotlinx-json:3.4.0")

    // Exposed
    implementation("org.jetbrains.exposed:exposed-core:1.0.0")
    implementation("org.jetbrains.exposed:exposed-dao:1.0.0")
    implementation("org.jetbrains.exposed:exposed-jdbc:1.0.0")
    implementation("org.jetbrains.exposed:exposed-kotlin-datetime:1.0.0")

    // Koin
    implementation("io.insert-koin:koin-ktor:4.2.0")

    // Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.2")

    // 测试
    testImplementation("io.kotest:kotest-runner-junit5:6.1.4")
    testImplementation("io.kotest:kotest-assertions-core:6.1.4")
    testImplementation("io.kotest:kotest-property:6.1.4")
    testImplementation("io.mockk:mockk:1.14.9")
    testImplementation("io.ktor:ktor-server-test-host:3.4.0")
    testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.10.2")
}

tasks.withType<Test> {
    useJUnitPlatform()
}

detekt {
    config.setFrom(files("config/detekt/detekt.yml"))
    buildUponDefaultConfig = true
}
```

## 错误处理模式 (Patrones de Manejo de Errores)

### 用于领域操作的 Result 类型

```kotlin
// 良好：使用 Kotlin 的 Result 或自定义密封类
suspend fun createUser(request: CreateUserRequest): Result<User> = runCatching {
    require(request.name.isNotBlank()) { "Name cannot be blank" }
    require('@' in request.email) { "Invalid email format" }

    val user = User(
        id = UserId(UUID.randomUUID().toString()),
        name = request.name,
        email = Email(request.email),
    )
    userRepository.save(user)
    user
}

// 良好：链式处理结果
val displayName = createUser(request)
    .map { it.name }
    .getOrElse { "Unknown" }
```

### require、check、error

```kotlin
// 良好：带有清晰信息的前提条件
fun withdraw(account: Account, amount: Money): Account {
    require(amount.value > 0) { "Amount must be positive: $amount" }
    check(account.balance >= amount) { "Insufficient balance: ${account.balance} < $amount" }

    return account.copy(balance = account.balance - amount)
}
```

## 集合操作 (Operaciones de Colecciones)

### 习惯用法的集合处理

```kotlin
// 良好：链式操作
val activeAdminEmails: List<String> = users
    .filter { it.role == Role.ADMIN && it.isActive }
    .sortedBy { it.name }
    .map { it.email }

// 良好：分组与聚合
val usersByRole: Map<Role, List<User>> = users.groupBy { it.role }

val oldestByRole: Map<Role, User?> = users.groupBy { it.role }
    .mapValues { (_, users) -> users.minByOrNull { it.createdAt } }

// 良好：使用 associateBy 创建 Map
val usersById: Map<UserId, User> = users.associateBy { it.id }

// 良好：使用 partition 进行分割
val (active, inactive) = users.partition { it.isActive }
```

## 快速参考：Kotlin 惯用法

| 惯用法 | 描述 |
|---------|------|
| `val` 优先于 `var` | 优先使用不可变变量 |
| `data class` | 用于包含 equals/hashCode/copy 的值对象 |
| `sealed class/interface` | 用于受限的类型层次结构 |
| `value class` | 用于零开销类型安全包装器 |
| `when` 表达式 | 穷举模式匹配 |
| 安全调用 `?.` | 空安全成员访问 |
| Elvis `?:` | 可空类型的默认值 |
| `let`/`apply`/`also`/`run`/`with` | 用于简洁代码的作用域函数 |
| 扩展函数 | 在不使用继承的情况下添加行为 |
| `copy()` | data class 的不可变更新 |
| `require`/`check` | 前提条件断言 |
| 协程 `async`/`await` | 结构化并发执行 |
| `Flow` | 冷响应式流 |
| `sequence` | 惰性求值 |
| 委托 `by` | 在不使用继承的情况下重用实现 |

## 应避免的反模式

```kotlin
// 差：强制解包可空类型
val name = user!!.name

// 差：从 Java 泄漏平台类型
fun getLength(s: String) = s.length // 安全
fun getLength(s: String?) = s?.length ?: 0 // 处理 Java 的 null

// 差：可变 data class
data class MutableUser(var name: String, var email: String)

// 差：使用异常进行流程控制
try {
    val user = findUser(id)
} catch (e: NotFoundException) {
    // 不要对预期的情况使用异常
}

// 良好：使用可空返回类型或 Result
val user: User? = findUserOrNull(id)

// 差：忽略协程作用域
GlobalScope.launch { /* 避免使用 GlobalScope */ }

// 良好：使用结构化并发
coroutineScope {
    launch { /* 正确限定作用域 */ }
}

// 差：深度嵌套的作用域函数
user?.let { u ->
    u.address?.let { a ->
        a.city?.let { c -> process(c) }
    }
}

// 良好：直接的空安全链式调用
user?.address?.city?.let { process(it) }
```

**记住**：Kotlin 代码应简洁但可读。利用类型系统确保安全，优先使用不可变性，并使用协程实现并发。如有疑问，让编译器帮助你。
