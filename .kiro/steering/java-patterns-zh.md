---
inclusion: fileMatch
fileMatchPattern: "*.java"
description: Java 特有模式、Spring Boot 及企业最佳实践。
translated_from: java-patterns.md
translated_at: 2026-06-21
---

# Java 模式

> 此文件使用 Java 特有内容扩展通用模式。

## 不可变性 (Immutability)

- 对于值类型优先使用 `record`（Java 16+）
- 默认将字段标记为 `final` — 仅在必要时使用可变状态
- 返回防御性副本：`List.copyOf()`、`Map.copyOf()`

```java
public record OrderSummary(Long id, String customerName, BigDecimal total) {}
```

## 现代 Java 特性 (Modern Java Features)

- **Records**：用于 DTO 和值类型（Java 16+）
- **密封类 (Sealed classes)**：用于封闭的类型层级（Java 17+）
- **模式匹配 (Pattern matching)**：配合 `instanceof` 使用（Java 16+）
- **Switch 表达式 (Switch expressions)**：使用箭头语法（Java 14+）

```java
public sealed interface PaymentResult permits PaymentSuccess, PaymentFailure {}
record PaymentSuccess(String transactionId, BigDecimal amount) implements PaymentResult {}
record PaymentFailure(String errorCode, String message) implements PaymentResult {}
```

## 构造器注入 (Constructor Injection)

始终使用构造器注入 — 绝不使用字段注入：

```java
// 正确做法
public class NotificationService {
    private final EmailSender emailSender;
    public NotificationService(EmailSender emailSender) {
        this.emailSender = emailSender;
    }
}

// 错误做法 — 字段注入
@Inject private EmailSender emailSender;
```

## 仓储模式 (Repository Pattern)

```java
public interface OrderRepository {
    Optional<Order> findById(Long id);
    List<Order> findAll();
    Order save(Order order);
    void deleteById(Long id);
}
```

## Optional 使用规范 (Optional Usage)

- 在可能无结果的查找方法中返回 `Optional<T>`
- 使用 `map()`、`flatMap()`、`orElseThrow()` — 绝不在没有 `isPresent()` 的情况下调用 `get()`
- 绝不将 `Optional` 用作字段类型或方法参数

## 错误处理 (Error Handling)

- 对于领域错误优先使用非受检异常
- 创建继承自 `RuntimeException` 的领域特定异常
- 绝不在 API 响应中暴露堆栈跟踪

```java
public class OrderNotFoundException extends RuntimeException {
    public OrderNotFoundException(Long id) {
        super("Order not found: id=" + id);
    }
}
```

## 安全 (Security)

- 绝不硬编码密钥 — 使用 `System.getenv("API_KEY")`
- 始终使用参数化查询（`PreparedStatement`、JPA、JDBC 模板）
- 在 DTO 上使用 Bean Validation（`@NotNull`、`@NotBlank`、`@Size`）
- 使用 bcrypt 或 Argon2 存储密码

## 测试 (Testing)

- JUnit 5 配合 AssertJ 实现流畅断言
- Mockito 用于模拟依赖
- Testcontainers 用于集成测试
- 使用 JaCoCo 实现 80% 以上覆盖率目标

```java
@Test
@DisplayName("findById 在订单存在时返回订单")
void findById_existingOrder_returnsOrder() {
    var order = new Order(1L, "Alice", BigDecimal.TEN);
    when(orderRepository.findById(1L)).thenReturn(Optional.of(order));
    var result = orderService.findById(1L);
    assertThat(result.customerName()).isEqualTo("Alice");
}
```

## 参考 (Reference)

有关 Java 特定的审查和构建错误解析，请参阅 agents：`java-reviewer`、`java-build-resolver`。
有关框架特定的指导，请参阅 skills：`springboot-patterns`、`jpa-patterns`。
