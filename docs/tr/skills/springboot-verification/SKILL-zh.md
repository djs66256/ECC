---
name: springboot-verification
description: "Spring Boot 项目的验证循环：发布或 PR 前的构建、静态分析、覆盖测试、安全扫描和差异审查。"
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Spring Boot 验证循环 (Spring Boot Dogrulama Dongusu)

在 PR（Pull Request，拉取请求）之前、重大更改之后以及部署 (Deployment) 之前运行。

## 何时启用

- 为 Spring Boot 服务打开 Pull Request 之前
- 重大重构 (Refactoring) 或依赖升级之后
- 预发 (Staging) 或生产 (Production) 环境部署前的验证
- 运行完整的构建 (Build) → Lint（代码检查）→ 测试 (Test) → 安全扫描流水线 (Pipeline)
- 验证测试覆盖率满足阈值

## 阶段 1：构建 (Build)

```bash
mvn -T 4 clean verify -DskipTests
# veya
./gradlew clean assemble -x test
```

如果构建失败，请停止并修复。

## 阶段 2：静态分析 (Static Analysis)

Maven（常用插件）：
```bash
mvn -T 4 spotbugs:check pmd:check checkstyle:check
```

Gradle（如已配置）：
```bash
./gradlew checkstyleMain pmdMain spotbugsMain
```

## 阶段 3：测试 + 覆盖率

```bash
mvn -T 4 test
mvn jacoco:report   # 80%+ kapsam doğrula
# veya
./gradlew test jacocoTestReport
```

报告：
- 测试总数，通过/失败
- 覆盖率 %（行/分支）

### 单元测试 (Unit Tests)

使用模拟 (Mock) 依赖隔离测试服务逻辑：

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

  @Mock private UserRepository userRepository;
  @InjectMocks private UserService userService;

  @Test
  void createUser_validInput_returnsUser() {
    var dto = new CreateUserDto("Alice", "alice@example.com");
    var expected = new User(1L, "Alice", "alice@example.com");
    when(userRepository.save(any(User.class))).thenReturn(expected);

    var result = userService.create(dto);

    assertThat(result.name()).isEqualTo("Alice");
    verify(userRepository).save(any(User.class));
  }

  @Test
  void createUser_duplicateEmail_throwsException() {
    var dto = new CreateUserDto("Alice", "existing@example.com");
    when(userRepository.existsByEmail(dto.email())).thenReturn(true);

    assertThatThrownBy(() -> userService.create(dto))
        .isInstanceOf(DuplicateEmailException.class);
  }
}
```

### 使用 Testcontainers 的集成测试 (Integration Tests)

针对真实数据库（而非 H2）进行测试：

```java
@SpringBootTest
@Testcontainers
class UserRepositoryIntegrationTest {

  @Container
  static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine")
      .withDatabaseName("testdb");

  @DynamicPropertySource
  static void configureProperties(DynamicPropertyRegistry registry) {
    registry.add("spring.datasource.url", postgres::getJdbcUrl);
    registry.add("spring.datasource.username", postgres::getUsername);
    registry.add("spring.datasource.password", postgres::getPassword);
  }

  @Autowired private UserRepository userRepository;

  @Test
  void findByEmail_existingUser_returnsUser() {
    userRepository.save(new User("Alice", "alice@example.com"));

    var found = userRepository.findByEmail("alice@example.com");

    assertThat(found).isPresent();
    assertThat(found.get().getName()).isEqualTo("Alice");
  }
}
```

### 使用 MockMvc 的 API 测试

使用完整的 Spring 上下文 (Spring Context) 测试控制器层：

```java
@WebMvcTest(UserController.class)
class UserControllerTest {

  @Autowired private MockMvc mockMvc;
  @MockBean private UserService userService;

  @Test
  void createUser_validInput_returns201() throws Exception {
    var user = new UserDto(1L, "Alice", "alice@example.com");
    when(userService.create(any())).thenReturn(user);

    mockMvc.perform(post("/api/users")
            .contentType(MediaType.APPLICATION_JSON)
            .content("""
                {"name": "Alice", "email": "alice@example.com"}
                """))
        .andExpect(status().isCreated())
        .andExpect(jsonPath("$.name").value("Alice"));
  }

  @Test
  void createUser_invalidEmail_returns400() throws Exception {
    mockMvc.perform(post("/api/users")
            .contentType(MediaType.APPLICATION_JSON)
            .content("""
                {"name": "Alice", "email": "not-an-email"}
                """))
        .andExpect(status().isBadRequest());
  }
}
```

## 阶段 4：安全扫描 (Security Scan)

```bash
# Bağımlılık CVE'leri
mvn org.owasp:dependency-check-maven:check
# veya
./gradlew dependencyCheckAnalyze

# Kaynakta gizli bilgiler
grep -rn "password\s*=\s*\"" src/ --include="*.java" --include="*.yml" --include="*.properties"
grep -rn "sk-\|api_key\|secret" src/ --include="*.java" --include="*.yml"

# Gizli bilgiler (git geçmişi)
git secrets --scan  # yapılandırılmışsa
```

### 常见安全发现

```
# System.out.println kontrolü (yerine logger kullan)
grep -rn "System\.out\.print" src/main/ --include="*.java"

# Yanıtlarda ham exception mesajları kontrolü
grep -rn "e\.getMessage()" src/main/ --include="*.java"

# Wildcard CORS kontrolü
grep -rn "allowedOrigins.*\*" src/main/ --include="*.java"
```

## 阶段 5：Lint / 格式检查（可选关卡）

```bash
mvn spotless:apply   # Spotless plugin kullanıyorsanız
./gradlew spotlessApply
```

## 阶段 6：差异审查 (Diff Review)

```bash
git diff --stat
git diff
```

检查清单：
- 无残留的调试日志（`System.out`、无保护的 `log.debug`）
- 有意义的错误和 HTTP 状态码
- 在必要位置存在事务 (Transaction) 和校验 (Validation)
- 配置变更已记录

## 输出模板

```
DOĞRULAMA RAPORU
===================
Build:     [GEÇTİ/BAŞARISIZ]
Static:    [GEÇTİ/BAŞARISIZ] (spotbugs/pmd/checkstyle)
Testler:   [GEÇTİ/BAŞARISIZ] (X/Y geçti, Z% kapsam)
Güvenlik:  [GEÇTİ/BAŞARISIZ] (CVE bulguları: N)
Diff:      [X dosya değişti]

Genel:     [HAZIR / HAZIR DEĞİL]

Düzeltilecek Sorunlar:
1. ...
2. ...
```

## 持续模式

- 在重大更改或长时间会话中，每 30-60 分钟重新运行各阶段
- 保持短循环：为快速反馈运行 `mvn -T 4 test` + spotbugs

**请记住**：快速反馈胜过迟来的意外。严格把关——在生产系统中将警告视为缺陷。
