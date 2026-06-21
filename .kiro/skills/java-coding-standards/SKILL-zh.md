---
name: java-coding-standards
description: "适用于 Spring Boot 和 Quarkus 服务的 Java 编码标准：命名、不可变性、Optional 使用、Streams、异常、泛型、CDI、响应式模式和项目布局。自动应用框架特定约定。"
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Java 编码标准 (Java Coding Standards)

可读、可维护的 Java (17+) 代码标准，适用于 Spring Boot 和 Quarkus 服务。

## 何时使用 (When to Use)

- 编写或审查 Spring Boot 或 Quarkus 项目中的 Java 代码
- 强制执行命名、不可变性或异常处理约定
- 使用 Record、Sealed Class 或模式匹配 (Pattern Matching)（Java 17+）
- 审查 Optional、Stream 或泛型的使用
- 组织包结构和项目布局
- **[QUARKUS]**：使用 CDI 作用域、Panache 实体或响应式管道 (Reactive Pipelines)

## 工作原理 (How It Works)

### 框架检测 (Framework Detection)

在应用标准之前，从构建文件中检测框架：

- 构建文件包含 `quarkus` → 应用 **[QUARKUS]** 约定
- 构建文件包含 `spring-boot` → 应用 **[SPRING]** 约定
- 未检测到两者 → 仅应用共享约定

## 核心原则 (Core Principles)

- 清晰优先于巧妙
- 默认为不可变；最小化共享可变状态
- 快速失败并抛出有意义的异常
- 一致的命名和包结构
- **[QUARKUS]**：倾向于构建时处理而非运行时处理；尽可能避免运行时反射

## 示例 (Examples)

以下各节展示了 Spring Boot、Quarkus 和共享 Java 示例的具体代码，
涵盖命名、不可变性、依赖注入、响应式代码、异常、
项目布局、日志记录、配置和测试。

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

## 响应式模式 [QUARKUS] (Reactive Patterns [QUARKUS])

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

- 对领域错误使用非受检异常 (Unchecked Exception)；将技术异常包装上下文信息
- 创建领域特定异常（例如 `MarketNotFoundException`）
- 避免宽泛的 `catch (Exception ex)`，除非在中心位置重新抛出或记录日志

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

- 避免裸类型 (Raw Type)；声明泛型参数
- 倾向于使用有界泛型 (Bounded Generics) 实现可复用的工具方法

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

## 格式化与风格 (Formatting and Style)

- 统一使用 2 或 4 个空格（项目标准）
- 每个文件一个公开顶层类型
- 保持方法简短聚焦；提取辅助方法
- 成员顺序：常量、字段、构造器、公开方法、受保护方法、私有方法

## 应避免的代码坏味 (Code Smells to Avoid)

- 长参数列表 → 使用 DTO/建造者模式
- 深层嵌套 → 提前返回
- 魔法数字 → 命名常量
- 静态可变状态 → 优先使用依赖注入
- 静默捕获块 → 记录日志并采取行动或重新抛出
- **[QUARKUS]**：在应使用 `@ApplicationScoped` 时使用 `@Singleton` — 会破坏代理和拦截
- **[QUARKUS]**：混用 `quarkus-resteasy-reactive` 和 `quarkus-resteasy`（经典版）— 选择其中一套
- **[QUARKUS]**：在同一有界上下文中同时使用 Panache Active Record 和 Repository 模式 — 选择其中一种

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

- 仅在不可避免时接受 `@Nullable`；否则使用 `@NonNull`
- 在输入上使用 Bean Validation（`@NotNull`、`@NotBlank`）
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

### 共享 (Shared)
- JUnit 5 + AssertJ 用于流畅的断言
- Mockito 用于模拟；尽可能避免部分模拟
- 倾向于确定性测试；不使用隐式休眠

### [SPRING]
- `@WebMvcTest` 用于控制器切片，`@DataJpaTest` 用于仓库切片
- `@SpringBootTest` 保留给完整集成测试
- `@MockBean` 用于替换 Spring 上下文中的 Bean

### [QUARKUS]
- 普通 JUnit 5 + Mockito 用于单元测试（无需 `@QuarkusTest`）
- `@QuarkusTest` 保留给 CDI 集成测试
- `@InjectMock` 用于替换集成测试中的 CDI Bean
- Dev Services 用于数据库/Kafka/Redis — 在 Dev Services 满足需求时避免手动配置 Testcontainers
- `@QuarkusTestResource` 用于自定义外部服务生命周期管理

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

**记住**：保持代码有意向、有类型、可观察。优先考虑可维护性而非微观优化，除非经证明有必要进行优化。
