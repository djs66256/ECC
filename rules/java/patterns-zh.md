---
paths:
  - "**/*.java"
translated_from: patterns.md
translated_at: 2026-06-22
---
# Java 模式 (Java Patterns)

> 本文档扩展了 [common/patterns.md](../common/patterns.md)，增加了 Java 特定的内容。

## 仓储模式 (Repository Pattern)

将数据访问封装在接口之后：

```java
public interface OrderRepository {
    Optional<Order> findById(Long id);
    List<Order> findAll();
    Order save(Order order);
    void deleteById(Long id);
}
```

具体实现处理存储细节（JPA、JDBC，以及测试用的内存实现）。

## 服务层 (Service Layer)

业务逻辑放在服务类中；保持控制器和仓库的轻薄：

```java
public class OrderService {
    private final OrderRepository orderRepository;
    private final PaymentGateway paymentGateway;

    public OrderService(OrderRepository orderRepository, PaymentGateway paymentGateway) {
        this.orderRepository = orderRepository;
        this.paymentGateway = paymentGateway;
    }

    public OrderSummary placeOrder(CreateOrderRequest request) {
        var order = Order.from(request);
        paymentGateway.charge(order.total());
        var saved = orderRepository.save(order);
        return OrderSummary.from(saved);
    }
}
```

## 构造器注入 (Constructor Injection)

始终使用构造器注入（constructor injection）—— 绝不使用字段注入（field injection）：

```java
// 推荐 — 构造器注入（可测试、不可变）
public class NotificationService {
    private final EmailSender emailSender;

    public NotificationService(EmailSender emailSender) {
        this.emailSender = emailSender;
    }
}

// 不推荐 — 字段注入（不使用反射则无法测试，依赖框架魔法）
public class NotificationService {
    @Inject // 或 @Autowired
    private EmailSender emailSender;
}
```

## DTO 映射 (DTO Mapping)

使用 record 作为 DTO。在服务/控制器边界进行映射：

```java
public record OrderResponse(Long id, String customer, BigDecimal total) {
    public static OrderResponse from(Order order) {
        return new OrderResponse(order.getId(), order.getCustomerName(), order.getTotal());
    }
}
```

## 构建器模式 (Builder Pattern)

用于具有多个可选参数的对象：

```java
public class SearchCriteria {
    private final String query;
    private final int page;
    private final int size;
    private final String sortBy;

    private SearchCriteria(Builder builder) {
        this.query = builder.query;
        this.page = builder.page;
        this.size = builder.size;
        this.sortBy = builder.sortBy;
    }

    public static class Builder {
        private String query = "";
        private int page = 0;
        private int size = 20;
        private String sortBy = "id";

        public Builder query(String query) { this.query = query; return this; }
        public Builder page(int page) { this.page = page; return this; }
        public Builder size(int size) { this.size = size; return this; }
        public Builder sortBy(String sortBy) { this.sortBy = sortBy; return this; }
        public SearchCriteria build() { return new SearchCriteria(this); }
    }
}
```

## 领域模型的密封类型 (Sealed Types for Domain Models)

```java
public sealed interface PaymentResult permits PaymentSuccess, PaymentFailure {
    record PaymentSuccess(String transactionId, BigDecimal amount) implements PaymentResult {}
    record PaymentFailure(String errorCode, String message) implements PaymentResult {}
}

// 穷尽处理（Java 21+）
String message = switch (result) {
    case PaymentSuccess s -> "Paid: " + s.transactionId();
    case PaymentFailure f -> "Failed: " + f.errorCode();
};
```

## API 响应封装 (API Response Envelope)

统一的 API 响应：

```java
public record ApiResponse<T>(boolean success, T data, String error) {
    public static <T> ApiResponse<T> ok(T data) {
        return new ApiResponse<>(true, data, null);
    }
    public static <T> ApiResponse<T> error(String message) {
        return new ApiResponse<>(false, null, message);
    }
}
```

## 参考 (References)

- 参考 skill：`springboot-patterns`，了解 Spring Boot 架构模式。
- 参考 skill：`quarkus-patterns`，了解 Quarkus 架构模式（REST、Panache 和消息传递）。
- 参考 skill：`jpa-patterns`，了解实体设计和查询优化。
