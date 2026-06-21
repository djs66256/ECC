---
paths:
  - "**/*.java"
translated_from: security.md
translated_at: 2026-06-21
---
# Java 安全

> 此文件使用 Java 特定的内容扩展了 [common/security.md](../common/security.md)。

## 密钥管理

- 不要将 API 密钥、令牌和凭据硬编码到源代码中
- 使用环境变量：`System.getenv("API_KEY")`
- 生产环境密钥使用密钥管理器（Vault、AWS Secrets Manager）
- 包含密钥的本地配置文件应添加到 `.gitignore`

```java
// BAD
private static final String API_KEY = "sk-abc123...";

// GOOD — 环境变量
String apiKey = System.getenv("PAYMENT_API_KEY");
Objects.requireNonNull(apiKey, "PAYMENT_API_KEY must be set");
```

## SQL 注入防护

- 始终使用参数化查询 — 不要将用户输入拼接到 SQL 中
- 使用 `PreparedStatement` 或框架的参数化查询 API
- 所有用于原生查询的输入必须经过验证和清理

```java
// BAD — 字符串拼接导致 SQL 注入
Statement stmt = conn.createStatement();
String sql = "SELECT * FROM orders WHERE name = '" + name + "'";
stmt.executeQuery(sql);

// GOOD — 使用 PreparedStatement 的参数化查询
PreparedStatement ps = conn.prepareStatement("SELECT * FROM orders WHERE name = ?");
ps.setString(1, name);

// GOOD — 使用 JDBC 模板
jdbcTemplate.query("SELECT * FROM orders WHERE name = ?", mapper, name);
```

## 输入验证

- 在处理之前，在系统边界验证所有用户输入
- 使用验证框架时，在 DTO 上使用 Bean Validation（`@NotNull`、`@NotBlank`、`@Size`）
- 文件路径和用户提供的字符串在使用前必须清理
- 验证失败的输入应使用明确的错误消息拒绝

```java
// 纯 Java 中的手动验证
public Order createOrder(String customerName, BigDecimal amount) {
    if (customerName == null || customerName.isBlank()) {
        throw new IllegalArgumentException("Customer name is required");
    }
    if (amount == null || amount.compareTo(BigDecimal.ZERO) <= 0) {
        throw new IllegalArgumentException("Amount must be positive");
    }
    return new Order(customerName, amount);
}
```

## 认证与授权

- 不要自行实现加密 — 使用成熟的库
- 密码使用 bcrypt 或 Argon2 存储，不要使用 MD5/SHA1
- 在服务边界强制进行授权检查
- 从日志中清除敏感数据 — 不要记录密码、令牌和 PII

## 依赖安全性

- 使用 `mvn dependency:tree` 或 `./gradlew dependencies` 审计传递依赖
- 使用 OWASP Dependency-Check 或 Snyk 扫描已知 CVE
- 保持依赖项更新 — 配置 Dependabot 或 Renovate

## 错误消息

- 不要在 API 响应中暴露堆栈跟踪、内部路径和 SQL 错误
- 在处理器边界将异常映射为安全的通用客户端消息
- 详细错误在服务器端记录；向客户端返回通用消息

```java
// 记录详细信息，返回通用消息
try {
    return orderService.findById(id);
} catch (OrderNotFoundException ex) {
    log.warn("Order not found: id={}", id);
    return ApiResponse.error("Resource not found");  // 通用，不包含内部信息
} catch (Exception ex) {
    log.error("Unexpected error processing order id={}", id, ex);
    return ApiResponse.error("Internal server error");  // 不暴露 ex.getMessage()
}
```

## 参考

技能: `springboot-security` 请参考 Spring Security 的认证与授权模式。
技能: `quarkus-security` 请参考包含 JWT/OIDC、RBAC、CDI 的 Quarkus 安全机制。
技能: `security-review` 请参考通用安全检查清单。
