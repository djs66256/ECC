---
name: springboot-security
description: 在 Java Spring Boot 服务中，对身份验证/授权、校验、CSRF、密钥、安全标头、限流和依赖安全的最佳实践。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# Spring Boot 安全审查 (Spring Boot Security Review)

在添加身份验证、处理输入、创建端点或处理密钥时使用。

## 何时激活 (When to Activate)

- 添加身份验证（JWT、OAuth2、基于会话）
- 实现授权（@PreAuthorize、基于角色的访问）
- 校验用户输入（Bean Validation、自定义校验器）
- 配置 CORS、CSRF 或安全标头
- 管理密钥（Vault、环境变量）
- 添加限流或暴力破解防护
- 扫描依赖项中的 CVE

## 身份验证 (Authentication)

- 优先使用无状态 JWT 或带撤销列表的不透明令牌
- 对会话使用 `httpOnly`、`Secure`、`SameSite=Strict` cookie
- 使用 `OncePerRequestFilter` 或资源服务器校验令牌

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

## 授权 (Authorization)

- 启用方法安全：`@EnableMethodSecurity`
- 使用 `@PreAuthorize("hasRole('ADMIN')")` 或 `@PreAuthorize("@authz.canEdit(#id)")`
- 默认拒绝；只暴露所需的作用域

```java
@RestController
@RequestMapping("/api/admin")
public class AdminController {

  @PreAuthorize("hasRole('ADMIN')")
  @GetMapping("/users")
  public List<UserDto> listUsers() {
    return userService.findAll();
  }

  @PreAuthorize("@authz.isOwner(#id, authentication)")
  @DeleteMapping("/users/{id}")
  public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
    userService.delete(id);
    return ResponseEntity.noContent().build();
  }
}
```

## 输入校验 (Input Validation)

- 在控制器中使用带有 `@Valid` 的 Bean Validation
- 在 DTO 上应用约束：`@NotBlank`、`@Email`、`@Size`、自定义校验器
- 在渲染前使用白名单清理所有 HTML

```java
// BAD: No validation
@PostMapping("/users")
public User createUser(@RequestBody UserDto dto) {
  return userService.create(dto);
}

// GOOD: Validated DTO
public record CreateUserDto(
    @NotBlank @Size(max = 100) String name,
    @NotBlank @Email String email,
    @NotNull @Min(0) @Max(150) Integer age
) {}

@PostMapping("/users")
public ResponseEntity<UserDto> createUser(@Valid @RequestBody CreateUserDto dto) {
  return ResponseEntity.status(HttpStatus.CREATED)
      .body(userService.create(dto));
}
```

## SQL 注入防护 (SQL Injection Prevention)

- 使用 Spring Data 仓库或参数化查询
- 对于原生查询，使用 `:param` 绑定；绝不拼接字符串

```java
// BAD: String concatenation in native query
@Query(value = "SELECT * FROM users WHERE name = '" + name + "'", nativeQuery = true)

// GOOD: Parameterized native query
@Query(value = "SELECT * FROM users WHERE name = :name", nativeQuery = true)
List<User> findByName(@Param("name") String name);

// GOOD: Spring Data derived query (auto-parameterized)
List<User> findByEmailAndActiveTrue(String email);
```

## 密码编码 (Password Encoding)

- 始终使用 BCrypt 或 Argon2 对密码进行哈希处理 —— 绝不存储明文
- 使用 `PasswordEncoder` bean，不要手动哈希

```java
@Bean
public PasswordEncoder passwordEncoder() {
  return new BCryptPasswordEncoder(12); // cost factor 12
}

// In service
public User register(CreateUserDto dto) {
  String hashedPassword = passwordEncoder.encode(dto.password());
  return userRepository.save(new User(dto.email(), hashedPassword));
}
```

## CSRF 保护 (CSRF Protection)

- 对于浏览器会话应用，保持 CSRF 启用；在表单/标头中包含令牌
- 对于使用 Bearer 令牌的纯 API，禁用 CSRF 并依赖无状态身份验证

```java
http
  .csrf(csrf -> csrf.disable())
  .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
```

## 密钥管理 (Secrets Management)

- 源代码中不包含密钥；从环境变量或 vault 加载
- 保持 `application.yml` 中不含凭据；使用占位符
- 定期轮换令牌和数据库凭据

```yaml
# BAD: Hardcoded in application.yml
spring:
  datasource:
    password: mySecretPassword123

# GOOD: Environment variable placeholder
spring:
  datasource:
    password: ${DB_PASSWORD}

# GOOD: Spring Cloud Vault integration
spring:
  cloud:
    vault:
      uri: https://vault.example.com
      token: ${VAULT_TOKEN}
```

## 安全标头 (Security Headers)

```java
http
  .headers(headers -> headers
    .contentSecurityPolicy(csp -> csp
      .policyDirectives("default-src 'self'"))
    .frameOptions(HeadersConfigurer.FrameOptionsConfig::sameOrigin)
    .xssProtection(Customizer.withDefaults())
    .referrerPolicy(rp -> rp.policy(ReferrerPolicyHeaderWriter.ReferrerPolicy.NO_REFERRER)));
```

## CORS 配置 (CORS Configuration)

- 在安全过滤器层级配置 CORS，而不是在每个控制器中
- 限制允许的来源 —— 在生产中绝不使用 `*`

```java
@Bean
public CorsConfigurationSource corsConfigurationSource() {
  CorsConfiguration config = new CorsConfiguration();
  config.setAllowedOrigins(List.of("https://app.example.com"));
  config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
  config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
  config.setAllowCredentials(true);
  config.setMaxAge(3600L);

  UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
  source.registerCorsConfiguration("/api/**", config);
  return source;
}

// In SecurityFilterChain:
http.cors(cors -> cors.configurationSource(corsConfigurationSource()));
```

## 限流 (Rate Limiting)

- 在昂贵端点上应用 Bucket4j 或网关级别的限制
- 记录并告警突发流量；返回 429 状态码并附上重试提示

```java
// Using Bucket4j for per-endpoint rate limiting
@Component
public class RateLimitFilter extends OncePerRequestFilter {
  private final Map<String, Bucket> buckets = new ConcurrentHashMap<>();

  private Bucket createBucket() {
    return Bucket.builder()
        .addLimit(Bandwidth.classic(100, Refill.intervally(100, Duration.ofMinutes(1))))
        .build();
  }

  @Override
  protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
      FilterChain chain) throws ServletException, IOException {
    String clientIp = request.getRemoteAddr();
    Bucket bucket = buckets.computeIfAbsent(clientIp, k -> createBucket());

    if (bucket.tryConsume(1)) {
      chain.doFilter(request, response);
    } else {
      response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
      response.getWriter().write("{\"error\": \"Rate limit exceeded\"}");
    }
  }
}
```

## 依赖安全 (Dependency Security)

- 在 CI 中运行 OWASP Dependency Check / Snyk
- 保持 Spring Boot 和 Spring Security 在受支持的版本上
- 在已知 CVE 上构建失败

## 日志与个人身份信息 (Logging and PII)

- 绝不记录密钥、令牌、密码或完整的 PAN 数据
- 脱敏敏感字段；使用结构化 JSON 日志

## 文件上传 (File Uploads)

- 校验大小、内容类型和扩展名
- 存储在 Web 根目录之外；必要时进行扫描

## 发布前检查清单 (Checklist Before Release)

- [ ] 身份验证令牌已正确校验且过期
- [ ] 每个敏感路径上都有授权守卫
- [ ] 所有输入均已校验和清理
- [ ] 不存在字符串拼接的 SQL
- [ ] CSRF 配置与应用类型匹配
- [ ] 密钥已外部化；未提交任何密钥
- [ ] 安全标头已配置
- [ ] API 上已启用限流
- [ ] 依赖项已扫描且保持最新
- [ ] 日志中不包含敏感数据

**记住**：默认拒绝、校验输入、最小权限、安全优先于配置。
