---
name: quarkus-verification
description: "Quarkus 项目的验证循环：构建、静态分析、带覆盖率的测试、安全扫描、原生编译以及发布或 PR 前的差异审查。"
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Quarkus 验证循环 (Bucle de Verificación Quarkus)

在 PR 之前、重要变更之后以及部署之前执行。

## 何时激活 (Cuando Activar)

- 在为一个 Quarkus 服务发起拉取请求 (pull request) 之前
- 在重大重构或依赖项更新之后
- 预部署到预发 (staging) 或生产环境前的验证
- 执行完整的 pipeline：构建 (build) → 代码检查 (lint) → 测试 → 安全扫描 → 原生编译
- 验证测试覆盖率是否达到阈值（80% 以上）
- 测试原生镜像 (native image) 的兼容性

## 阶段 1：构建 (Build)

```bash
# Maven
mvn clean verify -DskipTests

# Gradle
./gradlew clean assemble -x test
```

如果构建失败，停止并修复编译错误。

## 阶段 2：静态分析 (Analisis Estatico)

### Checkstyle、PMD、SpotBugs（Maven）

```bash
mvn checkstyle:check pmd:check spotbugs:check
```

### SonarQube（如果已配置）

```bash
mvn sonar:sonar \
  -Dsonar.projectKey=my-quarkus-project \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=${SONAR_TOKEN}
```

### 需要解决的常见问题

- 未使用的导入或变量
- 复杂方法（高圈复杂度）
- 可能的空指针解引用
- SpotBugs 检测到的安全问题

## 阶段 3：测试 + 覆盖率 (Pruebas + Cobertura)

```bash
# 运行所有测试
mvn clean test

# 生成覆盖率报告
mvn jacoco:report

# 强制执行覆盖率阈值（80%）
mvn jacoco:check

# 或使用 Gradle
./gradlew test jacocoTestReport jacocoTestCoverageVerification
```

### 测试分类

#### 单元测试 (Pruebas Unitarias)

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
  @Mock UserRepository userRepository;
  @InjectMocks UserService userService;

  @Test
  void createUser_validInput_returnsUser() {
    var dto = new CreateUserDto("Alice", "alice@example.com");

    doNothing().when(userRepository).persist(any(User.class));

    User result = userService.create(dto);

    assertThat(result.name).isEqualTo("Alice");
    verify(userRepository).persist(any(User.class));
  }
}
```

#### 集成测试 (Pruebas de Integracion)

```java
@QuarkusTest
@QuarkusTestResource(PostgresTestResource.class)
class UserRepositoryIntegrationTest {

  @Inject
  UserRepository userRepository;

  @Test
  @Transactional
  void findByEmail_existingUser_returnsUser() {
    User user = new User();
    user.name = "Alice";
    user.email = "alice@example.com";
    userRepository.persist(user);

    Optional<User> found = userRepository.findByEmail("alice@example.com");

    assertThat(found).isPresent();
    assertThat(found.get().name).isEqualTo("Alice");
  }
}
```

#### API 测试 (Pruebas de API)

```java
@QuarkusTest
class UserResourceTest {

  @Test
  void createUser_validInput_returns201() {
    given()
        .contentType(ContentType.JSON)
        .body("""
            {"name": "Alice", "email": "alice@example.com"}
            """)
        .when().post("/api/users")
        .then()
        .statusCode(201)
        .body("name", equalTo("Alice"));
  }

  @Test
  void createUser_invalidEmail_returns400() {
    given()
        .contentType(ContentType.JSON)
        .body("""
            {"name": "Alice", "email": "invalid"}
            """)
        .when().post("/api/users")
        .then()
        .statusCode(400);
  }
}
```

### 覆盖率报告 (Reporte de Cobertura)

查看 `target/site/jacoco/index.html` 获取详细覆盖率信息：
- 总行覆盖率（目标：80%+）
- 分支覆盖率（目标：70%+）
- 识别未覆盖的关键路径

## 阶段 4：安全扫描 (Escaneo de Seguridad)

### 依赖项漏洞扫描 (Maven)

```bash
mvn org.owasp:dependency-check-maven:check
```

查看 `target/dependency-check-report.html` 了解 CVE 信息。

### Quarkus 安全审计

```bash
mvn quarkus:audit
mvn quarkus:list-extensions
```

### OWASP ZAP（API 安全测试）

```bash
docker run -t owasp/zap2docker-stable zap-api-scan.py \
  -t http://localhost:8080/q/openapi \
  -f openapi
```

### 常见安全检查项

- [ ] 所有密钥存储在环境变量中（不在代码中）
- [ ] 所有端点的输入校验
- [ ] 配置了身份认证/授权
- [ ] CORS 配置正确
- [ ] 安全响应头已设置
- [ ] 密码使用 BCrypt 哈希处理
- [ ] SQL 注入防护（参数化查询）
- [ ] 公开端点的速率限制 (rate limiting)

## 阶段 5：原生编译 (Compilacion Nativa)

测试 GraalVM 原生镜像兼容性：

```bash
# 构建原生可执行文件
mvn package -Dnative

# 或使用容器构建
mvn package -Dnative -Dquarkus.native.container-build=true

# 测试原生可执行文件
./target/*-runner

# 运行基本冒烟测试 (smoke tests)
curl http://localhost:8080/q/health/live
curl http://localhost:8080/q/health/ready
```

### 原生镜像问题排查

常见问题：
- **反射 (Reflection)**：为动态类添加反射配置
- **资源 (Resources)**：使用 `quarkus.native.resources.includes` 包含资源
- **JNI**：如果使用原生库则注册 JNI 类

反射配置示例：
```java
@RegisterForReflection(targets = {MyDynamicClass.class})
public class ReflectionConfiguration {}
```

## 阶段 6：性能测试 (Pruebas de Rendimiento)

### 使用 K6 进行负载测试

```javascript
// load-test.js
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  stages: [
    { duration: '30s', target: 50 },
    { duration: '1m', target: 100 },
    { duration: '30s', target: 0 },
  ],
};

export default function () {
  const res = http.get('http://localhost:8080/api/markets');
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 200ms': (r) => r.timings.duration < 200,
  });
}
```

```bash
k6 run load-test.js
```

## 阶段 7：健康检查 (Health Checks)

```bash
# Liveness（存活性）
curl http://localhost:8080/q/health/live

# Readiness（就绪性）
curl http://localhost:8080/q/health/ready

# 所有健康检查
curl http://localhost:8080/q/health

# 指标（如果已启用）
curl http://localhost:8080/q/metrics
```

## 阶段 8：构建容器镜像 (Build de Imagen de Contenedor)

```bash
# 构建容器镜像
mvn package -Dquarkus.container-image.build=true

# 容器安全扫描
trivy image myorg/my-quarkus-app:1.0.0
grype myorg/my-quarkus-app:1.0.0
```

## 阶段 9：配置验证 (Validacion de Configuracion)

```bash
mvn quarkus:info
```

### 按环境检查项

- [ ] 数据库 URL 按环境配置
- [ ] 密钥外部化（Vault、环境变量）
- [ ] 适当的日志级别
- [ ] CORS 来源正确配置
- [ ] 速率限制已配置
- [ ] 监控/跟踪已启用

## 阶段 10：文档审查 (Revision de Documentacion)

- [ ] OpenAPI/Swagger 文档已更新 (`/q/swagger-ui`)
- [ ] README 包含配置说明
- [ ] API 变更已记录
- [ ] 针对破坏性变更的迁移指南

生成 OpenAPI 规范：
```bash
curl http://localhost:8080/q/openapi -o openapi.json
```

## 检查清单 (Lista de Verificacion)

### 代码质量 (Calidad del Codigo)
- [ ] 构建通过且无警告
- [ ] 静态分析结果干净（无高/中级别问题）
- [ ] 代码遵循团队约定
- [ ] PR 中无注释代码或 TODO

### 测试 (Pruebas)
- [ ] 所有测试通过
- [ ] 代码覆盖率 >= 80%
- [ ] 使用真实数据库进行集成测试
- [ ] 安全测试通过
- [ ] 性能在可接受范围之内

### 安全 (Seguridad)
- [ ] 依赖项无漏洞
- [ ] 身份认证/授权已测试
- [ ] 完整的输入校验
- [ ] 密钥不在源代码中
- [ ] 安全响应头已配置

### 部署 (Despliegue)
- [ ] 原生编译成功
- [ ] 容器镜像已构建
- [ ] 健康检查响应正常
- [ ] 目标环境配置有效

## 自动化验证脚本 (Script de Verificacion Automatizado)

```bash
#!/bin/bash
set -e

echo "=== 阶段 1：构建 ==="
mvn clean verify -DskipTests

echo "=== 阶段 2：静态分析 ==="
mvn checkstyle:check pmd:check spotbugs:check

echo "=== 阶段 3：测试 + 覆盖率 ==="
mvn test jacoco:report jacoco:check

echo "=== 阶段 4：安全扫描 ==="
mvn org.owasp:dependency-check-maven:check

echo "=== 阶段 5：原生编译 ==="
mvn package -Dnative -Dquarkus.native.container-build=true

echo "=== 所有阶段已完成 ==="
echo "查看报告："
echo "  - 覆盖率：target/site/jacoco/index.html"
echo "  - 安全：target/dependency-check-report.html"
```

## 最佳实践 (Buenas Practicas)

- 在每个 PR 之前执行验证循环
- 在 CI/CD pipeline 中自动化执行
- 立即修复问题，不要累积技术债务
- 保持覆盖率在 80% 以上
- 定期更新依赖项
- 定期测试原生编译
- 监控性能趋势
- 记录破坏性变更
