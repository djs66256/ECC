---
name: springboot-verification
description: "Spring Boot 项目的验证循环：构建、静态分析、覆盖率测试、安全扫描以及发布或 PR 前的差异审查。"
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Spring Boot 验证循环 (Bucle de Verificación Spring Boot)

在 PR 之前、重大变更之后以及部署之前执行。

## 何时激活 (Cuando Activar)

- 在为一个 Spring Boot 服务打开 pull request 之前
- 在重大重构或依赖项更新之后
- 暂存或生产环境的预部署验证
- 执行构建 → 代码检查 → 测试 → 安全扫描的完整流水线
- 验证测试覆盖率是否达到阈值

## 阶段 1：构建 (Build)

```bash
mvn -T 4 clean verify -DskipTests
# 或
./gradlew clean assemble -x test
```

如果构建失败，停止并修复。

## 阶段 2：静态分析 (Analisis Estatico)

Maven（常用插件）：
```bash
mvn -T 4 spotbugs:check pmd:check checkstyle:check
```

Gradle（若已配置）：
```bash
./gradlew checkstyleMain pmdMain spotbugsMain
```

## 阶段 3：测试 + 覆盖率 (Pruebas + Cobertura)

```bash
mvn -T 4 test
mvn jacoco:report   # 验证覆盖率 80%+
# 或
./gradlew test jacocoTestReport
```

报告：
- 测试总数，通过/失败
- 覆盖率百分比（行/分支）

### 单元测试 (Pruebas Unitarias)

在隔离环境中使用模拟依赖测试服务逻辑：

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

### 基于 Testcontainers 的集成测试 (Pruebas de Integracion con Testcontainers)

针对真实数据库而非 H2 进行测试：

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

### 基于 MockMvc 的 API 测试 (Pruebas de API con MockMvc)

在完整的 Spring 上下文中测试 controller 层：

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

## 阶段 4：安全扫描 (Escaneo de Seguridad)

```bash
# 依赖项 CVE 扫描
mvn org.owasp:dependency-check-maven:check
# 或
./gradlew dependencyCheckAnalyze

# 源代码中的密钥扫描
grep -rn "password\s*=\s*\"" src/ --include="*.java" --include="*.yml" --include="*.properties"
grep -rn "sk-\|api_key\|secret" src/ --include="*.java" --include="*.yml"

# 密钥扫描（Git 历史）
git secrets --scan  # 若已配置
```

### 常见安全问题 (Hallazgos Comunes de Seguridad)

```bash
# 检查 System.out.println（应使用 logger 代替）
grep -rn "System\.out\.print" src/main/ --include="*.java"

# 检查响应中暴露的原始异常消息
grep -rn "e\.getMessage()" src/main/ --include="*.java"

# 检查通配符 CORS 配置
grep -rn "allowedOrigins.*\*" src/main/ --include="*.java"
```

## 阶段 5：代码检查/格式化（可选门禁）(Lint/Formato)

```bash
mvn spotless:apply   # 如果使用 Spotless 插件
./gradlew spotlessApply
```

## 阶段 6：差异审查 (Revision de Diff)

```bash
git diff --stat
git diff
```

检查清单：
- 无残留调试日志（`System.out`、无保护条件的 `log.debug`）
- 有意义的错误和 HTTP 状态码
- 必要处包含事务和校验逻辑
- 配置变更已记录

## 输出模板 (Plantilla de Salida)

```
验证报告
=======================
构建：      [通过/失败]
静态分析：  [通过/失败] (spotbugs/pmd/checkstyle)
测试：      [通过/失败] (X/Y 通过, Z% 覆盖率)
安全：      [通过/失败] (CVE 发现数: N)
差异：      [X 个文件已修改]

总体：      [就绪/未就绪]

待修复问题：
1. ...
2. ...
```

## 持续模式 (Modo Continuo)

- 在发生重大变更时或在长会话中每 30-60 分钟重新执行各阶段
- 保持短循环：`mvn -T 4 test` + spotbugs 实现快速反馈

**记住**：快速反馈胜过后期意外。保持门禁严格——将警告视为生产系统中的缺陷。
