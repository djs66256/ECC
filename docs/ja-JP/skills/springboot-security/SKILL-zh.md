---
name: springboot-security
description: Spring Security 在 Java Spring Boot 服务中用于认证/授权、验证、CSRF、密钥、标头、速率限制和依赖安全的最佳实践。
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Spring Boot 安全审查

在添加认证、处理输入、创建端点或处理密钥时使用。

## 认证

- 优先使用无状态 JWT 或带撤销列表的不透明令牌
- 会话使用 `httpOnly`、`Secure`、`SameSite=Strict` Cookie
- 在 `OncePerRequestFilter` 或资源服务器中验证令牌

```java
@Component
public class JwtAuthFilter extends OncePerRequestFilter {
  private final JwtService jwtService;

  public JwtAuthFilter(JwtService jwtService) {
    this.jwtService = jwtService;
  }

  @Override
  protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
      FilterChain chain) throws ServletException, IOException {
    String header = request.getHeader(HttpHeaders.AUTHORIZATION);
    if (header != null && header.startsWith("Bearer ")) {
      String token = header.substring(7);
      Authentication auth = jwtService.authenticate(token);
      SecurityContextHolder.getContext().setAuthentication(auth);
    }
    chain.doFilter(request, response);
  }
}
```

## 授权

- 启用方法级安全：`@EnableMethodSecurity`
- 使用 `@PreAuthorize("hasRole('ADMIN')")` 或 `@PreAuthorize("@authz.canEdit(#id)")`
- 默认拒绝，仅公开必要的作用域

## 输入验证

- 在控制器中使用 `@Valid` 进行 Bean Validation
- 对 DTO 应用约束：`@NotBlank`、`@Email`、`@Size`、自定义验证器
- 在渲染前使用白名单对 HTML 进行清理

## SQL 注入防护

- 使用 Spring Data 仓库或参数化查询
- 对原生查询使用 `:param` 绑定，不要拼接字符串

## CSRF 保护

- 对于浏览器会话应用，启用 CSRF 并在表单/标头中包含令牌
- 对于使用 Bearer 令牌的纯 API，禁用 CSRF 并依赖无状态认证

```java
http
  .csrf(csrf -> csrf.disable())
  .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
```

## 密钥管理

- 不要将密钥包含在源代码中。从环境变量或 vault 读取
- 保持 `application.yml` 不含凭证信息，使用占位符
- 定期轮换令牌和数据库凭证

## 安全标头

```java
http
  .headers(headers -> headers
    .contentSecurityPolicy(csp -> csp
      .policyDirectives("default-src 'self'"))
    .frameOptions(HeadersConfigurer.FrameOptionsConfig::sameOrigin)
    .xssProtection(Customizer.withDefaults())
    .referrerPolicy(rp -> rp.policy(ReferrerPolicyHeaderWriter.ReferrerPolicy.NO_REFERRER)));
```

## 速率限制

- 对高开销端点应用 Bucket4j 或网关级限制
- 记录突发流量并发送告警，返回附带重试提示的 429 状态码

## 依赖安全性

- 在 CI 中运行 OWASP Dependency Check / Snyk
- 将 Spring Boot 和 Spring Security 保持在受支持的版本
- 在存在已知 CVE 时使构建失败

## 日志记录与 PII

- 不要记录密钥、令牌、密码、完整的 PAN 数据
- 编辑敏感字段并使用结构化 JSON 日志记录

## 文件上传

- 验证大小、内容类型和扩展名
- 存储在 Web 根目录之外，必要时进行扫描

## 发布前检查清单

- [ ] 认证令牌已正确验证并过期
- [ ] 所有敏感路径都有授权保护
- [ ] 所有输入均已验证和清理
- [ ] 没有字符串拼接的 SQL
- [ ] CSRF 防护配置与应用类型匹配
- [ ] 密钥已外部化且未提交
- [ ] 安全标头已配置
- [ ] API 已设置速率限制
- [ ] 依赖项已扫描且为最新
- [ ] 日志中无敏感数据

**注意**: 默认拒绝、验证输入、应用最小权限、优先通过配置实现安全。
