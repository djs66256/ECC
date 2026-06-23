---
name: springboot-verification
description: "Spring Boot 项目的验证循环（Verification Loop）：构建、静态分析、带覆盖率的测试、安全扫描以及发布或 PR 前的差异审查。"
metadata:
  origin: ECC
  translated_from: SKILL.md
  translated_at: "2026-06-22"
---

# Spring Boot 验证循环 (Verification Loop)

在 PR 之前、重大变更之后以及部署之前运行。

## 何时启用 (When to Activate)

- 在为 Spring Boot 服务发起拉取请求（Pull Request）之前
- 在进行重大重构或依赖升级之后
- 预部署验证（针对预发环境或生产环境）
- 运行完整的构建 → 代码检查（Lint）→ 测试 → 安全扫描（Security Scan）管道
- 验证测试覆盖率是否达到阈值

## 阶段 1：构建 (Phase 1: Build)

```bash
mvn -T 4 clean verify -DskipTests
# or
./gradlew clean assemble -x test
```

如果构建失败，停止并修复。

## 阶段 2：静态分析 (Phase 2: Static Analysis)

Maven（常用插件）：
```bash
mvn -T 4 spotbugs:check pmd:check checkstyle:check
```

Gradle（如果已配置）：
```bash
./gradlew checkstyleMain pmdMain spotbugsMain
```

## 阶段 3：测试 + 覆盖率 (Phase 3: Tests + Coverage)

```bash
mvn -T 4 test
mvn jacoco:report   # verify 80%+ coverage
# or
./gradlew test jacocoTestReport
```

报告：
- 总测试数，通过/失败
- 覆盖率百分比（代码行/分支）

### 单元测试 (Unit Tests)

使用模拟依赖（Mocked Dependencies）对服务逻辑进行隔离测试：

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

### 使用 Testcontainers 的集成测试 (Integration Tests with Testcontainers)

使用真实数据库而非 H2 进行测试：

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

### 使用 MockMvc 的 API 测试 (API Tests with MockMvc)

使用完整的 Spring 上下文测试控制器层：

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

## 阶段 4：安全扫描 (Phase 4: Security Scan)

```bash
# 依赖项 CVE 检查
mvn org.owasp:dependency-check-maven:check
# or
./gradlew dependencyCheckAnalyze

# 源码中的密钥检查
grep -rn "password\s*=\s*\"" src/ --include="*.java" --include="*.yml" --include="*.properties"
grep -rn "sk-\|api_key\|secret" src/ --include="*.java" --include="*.yml"

# 密钥检查（git 历史）
git secrets --scan  # if configured
```

### 常见安全问题 (Common Security Findings)

```
# 检查 System.out.println（应使用日志记录器）
grep -rn "System\.out\.print" src/main/ --include="*.java"

# 检查响应中包含原始异常消息
grep -rn "e\.getMessage()" src/main/ --include="*.java"

# 检查通配符 CORS
grep -rn "allowedOrigins.*\*" src/main/ --include="*.java"
```

## 阶段 5：代码格式化/检查（可选门禁）(Phase 5: Lint/Format (optional gate))

```bash
mvn spotless:apply   # if using Spotless plugin
./gradlew spotlessApply
```

## 阶段 6：差异审查 (Phase 6: Diff Review)

```bash
git diff --stat
git diff
```

检查清单：
- 没有遗留的调试日志（`System.out`、未加防护的 `log.debug`）
- 有意义的错误信息和 HTTP 状态码
- 在需要的地方存在事务（Transaction）和验证（Validation）
- 配置变更已记录

## 输出模板 (Output Template)

```
VERIFICATION REPORT
===================
Build:     [PASS/FAIL]
Static:    [PASS/FAIL] (spotbugs/pmd/checkstyle)
Tests:     [PASS/FAIL] (X/Y passed, Z% coverage)
Security:  [PASS/FAIL] (CVE findings: N)
Diff:      [X files changed]

Overall:   [READY / NOT READY]

Issues to Fix:
1. ...
2. ...
```

## 持续模式 (Continuous Mode)

- 在重大变更时或长时间会话中每 30–60 分钟重新运行各阶段
- 保持短循环：`mvn -T 4 test` + spotbugs 以快速获取反馈

**请记住**：快速反馈胜过事后意外。保持门禁严格——在生产系统中将警告视为缺陷。
