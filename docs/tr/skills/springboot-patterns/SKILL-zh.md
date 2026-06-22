---
name: springboot-patterns
description: Spring Boot 架构模式、REST API 设计、分层服务、数据访问、缓存、异步处理和日志记录。用于 Java Spring Boot 后端开发工作。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Spring Boot 开发模式 (Spring Boot Development Patterns)

适用于可扩展、生产级服务的 Spring Boot 架构和 API 模式。

## 何时启用 (When to Activate)

- 使用 Spring MVC 或 WebFlux 创建 REST API
- 构建 Controller -> Service -> Repository 分层结构
- 配置 Spring Data JPA、缓存 (caching) 或异步处理 (async processing)
- 添加验证 (Validation)、异常处理 (exception handling) 或分页 (pagination)
- 为开发/预发布/生产环境设置配置文件 (profiles)
- 使用 Spring Events 或 Kafka 实现事件驱动模式 (event-driven patterns)

## REST API 结构 (REST API Structure)

```java
@RestController
@RequestMapping("/api/markets")
@Validated
class MarketController {
  private final MarketService marketService;

  MarketController(MarketService marketService) {
    this.marketService = marketService;
  }

  @GetMapping
  ResponseEntity<Page<MarketResponse>> list(
      @RequestParam(defaultValue = "0") int page,
      @RequestParam(defaultValue = "20") int size) {
    Page<Market> markets = marketService.list(PageRequest.of(page, size));
    return ResponseEntity.ok(markets.map(MarketResponse::from));
  }

  @PostMapping
  ResponseEntity<MarketResponse> create(@Valid @RequestBody CreateMarketRequest request) {
    Market market = marketService.create(request);
    return ResponseEntity.status(HttpStatus.CREATED).body(MarketResponse::from(market));
  }
}
```

## 仓储模式 (Repository Pattern) - Spring Data JPA

```java
public interface MarketRepository extends JpaRepository<MarketEntity, Long> {
  @Query("select m from MarketEntity m where m.status = :status order by m.volume desc")
  List<MarketEntity> findActive(@Param("status") MarketStatus status, Pageable pageable);
}
```

## 事务化服务层 (Transactional Service Layer)

```java
@Service
public class MarketService {
  private final MarketRepository repo;

  public MarketService(MarketRepository repo) {
    this.repo = repo;
  }

  @Transactional
  public Market create(CreateMarketRequest request) {
    MarketEntity entity = MarketEntity.from(request);
    MarketEntity saved = repo.save(entity);
    return Market.from(saved);
  }
}
```

## DTO 与验证 (DTOs and Validation)

```java
public record CreateMarketRequest(
    @NotBlank @Size(max = 200) String name,
    @NotBlank @Size(max = 2000) String description,
    @NotNull @FutureOrPresent Instant endDate,
    @NotEmpty List<@NotBlank String> categories) {}

public record MarketResponse(Long id, String name, MarketStatus status) {
  static MarketResponse from(Market market) {
    return new MarketResponse(market.id(), market.name(), market.status());
  }
}
```

## 异常处理 (Exception Handling)

```java
@ControllerAdvice
class GlobalExceptionHandler {
  @ExceptionHandler(MethodArgumentNotValidException.class)
  ResponseEntity<ApiError> handleValidation(MethodArgumentNotValidException ex) {
    String message = ex.getBindingResult().getFieldErrors().stream()
        .map(e -> e.getField() + ": " + e.getDefaultMessage())
        .collect(Collectors.joining(", "));
    return ResponseEntity.badRequest().body(ApiError.validation(message));
  }

  @ExceptionHandler(AccessDeniedException.class)
  ResponseEntity<ApiError> handleAccessDenied() {
    return ResponseEntity.status(HttpStatus.FORBIDDEN).body(ApiError.of("Forbidden"));
  }

  @ExceptionHandler(Exception.class)
  ResponseEntity<ApiError> handleGeneric(Exception ex) {
    // 使用堆栈跟踪记录意外错误
    return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
        .body(ApiError.of("Internal server error"));
  }
}
```

## 缓存 (Caching)

需要在配置类中使用 `@EnableCaching`。

```java
@Service
public class MarketCacheService {
  private final MarketRepository repo;

  public MarketCacheService(MarketRepository repo) {
    this.repo = repo;
  }

  @Cacheable(value = "market", key = "#id")
  public Market getById(Long id) {
    return repo.findById(id)
        .map(Market::from)
        .orElseThrow(() -> new EntityNotFoundException("Market not found"));
  }

  @CacheEvict(value = "market", key = "#id")
  public void evict(Long id) {}
}
```

## 异步处理 (Async Processing)

需要在配置类中使用 `@EnableAsync`。

```java
@Service
public class NotificationService {
  @Async
  public CompletableFuture<Void> sendAsync(Notification notification) {
    // 发送 email/SMS
    return CompletableFuture.completedFuture(null);
  }
}
```

## 日志记录 (Logging) - SLF4J

```java
@Service
public class ReportService {
  private static final Logger log = LoggerFactory.getLogger(ReportService.class);

  public Report generate(Long marketId) {
    log.info("generate_report marketId={}", marketId);
    try {
      // 业务逻辑
    } catch (Exception ex) {
      log.error("generate_report_failed marketId={}", marketId, ex);
      throw ex;
    }
    return new Report();
  }
}
```

## 中间件 / 过滤器 (Middleware / Filters)

```java
@Component
public class RequestLoggingFilter extends OncePerRequestFilter {
  private static final Logger log = LoggerFactory.getLogger(RequestLoggingFilter.class);

  @Override
  protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
      FilterChain filterChain) throws ServletException, IOException {
    long start = System.currentTimeMillis();
    try {
      filterChain.doFilter(request, response);
    } finally {
      long duration = System.currentTimeMillis() - start;
      log.info("req method={} uri={} status={} durationMs={}",
          request.getMethod(), request.getRequestURI(), response.getStatus(), duration);
    }
  }
}
```

## 分页与排序 (Pagination and Sorting)

```java
PageRequest page = PageRequest.of(pageNumber, pageSize, Sort.by("createdAt").descending());
Page<Market> results = marketService.list(page);
```

## 容错的外部调用 (Resilient External Calls)

```java
public <T> T withRetry(Supplier<T> supplier, int maxRetries) {
  int attempts = 0;
  while (true) {
    try {
      return supplier.get();
    } catch (Exception ex) {
      attempts++;
      if (attempts >= maxRetries) {
        throw ex;
      }
      try {
        Thread.sleep((long) Math.pow(2, attempts) * 100L);
      } catch (InterruptedException ie) {
        Thread.currentThread().interrupt();
        throw ex;
      }
    }
  }
}
```

## 速率限制 (Rate Limiting) - Filter + Bucket4j

**安全说明 (Security Note)**：`X-Forwarded-For` 头部默认是不可信的，因为客户端可以伪造它。仅在以下情况下使用转发的头部：
1. 您的应用程序位于可信的反向代理（如 nginx、AWS ALB 等）之后
2. 您已将 `ForwardedHeaderFilter` 注册为 Bean
3. 在 application properties 中配置了 `server.forward-headers-strategy=NATIVE` 或 `FRAMEWORK`
4. 您的代理已配置为覆盖（而非追加）`X-Forwarded-For` 头部

当 `ForwardedHeaderFilter` 正确配置后，`request.getRemoteAddr()` 会自动从转发的头部返回正确的客户端 IP。如果没有此配置，请直接使用 `request.getRemoteAddr()`——它返回直接的连接 IP，这是唯一可靠的值。

```java
@Component
public class RateLimitFilter extends OncePerRequestFilter {
  private final Map<String, Bucket> buckets = new ConcurrentHashMap<>();

  /*
   * 安全说明：此过滤器使用 request.getRemoteAddr() 识别客户端以进行速率限制。
   *
   * 如果您的应用程序位于反向代理（如 nginx、AWS ALB 等）之后，您必须正确配置 Spring
   * 以处理转发的头部，从而正确检测客户端 IP：
   *
   * 1. 在 application.properties/yaml 中设置 server.forward-headers-strategy=NATIVE（适用于云平台）
   *    或 FRAMEWORK
   * 2. 如果使用 FRAMEWORK 策略，请注册 ForwardedHeaderFilter：
   *
   *    @Bean
   *    ForwardedHeaderFilter forwardedHeaderFilter() {
   *        return new ForwardedHeaderFilter();
   *    }
   *
   * 3. 确保您的代理覆盖（而非追加）X-Forwarded-For 头部以防止伪造
   * 4. 为您的容器配置 server.tomcat.remoteip.trusted-proxies 或等效设置
   *
   * 如果没有此配置，request.getRemoteAddr() 将返回代理 IP 而非客户端 IP。
   * 不要直接读取 X-Forwarded-For——在没有可信代理处理的情况下，它很容易被伪造。
   */
  @Override
  protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
      FilterChain filterChain) throws ServletException, IOException {
    // 当 ForwardedHeaderFilter 已配置时，getRemoteAddr() 返回正确的客户端 IP，
    // 否则返回直接连接 IP。不要直接信任 X-Forwarded-For 头部，因为没有正确的代理配置。
    String clientIp = request.getRemoteAddr();

    Bucket bucket = buckets.computeIfAbsent(clientIp,
        k -> Bucket.builder()
            .addLimit(Bandwidth.classic(100, Refill.greedy(100, Duration.ofMinutes(1))))
            .build());

    if (bucket.tryConsume(1)) {
      filterChain.doFilter(request, response);
    } else {
      response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
    }
  }
}
```

## 后台任务 (Background Jobs)

使用 Spring 的 `@Scheduled` 或与消息队列集成（例如 Kafka、SQS、RabbitMQ）。保持处理器幂等 (idempotent) 且可观测 (observable)。

## 可观测性 (Observability)

- 使用 Logback encoder 的结构化日志记录（JSON）
- 指标：Micrometer + Prometheus/OTel
- 追踪：使用 OpenTelemetry 或 Brave 后端的 Micrometer Tracing

## 生产环境默认值 (Production Defaults)

- 优先使用构造器注入 (constructor injection)，避免字段注入 (field injection)
- 启用 `spring.mvc.problemdetails.enabled=true` 以支持 RFC 7807 错误（Spring Boot 3+）
- 根据工作负载配置 HikariCP 连接池大小，设置超时时间
- 查询时使用 `@Transactional(readOnly = true)`
- 使用 `@NonNull` 和适当的 `Optional` 强制空安全 (null-safety)

**请记住**：保持 Controller 薄、Service 专注、Repository 简单，并集中处理错误。针对可维护性和可测试性进行优化。
