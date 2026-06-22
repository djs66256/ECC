---
paths:
  - "**/*.java"
translated_from: security.md
translated_at: 2026-06-22
---

# Java 安全 (Java Security)

> 本文档以 Java 特定内容扩展 [common/security.md](../common/security.md)。

## 密钥管理 (Secrets Management)

- 绝不要在源代码中硬编码 API 密钥、令牌或凭证
- 使用环境变量：`System.getenv("API_KEY")`
- 对生产环境密钥使用密钥管理器（Vault (HashiCorp Vault)、AWS Secrets Manager）
- 将包含密钥的本地配置文件保存在 `.gitignore` 中

```java
// BAD
private static final String API_KEY = "sk-abc123...";

// GOOD — environment variable
String apiKey = System.getenv("PAYMENT_API_KEY");
Objects.requireNonNull(apiKey, "PAYMENT_API_KEY must be set");
```

## SQL 注入防护 (SQL Injection Prevention)

- 始终使用参数化查询 — 绝不要将用户输入拼接进 SQL
- 使用 `PreparedStatement` 或您所用框架的参数化查询 API
- 对原生查询中使用的任何输入进行验证和清理

```java
// BAD — SQL injection via string concatenation
Statement stmt = conn.createStatement();
String sql = "SELECT * FROM orders WHERE name = '" + name + "'";
stmt.executeQuery(sql);

// GOOD — PreparedStatement with parameterized query
PreparedStatement ps = conn.prepareStatement("SELECT * FROM orders WHERE name = ?");
ps.setString(1, name);

// GOOD — JDBC template
jdbcTemplate.query("SELECT * FROM orders WHERE name = ?", mapper, name);
```

## 输入验证 (Input Validation)

- 在系统边界对所有用户输入进行验证，然后再做处理
- 在使用验证框架时，对 DTO 使用 Bean Validation（`@NotNull`、`@NotBlank`、`@Size`）
- 使用前对文件路径和用户提供的字符串进行清理
- 对未通过验证的输入予以拒绝，并给出清晰的错误消息

```java
// Validate manually in plain Java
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

## 认证与授权 (Authentication and Authorization)

- 绝不要自行实现认证加密逻辑 — 使用成熟的库
- 使用 bcrypt 或 Argon2 存储密码，绝不使用 MD5/SHA1
- 在服务边界强制执行授权检查
- 从日志中清除敏感数据 — 绝不记录密码、令牌或 PII

## 依赖安全性 (Dependency Security)

- 运行 `mvn dependency:tree` 或 `./gradlew dependencies` 审计传递依赖
- 使用 OWASP Dependency-Check 或 Snyk 扫描已知 CVE 漏洞
- 保持依赖更新 — 配置 Dependabot 或 Renovate

## 错误消息 (Error Messages)

- 绝不要在 API 响应中暴露堆栈轨迹、内部路径或 SQL 错误
- 在处理程序边界将异常映射为安全、通用的客户端消息
- 服务端记录详细错误；向客户端返回通用消息

```java
// Log the detail, return a generic message
try {
    return orderService.findById(id);
} catch (OrderNotFoundException ex) {
    log.warn("Order not found: id={}", id);
    return ApiResponse.error("Resource not found");  // generic, no internals
} catch (Exception ex) {
    log.error("Unexpected error processing order id={}", id, ex);
    return ApiResponse.error("Internal server error");  // never expose ex.getMessage()
}
```

## 参考资料 (References)

See skill: `springboot-security` 了解 Spring Security 认证与授权模式。
See skill: `quarkus-security` 了解 Quarkus 的 JWT/OIDC、RBAC 和 CDI 安全方案。
See skill: `security-review` 了解通用安全检查清单。
