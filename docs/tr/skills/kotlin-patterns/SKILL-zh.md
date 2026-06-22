---
name: kotlin-patterns
description: 使用协程 (Coroutines)、空安全 (null safety) 和 DSL 构建器 (DSL builders) 构建健壮、高效且可维护的 Kotlin 应用程序的惯用 Kotlin 模式、最佳实践和约定。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Kotlin 开发模式 (Kotlin Geliştirme Kalıpları)

用于构建健壮、高效且可维护的应用程序的惯用 Kotlin 模式和最佳实践。

## 何时使用 (Ne Zaman Kullanılır)

- 编写新的 Kotlin 代码时
- 审查 Kotlin 代码时
- 重构现有 Kotlin 代码时
- 设计 Kotlin 模块或库时
- 配置 Gradle Kotlin DSL 构建时

## 工作原理 (Nasıl Çalışır)

本技能在七个核心领域应用惯用 Kotlin 约定：使用类型系统和安全调用运算符 (safe-call operators) 实现空安全；使用 `val` 和 data class 的 `copy()` 实现不可变性 (immutability)；使用密封类 (sealed classes) 和接口 (interfaces) 实现穷尽式类型层级 (exhaustive type hierarchies)；使用协程 (coroutines) 和 `Flow` 实现结构化并发 (structured concurrency)；使用扩展函数 (extension functions) 在不使用继承的情况下添加行为；使用 `@DslMarker` 和 lambda 接收者 (lambda receivers) 实现类型安全的 DSL 构建器；以及用于构建配置的 Gradle Kotlin DSL。

## 示例 (Örnekler)

**使用 Elvis 操作符实现空安全 (Elvis operatörü ile null safety):**
```kotlin
fun getUserEmail(userId: String): String {
    val user = userRepository.findById(userId)
    return user?.email ?: "unknown@example.com"
}
```

**使用密封类实现穷尽式结果 (Exhaustive sonuçlar için sealed class):**
```kotlin
sealed class Result<out T> {
    data class Success<T>(val data: T) : Result<T>()
    data class Failure(val error: AppError) : Result<Nothing>()
    data object Loading : Result<Nothing>()
}
```

**使用 async/await 实现结构化并发 (async/await ile yapılandırılmış eşzamanlılık):**
```kotlin
suspend fun fetchUserWithPosts(userId: String): UserProfile =
    coroutineScope {
        val user = async { userService.getUser(userId) }
        val posts = async { postService.getUserPosts(userId) }
        UserProfile(user = user.await(), posts = posts.await())
    }
```

## 核心原则 (Temel İlkeler)

### 1. 空安全 (Null Safety)

Kotlin 的类型系统将可空类型 (nullable types) 和非可空类型 (non-nullable types) 区分开来。请充分利用这一特性。

```kotlin
// 好：默认使用非可空类型 (non-nullable types)
fun getUser(id: String): User {
    return userRepository.findById(id)
        ?: throw UserNotFoundException("User $id not found")
}

// 好：使用安全调用 (safe calls) 和 Elvis 操作符
fun getUserEmail(userId: String): String {
    val user = userRepository.findById(userId)
    return user?.email ?: "unknown@example.com"
}

// 差：强制解包可空类型 (force-unwrap nullable types)
fun getUserEmail(userId: String): String {
    val user = userRepository.findById(userId)
    return user!!.email // 如果为 null 则抛出 NPE
}
```

### 2. 默认使用不可变性 (Varsayılan Olarak Immutability)

优先使用 `val` 而非 `var`，优先使用不可变集合而非可变集合。

```kotlin
// 好：不可变数据 (Immutable data)
data class User(
    val id: String,
    val name: String,
    val email: String,
)

// 好：使用 copy() 进行转换
fun updateEmail(user: User, newEmail: String): User =
    user.copy(email = newEmail)

// 好：不可变集合 (Immutable collections)
val users: List<User> = listOf(user1, user2)
val filtered = users.filter { it.email.isNotBlank() }

// 差：可变状态 (Mutable state)
var currentUser: User? = null // 避免可变全局状态
val mutableUsers = mutableListOf<User>() // 除非确实需要，否则避免使用
```

### 3. 表达式体 (Expression Body) 和单表达式函数

使用表达式体编写简短、可读性强的函数。

```kotlin
// 好：表达式体 (Expression body)
fun isAdult(age: Int): Boolean = age >= 18

fun formatFullName(first: String, last: String): String =
    "$first $last".trim()

fun User.displayName(): String =
    name.ifBlank { email.substringBefore('@') }

// 好：作为表达式的 when
fun statusMessage(code: Int): String = when (code) {
    200 -> "OK"
    404 -> "Not Found"
    500 -> "Internal Server Error"
    else -> "Unknown status: $code"
}

// 差：不必要的块体 (Block body)
fun isAdult(age: Int): Boolean {
    return age >= 18
}
```

### 4. 值对象使用数据类 (Value Objeler İçin Data Class'lar)

对于主要保存数据的类型，优先使用数据类 (data classes)。

```kotlin
// 好：具有 copy、equals、hashCode、toString 的数据类
data class CreateUserRequest(
    val name: String,
    val email: String,
    val role: Role = Role.USER,
)

// 好：类型安全的值类 (value class)，运行时零开销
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

## 密封类 (Sealed Class'lar) 和接口 (Interface'ler)

### 建模受限层级 (Kısıtlı Hiyerarşileri Modelleme)

```kotlin
// 好：使用密封类实现穷尽式 when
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

### API 响应的密封接口 (API Yanıtları İçin Sealed Interface'ler)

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

## 作用域函数 (Scope Fonksiyonlar)

### 何时使用每个函数 (Her Birini Ne Zaman Kullanmalı)

```kotlin
// let: 转换可空值或作用域结果 (transform nullable or scoped result)
val length: Int? = name?.let { it.trim().length }

// apply: 配置对象（返回对象本身）
val user = User().apply {
    name = "Alice"
    email = "alice@example.com"
}

// also: 副作用（返回对象本身）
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

## 扩展函数 (Extension Fonksiyonlar)

### 无需继承添加功能 (Inheritance Olmadan Fonksiyonalite Ekleme)

```kotlin
// 好：领域特定的扩展 (Domain-specific extensions)
fun String.toSlug(): String =
    lowercase()
        .replace(Regex("[^a-z0-9\\s-]"), "")
        .replace(Regex("\\s+"), "-")
        .trim('-')

fun Instant.toLocalDate(zone: ZoneId = ZoneId.systemDefault()): LocalDate =
    atZone(zone).toLocalDate()

// 好：集合扩展 (Collection extensions)
fun <T> List<T>.second(): T = this[1]

fun <T> List<T>.secondOrNull(): T? = getOrNull(1)

// 好：作用域化的扩展，不污染全局命名空间
class UserService {
    private fun User.isActive(): Boolean =
        status == Status.ACTIVE && lastLogin.isAfter(Instant.now().minus(30, ChronoUnit.DAYS))

    fun getActiveUsers(): List<User> = userRepository.findAll().filter { it.isActive() }
}
```

## 协程 (Coroutine'ler)

### 结构化并发 (Yapılandırılmış Eşzamanlılık)

```kotlin
// 好：使用 coroutineScope 实现结构化并发
suspend fun fetchUserWithPosts(userId: String): UserProfile =
    coroutineScope {
        val userDeferred = async { userService.getUser(userId) }
        val postsDeferred = async { postService.getUserPosts(userId) }

        UserProfile(
            user = userDeferred.await(),
            posts = postsDeferred.await(),
        )
    }

// 好：子协程需要独立失败时使用 supervisorScope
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

### 响应式流使用 Flow (Reactive Stream'ler İçin Flow)

```kotlin
// 好：具有适当错误处理的冷流 (cold flow)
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

// 好：Flow 操作符 (Flow operators)
fun searchUsers(query: Flow<String>): Flow<List<User>> =
    query
        .debounce(300.milliseconds)
        .distinctUntilChanged()
        .filter { it.length >= 2 }
        .mapLatest { q -> userRepository.search(q) }
        .catch { emit(emptyList()) }
```

## DSL 构建器 (DSL Builder'lar)

### 类型安全的构建器 (Tip Güvenli Builder'lar)

```kotlin
// 好：使用 @DslMarker 实现 DSL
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

## Gradle Kotlin DSL

### build.gradle.kts 配置 (build.gradle.kts Yapılandırması)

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

## 错误处理模式 (Hata İşleme Kalıpları)

### 领域操作使用 Result 类型 (Domain Operasyonları İçin Result Tipi)

```kotlin
// 好：使用 Kotlin 的 Result 或自定义密封类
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

// 好：链式处理 Result
val displayName = createUser(request)
    .map { it.name }
    .getOrElse { "Unknown" }
```

### require、check、error

```kotlin
// 好：使用清晰消息的前置条件
fun withdraw(account: Account, amount: Money): Account {
    require(amount.value > 0) { "Amount must be positive: $amount" }
    check(account.balance >= amount) { "Insufficient balance: ${account.balance} < $amount" }

    return account.copy(balance = account.balance - amount)
}
```

## 快速参考：Kotlin 惯用写法 (Hızlı Referans: Kotlin İdiyomları)

| 惯用写法 | 描述 |
|-------|-------------|
| `val` 优于 `var` | 优先使用不可变变量 |
| `data class` | 用于具有 equals/hashCode/copy 的值对象 |
| `sealed class/interface` | 用于受限类型层级 |
| `value class` | 用于零成本类型安全包装器 |
| 表达式 `when` | 穷尽式模式匹配 (Exhaustive pattern matching) |
| 安全调用 `?.` | 空安全成员访问 |
| Elvis `?:` | 可空类型的默认值 |
| `let`/`apply`/`also`/`run`/`with` | 用于整洁代码的作用域函数 |
| 扩展函数 (Extension functions) | 无需继承添加行为 |
| `copy()` | 数据类中的不可变更新 |
| `require`/`check` | 前置条件断言 |
| 协程 `async`/`await` | 结构化并发执行 (Structured concurrent execution) |
| `Flow` | 冷响应式流 (Cold reactive streams) |
| `sequence` | 惰性求值 (Lazy evaluation) |
| 委托 `by` | 无需继承复用实现 |

## 应避免的反模式 (Kaçınılması Gereken Anti-Kalıplar)

```kotlin
// 差：强制解包可空类型
val name = user!!.name

// 差：来自 Java 的平台类型泄漏
fun getLength(s: String) = s.length // 安全
fun getLength(s: String?) = s?.length ?: 0 // 处理来自 Java 的 null

// 差：可变数据类 (Mutable data classes)
data class MutableUser(var name: String, var email: String)

// 差：使用异常控制流程
try {
    val user = findUser(id)
} catch (e: NotFoundException) {
    // 不要对预期情况使用异常
}

// 好：使用可空返回值或 Result
val user: User? = findUserOrNull(id)

// 差：忽略协程作用域
GlobalScope.launch { /* 避免使用 GlobalScope */ }

// 好：使用结构化并发
coroutineScope {
    launch { /* 适当作用域化 */ }
}

// 差：深层嵌套的作用域函数
user?.let { u ->
    u.address?.let { a ->
        a.city?.let { c -> process(c) }
    }
}

// 好：直接的空安全链式调用
user?.address?.city?.let { process(it) }
```

**记住 (Hatırla)**：Kotlin 代码应简短但可读。充分利用类型系统确保安全，优先选择不可变性，并使用协程处理并发。如有疑问，让编译器帮助你。
