---
name: java-coding-standards
description: "适用于 Spring Boot 和 Quarkus 服务的 Java 编码规范：命名、不可变性 (immutability)、Optional 使用、Streams、异常、泛型 (generics)、CDI、响应式 (reactive) 模式和项目结构。自动应用框架特定的约定。"
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# Java 编码规范 (Java Coding Standards)

适用于 Spring Boot 和 Quarkus 服务中可读、可维护的 Java 17+ 代码规范。

## 何时使用 (When to Use)

- 在 Spring Boot 或 Quarkus 项目中编写或审查 Java 代码
- 强制实施命名、不可变性 (immutability) 或异常处理约定
- 使用 records（记录类型）、sealed classes（密封类）或 pattern matching（模式匹配）（Java 17+）
- 审查 Optional、Streams 或泛型 (generics) 的使用
- 组织包结构和项目布局
- **[QUARKUS]**：使用 CDI 作用域、Panache 实体 (entities) 或响应式 (reactive) 管道

## 工作原理 (How It Works)

### 框架检测 (Framework Detection)

在应用规范之前，从构建文件确定框架：

- 构建文件包含 `quarkus` → 应用 **[QUARKUS]** 约定
- 构建文件包含 `spring-boot` → 应用 **[SPRING]** 约定
- 均未检测到 → 仅应用共享约定

## 核心原则 (Core Principles)

- 优先选择清晰而非精巧
- 默认不可变 (immutable)；最小化共享可变状态
- 快速失败 (fail fast)，附带有意义的异常
- 一致的命名和包结构
- **[QUARKUS]**：优先构建时 (build-time) 处理而非运行时 (runtime) 处理；尽可能避免运行时反射

## 示例 (Examples)

以下各节展示具体的 Spring Boot、Quarkus 和共享 Java 示例，涵盖命名、不可变性 (immutability)、依赖注入、响应式 (reactive) 代码、异常、项目布局、日志记录、配置和测试。

## 命名 (Naming)

```java
// PASS: Classes/Records: PascalCase
public class MarketService {}
public record Money(BigDecimal amount, Currency currency) {}

// PASS: Methods/fields: camelCase
private final MarketRepository marketRepository;
public Market findBySlug(String slug) {}

// PASS: Constants: UPPER_SNAKE_CASE
private static final int MAX_PAGE_SIZE = 100;

// PASS: [QUARKUS] JAX-RS resources named as *Resource, not *Controller
public class MarketResource {}

// PASS: [SPRING] REST controllers named as *Controller
public class MarketController {}
```

## 不可变性 (Immutability)

```java
// PASS: Favor records and final fields
public record MarketDto(Long id, String name, MarketStatus status) {}

public class Market {
  private final Long id;
  private final String name;
  // getters only, no setters
}

// PASS: [QUARKUS] Panache active-record entities use public fields (Quarkus convention)
@Entity
public class Market extends PanacheEntity {
  public String name;
  public MarketStatus status;
  // Panache generates accessors at build time; public fields are idiomatic here
}

// PASS: [QUARKUS] Panache MongoDB entities
@MongoEntity(collection = "markets")
public class Market extends PanacheMongoEntity {
  public String name;
  public MarketStatus status;
}
```

## Optional 使用 (Optional Usage)

```java
// PASS: Return Optional from find* methods
// [SPRING]
Optional<Market> market = marketRepository.findBySlug(slug);

// [QUARKUS] Panache
Optional<Market> market = Market.find("slug", slug).firstResultOptional();

// PASS: Map/flatMap instead of get()
return market
    .map(MarketResponse::from)
    .orElseThrow(() -> new EntityNotFoundException("Market not found"));
```

## Streams 最佳实践 (Streams Best Practices)

```java
// PASS: Use streams for transformations, keep pipelines short
List<String> names = markets.stream()
    .map(Market::name)
    .filter(Objects::nonNull)
    .toList();

// FAIL: Avoid complex nested streams; prefer loops for clarity
```

## 依赖注入 (Dependency Injection)

```java
// PASS: [SPRING] Constructor injection (preferred over @Autowired on fields)
@Service
public class MarketService {
  private final MarketRepository marketRepository;

  public MarketService(MarketRepository marketRepository) {
    this.marketRepository = marketRepository;
  }
}

// PASS: [QUARKUS] Constructor injection
@ApplicationScoped
public class MarketService {
  private final MarketRepository marketRepository;

  @Inject
  public MarketService(MarketRepository marketRepository) {
    this.marketRepository = marketRepository;
  }
}

// PASS: [QUARKUS] Package-private field injection (acceptable in Quarkus — avoids proxy issues)
@ApplicationScoped
public class MarketService {
  @Inject
  MarketRepository marketRepository;
}

// FAIL: [SPRING] Field injection with @Autowired
@Autowired
private MarketRepository marketRepository; // use constructor injection

// FAIL: [QUARKUS] @Singleton when interception or lazy init is needed
@Singleton // non-proxyable — use @ApplicationScoped instead
public class MarketService {}
```

## 响应式模式 (Reactive Patterns) [QUARKUS]

```java
// PASS: Return Uni/Multi from reactive endpoints
@GET
@Path("/{slug}")
public Uni<Market> findBySlug(@PathParam("slug") String slug) {
  return Market.find("slug", slug)
      .<Market>firstResult()
      .onItem().ifNull().failWith(() -> new MarketNotFoundException(slug));
}

// PASS: Non-blocking pipeline composition
public Uni<OrderConfirmation> placeOrder(OrderRequest req) {
  return validateOrder(req)
      .chain(valid -> persistOrder(valid))
      .chain(order -> notifyFulfillment(order));
}

// FAIL: Blocking call inside a Uni/Multi pipeline
public Uni<Market> find(String slug) {
  Market m = Market.find("slug", slug).firstResult(); // BLOCKING — breaks event loop
  return Uni.createFrom().item(m);
}

// FAIL: Subscribing more than once to a shared Uni
Uni<Market> shared = fetchMarket(slug);
shared.subscribe().with(m -> log(m));
shared.subscribe().with(m -> cache(m)); // double subscribe — use Uni.memoize()
```

## 异常 (Exceptions)

- 对领域错误使用非受检异常 (unchecked exceptions)；包装技术异常并附加上下文
- 创建领域特定异常（例如 `MarketNotFoundException`）
- 避免宽泛的 `catch (Exception ex)`，除非在集中位置重新抛出或记录日志

```java
throw new MarketNotFoundException(slug);
```

### 集中式异常处理 (Centralised Exception Handling)

```java
// [SPRING]
@RestControllerAdvice
public class GlobalExceptionHandler {
  @ExceptionHandler(MarketNotFoundException.class)
  public ResponseEntity<ErrorResponse> handle(MarketNotFoundException ex) {
    return ResponseEntity.status(404).body(ErrorResponse.from(ex));
  }
}

// [QUARKUS] Option A: ExceptionMapper
@Provider
public class MarketNotFoundMapper implements ExceptionMapper<MarketNotFoundException> {
  @Override
  public Response toResponse(MarketNotFoundException ex) {
    return Response.status(404).entity(ErrorResponse.from(ex)).build();
  }
}

// [QUARKUS] Option B: @ServerExceptionMapper (RESTEasy Reactive)
@ServerExceptionMapper
public RestResponse<ErrorResponse> handle(MarketNotFoundException ex) {
  return RestResponse.status(Status.NOT_FOUND, ErrorResponse.from(ex));
}
```

## 泛型与类型安全 (Generics and Type Safety)

- 避免原始类型 (raw types)；声明泛型参数
- 优先使用有界泛型 (bounded generics) 实现可复用的工具方法

```java
public <T extends Identifiable> Map<Long, T> indexById(Collection<T> items) { ... }
```

## 项目结构 (Project Structure)

### [SPRING] Maven/Gradle

```
src/main/java/com/example/app/
  config/
  controller/
  service/
  repository/
  domain/
  dto/
  util/
src/main/resources/
  application.yml
src/test/java/... (mirrors main)
```

### [QUARKUS] Maven/Gradle

```
src/main/java/com/example/app/
  config/              # @ConfigMapping, @ConfigProperty beans, Producers
  resource/            # JAX-RS resources (not "controller")
  service/
  repository/          # PanacheRepository implementations (if not using active record)
  domain/              # JPA/Panache entities, MongoDB entities
  dto/
  util/
  mapper/              # MapStruct mappers (if used)
src/main/resources/
  application.properties   # Quarkus convention (YAML supported with quarkus-config-yaml)
  import.sql               # Hibernate auto-import for dev/test
src/test/java/... (mirrors main)
```

## 格式与风格 (Formatting and Style)

- 统一使用 2 或 4 个空格（项目标准）
- 每个文件一个公开顶级类型 (public top-level type)
- 保持方法简短且聚焦；提取辅助方法
- 成员排序：常量、字段、构造器、公有方法、受保护方法、私有方法

## 应避免的代码坏味 (Code Smells to Avoid)

- 长参数列表 → 使用 DTO/构建器 (builder)
- 深层嵌套 → 提前返回 (early returns)
- 魔数 (magic numbers) → 命名常量
- 静态可变状态 → 优先使用依赖注入
- 静默 catch 块 → 记录日志并处理或重新抛出
- **[QUARKUS]**：本应使用 `@ApplicationScoped` 却用了 `@Singleton` — 破坏代理和拦截机制
- **[QUARKUS]**：混用 `quarkus-resteasy-reactive` 和 `quarkus-resteasy`（经典版）— 只选一个技术栈
- **[QUARKUS]**：在同一个限界上下文 (bounded context) 中同时使用 Panache 活动记录 (active-record) 和仓库模式 (repository pattern) — 只选一种

## 日志记录 (Logging)

```java
// [SPRING] SLF4J
private static final Logger log = LoggerFactory.getLogger(MarketService.class);
log.info("fetch_market slug={}", slug);
log.error("failed_fetch_market slug={}", slug, ex);

// [QUARKUS] JBoss Logging (default, zero-cost at build time)
private static final Logger log = Logger.getLogger(MarketService.class);
log.infof("fetch_market slug=%s", slug);
log.errorf(ex, "failed_fetch_market slug=%s", slug);

// [QUARKUS] Alternative: simplified logging with @Inject
@Inject
Logger log; // CDI-injected, scoped to declaring class
```

## 空值处理 (Null Handling)

- 仅在无法避免时接受 `@Nullable`；否则使用 `@NonNull`
- 对输入使用 Bean Validation（`@NotNull`、`@NotBlank`）
- **[QUARKUS]**：在 `@BeanParam`、`@RestForm` 和请求体参数上应用 `@Valid`

## 配置 (Configuration)

```java
// [SPRING] @ConfigurationProperties
@ConfigurationProperties(prefix = "market")
public record MarketProperties(int maxPageSize, Duration cacheTtl) {}

// [QUARKUS] @ConfigMapping (type-safe, build-time validated)
@ConfigMapping(prefix = "market")
public interface MarketConfig {
  int maxPageSize();
  Duration cacheTtl();
}

// [QUARKUS] Simple values with @ConfigProperty
@ConfigProperty(name = "market.max-page-size", defaultValue = "100")
int maxPageSize;
```

## 测试预期 (Testing Expectations)

### 共享规范
- JUnit 5 + AssertJ 用于流畅断言 (fluent assertions)
- Mockito 用于模拟 (mocking)；尽可能避免部分模拟 (partial mocks)
- 优先使用确定性测试；不使用隐藏的 sleep

### [SPRING]
- `@WebMvcTest` 用于控制器切片测试，`@DataJpaTest` 用于仓库切片测试
- `@SpringBootTest` 仅用于完整集成测试
- `@MockBean` 用于替换 Spring 上下文中的 bean

### [QUARKUS]
- 纯 JUnit 5 + Mockito 用于单元测试（不使用 `@QuarkusTest`）
- `@QuarkusTest` 仅用于 CDI 集成测试
- `@InjectMock` 用于替换集成测试中的 CDI bean
- Dev Services 用于数据库/Kafka/Redis — 在 Dev Services 满足需求时避免手动搭建 Testcontainers
- `@QuarkusTestResource` 用于自定义外部服务生命周期

```java
// [SPRING] Controller test
@WebMvcTest(MarketController.class)
class MarketControllerTest {
  @Autowired MockMvc mockMvc;
  @MockBean MarketService marketService;
}

// [QUARKUS] Integration test
@QuarkusTest
class MarketResourceTest {
  @InjectMock
  MarketService marketService;

  @Test
  void should_return_404_when_market_not_found() {
    given().when().get("/markets/unknown").then().statusCode(404);
  }
}

// [QUARKUS] Unit test (no CDI, no @QuarkusTest)
@ExtendWith(MockitoExtension.class)
class MarketServiceTest {
  @Mock MarketRepository marketRepository;
  @InjectMocks MarketService marketService;
}
```

**记住 (Remember)**：保持代码意图明确、类型安全且可观测。优先考虑可维护性而非微观优化，除非有证据证明优化是必要的。
