---
name: springboot-security
description: 用于 Java Spring Boot 服务中身份认证/授权 (Authentication/Authorization, authn/authz)、验证 (Validation)、CSRF、机密信息 (Secrets)、安全头 (Headers)、速率限制 (Rate Limiting) 和依赖安全的 Spring Security 最佳实践。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Spring Boot 安全审查 (Spring Boot Guvenlik Incelemesi)

在添加认证 (Auth)、处理登录、创建端点 (Endpoint) 或处理机密信息时使用。

## 何时激活

- 添加身份认证 (Authentication)（JWT、OAuth2、基于 Session）
- 实施授权 (Authorization)（@PreAuthorize、基于角色的访问）
- 验证用户输入（Bean Validation、自定义验证器 (Custom Validator)）
- 配置 CORS、CSRF 或安全头 (Security Headers)
- 管理机密信息（Vault、环境变量）
- 添加速率限制 (Rate Limiting) 或暴力破解防护
- 扫描依赖项中的 CVE 漏洞

## 身份认证 (Authentication)

- 优先使用带撤销列表的无状态 JWT 或不透明令牌 (Opaque Token)
- 对于会话 (Session)，使用 `httpOnly`、`Secure`、`SameSite=Strict` 的 Cookie
- 通过 `OncePerRequestFilter` 或资源服务器 (Resource Server) 验证令牌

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
- 默认拒绝；仅暴露必要的作用域 (Scope)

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

## 输入验证 (Input Validation)

- 在控制器 (Controller) 中使用 `@Valid` 进行 Bean Validation
- 对 DTO 应用约束：`@NotBlank`、`@Email`、`@Size`、自定义验证器 (Custom Validator)
- 在渲染之前，使用白名单 (Whitelist) 清理任何 HTML

```java
// 错误做法：没有验证
@PostMapping("/users")
public User createUser(@RequestBody UserDto dto) {
  return userService.create(dto);
}

// 正确做法：已验证的 DTO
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

- 使用 Spring Data 仓库 (Repository) 或参数化查询
- 对于原生查询，使用 `:param` 绑定；切勿拼接字符串

```java
// 错误做法：原生查询中拼接字符串
@Query(value = "SELECT * FROM users WHERE name = '" + name + "'", nativeQuery = true)

// 正确做法：参数化原生查询
@Query(value = "SELECT * FROM users WHERE name = :name", nativeQuery = true)
List<User> findByName(@Param("name") String name);

// 正确做法：Spring Data 派生查询（自动参数化）
List<User> findByEmailAndActiveTrue(String email);
```

## 密码编码 (Password Encoding)

- 始终使用 BCrypt 或 Argon2 对密码进行哈希处理 — 切勿以明文存储
- 使用 `PasswordEncoder` Bean，而不是手动哈希

```java
@Bean
public PasswordEncoder passwordEncoder() {
  return new BCryptPasswordEncoder(12); // cost 因子 12
}

// 在服务中
public User register(CreateUserDto dto) {
  String hashedPassword = passwordEncoder.encode(dto.password());
  return userRepository.save(new User(dto.email(), hashedPassword));
}
```

## CSRF 防护 (CSRF Protection)

- 对于浏览器会话应用程序，保持 CSRF 启用；在表单/请求头中添加令牌
- 对于使用 Bearer 令牌的纯 API，禁用 CSRF 并依赖无状态认证

```java
http
  .csrf(csrf -> csrf.disable())
  .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
```

## 机密信息管理 (Secrets Management)

- 源代码中不应有机密信息；从环境变量 (Env) 或 Vault 加载
- 保持 `application.yml` 不含凭证信息；使用占位符
- 定期轮换令牌和数据库凭证

```yaml
# 错误做法：在 application.yml 中硬编码
spring:
  datasource:
    password: mySecretPassword123

# 正确做法：环境变量占位符
spring:
  datasource:
    password: ${DB_PASSWORD}

# 正确做法：Spring Cloud Vault 集成
spring:
  cloud:
    vault:
      uri: https://vault.example.com
      token: ${VAULT_TOKEN}
```

## 安全头 (Security Headers)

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

- 在安全过滤器级别配置 CORS，而不是在每个控制器中配置
- 限制允许的来源 (Origin) — 生产环境中切勿使用 `*`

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

// 在 SecurityFilterChain 中：
http.cors(cors -> cors.configurationSource(corsConfigurationSource()));
```

## 速率限制 (Rate Limiting)

- 在昂贵的端点上实施 Bucket4j 或网关级别限制
- 在突发流量时记录日志并发出警告；返回 429 状态码并附上重试提示

```java
// 使用 Bucket4j 对每个端点进行速率限制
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
- 将 Spring Boot 和 Spring Security 保持在受支持的版本
- 在已知 CVE 上使构建失败

## 日志记录与个人身份信息 (Logging and PII)

- 切勿记录机密信息、令牌、密码或完整的 PAN 数据
- 编辑敏感字段；使用结构化 JSON 日志记录

## 文件上传 (File Uploads)

- 验证大小、内容类型 (Content Type) 和扩展名
- 存储在 Web 根目录之外；必要时进行扫描

## 发布前检查清单 (Pre-Release Checklist)

- [ ] 认证令牌已正确验证且已过期
- [ ] 每个敏感路径都有授权保护
- [ ] 所有输入均已验证和清理
- [ ] 没有字符串拼接的 SQL
- [ ] 针对应用程序类型采用正确的 CSRF 姿态
- [ ] 机密信息在外部；没有任何机密信息被提交
- [ ] 安全头已配置
- [ ] API 中启用了速率限制
- [ ] 依赖项已扫描且保持最新
- [ ] 日志中不含敏感数据

**请记住**：默认拒绝、验证输入、最小权限 (Least Privilege) 和配置优先的安全原则。
