---
name: quarkus-verification
description: Quarkus项目验证循环：构建、静态分析、带覆盖率的测试、安全扫描、原生编译、生产环境或PR前的差异审查。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Quarkus验证循环 (Quarkus Verification Loop)

PR、重大变更后以及生产部署前执行。

## 何时激活 (When to Activate)

- Quarkus服务的拉取请求开始前
- 重大重构或依赖项升级后
- 预发/生产环境前的部署前验证
- 完整构建 → 代码检查 → 测试 → 安全扫描 → 原生编译流水线执行
- 验证测试覆盖率满足阈值（80%以上）
- 原生镜像兼容性测试

## 第一阶段：构建 (Phase 1: Build)

```bash
# Maven
mvn clean verify -DskipTests

# Gradle
./gradlew clean assemble -x test
```

构建失败时停止并修复编译错误。

## 第二阶段：静态分析 (Phase 2: Static Analysis)

### Checkstyle, PMD, SpotBugs (Maven)

```bash
mvn checkstyle:check pmd:check spotbugs:check
```

### SonarQube (如已配置)

```bash
mvn sonar:sonar \
  -Dsonar.projectKey=my-quarkus-project \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=${SONAR_TOKEN}
```

### 常见需处理的问题 (Common Issues to Address)

- 未使用的导入或变量
- 复杂方法（高圈复杂度）
- 潜在的空指针解引用
- SpotBugs标记的安全问题

## 第三阶段：测试 + 覆盖率 (Phase 3: Tests + Coverage)

```bash
# 执行全部测试
mvn clean test

# 生成覆盖率报告
mvn jacoco:report

# 强制覆盖率阈值（80%）
mvn jacoco:check

# 或使用Gradle
./gradlew test jacocoTestReport jacocoTestCoverageVerification
```

### 测试分类 (Test Categories)

#### 单元测试 (Unit Tests)
使用 Mock 化依赖项测试服务逻辑：

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
  @Mock UserRepository userRepository;
  @InjectMocks UserService userService;

  @Test
  void createUser_validInput_returnsUser() {
    var dto = new CreateUserDto("Alice", "alice@example.com");

    // Panache的persist()返回void — 使用doNothing + verify
    doNothing().when(userRepository).persist(any(User.class));

    User result = userService.create(dto);

    assertThat(result.name).isEqualTo("Alice");
    verify(userRepository).persist(any(User.class));
  }
}
```

#### 集成测试 (Integration Tests)
使用真实数据库（Testcontainers）测试：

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

#### API测试 (API Tests)
使用REST Assured测试REST端点：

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

### 覆盖率报告 (Coverage Report)

针对详细覆盖率查看 `target/site/jacoco/index.html`：
- 总行覆盖率（目标：80%以上）
- 分支覆盖率（目标：70%以上）
- 识别未覆盖的关键路径

## 第四阶段：安全扫描 (Phase 4: Security Scanning)

### 依赖项漏洞 (Dependency Vulnerabilities) (Maven)

```bash
mvn org.owasp:dependency-check-maven:check
```

针对CVE查看 `target/dependency-check-report.html`。

### Quarkus安全审计 (Quarkus Security Audit)

```bash
# 检查有漏洞的扩展
mvn quarkus:audit

# 列出所有扩展
mvn quarkus:list-extensions
```

### OWASP ZAP (API安全测试)

```bash
docker run -t owasp/zap2docker-stable zap-api-scan.py \
  -t http://localhost:8080/q/openapi \
  -f openapi
```

### 常见安全检查 (Common Security Checks)

- [ ] 所有密钥使用环境变量（不在代码中）
- [ ] 所有端点的输入验证
- [ ] 认证/授权已配置
- [ ] CORS配置正确
- [ ] 安全头已设置
- [ ] 使用BCrypt进行密码哈希
- [ ] SQL注入防护（参数化查询）
- [ ] 公开端点的速率限制

## 第五阶段：原生编译 (Phase 5: Native Compilation)

GraalVM 原生镜像兼容性测试：

```bash
# 构建原生可执行文件
mvn package -Dnative

# 或在容器中构建
mvn package -Dnative -Dquarkus.native.container-build=true

# 运行原生可执行文件
./target/*-runner

# 执行基本冒烟测试
curl http://localhost:8080/q/health/live
curl http://localhost:8080/q/health/ready
```

### 原生镜像故障排查 (Native Image Troubleshooting)

常见问题：
- **反射 (Reflection)**：为动态类添加反射配置
- **资源 (Resources)**：通过 `quarkus.native.resources.includes` 包含资源
- **JNI**：使用原生库时注册JNI类

反射配置示例：
```java
@RegisterForReflection(targets = {MyDynamicClass.class})
public class ReflectionConfiguration {}
```

## 第六阶段：性能测试 (Phase 6: Performance Testing)

### 使用K6进行负载测试 (Load Testing with K6)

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

执行：
```bash
k6 run load-test.js
```

### 要监控的指标 (Metrics to Monitor)

- 响应时间（p50、p95、p99）
- 吞吐量（请求/秒）
- 错误率
- 内存使用量
- CPU使用量

## 第七阶段：健康检查 (Phase 7: Health Checks)

```bash
# 存活检查 (Liveness)
curl http://localhost:8080/q/health/live

# 就绪检查 (Readiness)
curl http://localhost:8080/q/health/ready

# 全部健康检查
curl http://localhost:8080/q/health

# 指标（如已启用）
curl http://localhost:8080/q/metrics
```

期望的响应：
```json
{
  "status": "UP",
  "checks": [
    {
      "name": "Database connection",
      "status": "UP"
    }
  ]
}
```

## 第八阶段：容器镜像构建 (Phase 8: Container Image Build)

```bash
# 构建容器镜像
mvn package -Dquarkus.container-image.build=true

# 或指定特定仓库
mvn package \
  -Dquarkus.container-image.build=true \
  -Dquarkus.container-image.registry=docker.io \
  -Dquarkus.container-image.group=myorg \
  -Dquarkus.container-image.tag=1.0.0

# 测试容器
docker run -p 8080:8080 myorg/my-quarkus-app:1.0.0
```

### 容器安全扫描 (Container Security Scan)

```bash
# Trivy
trivy image myorg/my-quarkus-app:1.0.0

# Grype
grype myorg/my-quarkus-app:1.0.0
```

## 第九阶段：配置验证 (Phase 9: Configuration Validation)

```bash
# 检查所有配置属性
mvn quarkus:info

# 列出所有配置来源
curl http://localhost:8080/q/dev/io.quarkus.quarkus-vertx-http/config
```

### 环境特定检查 (Environment-Specific Checks)

- [ ] 数据库URL按环境配置
- [ ] 密钥已外部化（Vault、环境变量）
- [ ] 日志级别设置适当
- [ ] CORS origins 配置正确
- [ ] 速率限制已设置
- [ ] 监控/追踪已启用

## 第十阶段：文档审查 (Phase 10: Documentation Review)

- [ ] OpenAPI/Swagger文档最新（`/q/swagger-ui`）
- [ ] README包含设置说明
- [ ] API变更已记录文档
- [ ] 破坏性变更附有迁移指南
- [ ] 配置属性已记录文档

生成OpenAPI规范：
```bash
curl http://localhost:8080/q/openapi -o openapi.json
```

## 验证清单 (Verification Checklist)

### 代码质量 (Code Quality)
- [ ] 构建无警告成功
- [ ] 静态分析通过（无高/中级别问题）
- [ ] 代码遵循团队规范
- [ ] PR中无注释/TODO残留

### 测试 (Testing)
- [ ] 全部测试通过
- [ ] 代码覆盖率 ≥ 80%
- [ ] 使用真实数据库的集成测试
- [ ] 安全测试通过
- [ ] 性能在可接受范围内

### 安全 (Security)
- [ ] 无依赖项漏洞
- [ ] 认证/授权已测试
- [ ] 输入验证完整
- [ ] 源代码中无密钥
- [ ] 安全头已配置

### 部署 (Deployment)
- [ ] 原生编译成功
- [ ] 容器镜像构建成功
- [ ] 健康检查正常工作
- [ ] 目标环境配置有效

### 原生镜像 (Native Image)
- [ ] 原生可执行文件构建成功
- [ ] 原生测试成功
- [ ] 启动时间 < 100ms
- [ ] 内存占用在可接受范围内

## 自动化验证脚本 (Automated Verification Script)

```bash
#!/bin/bash
set -e

echo "=== Phase 1: Build ==="
mvn clean verify -DskipTests

echo "=== Phase 2: Static Analysis ==="
mvn checkstyle:check pmd:check spotbugs:check

echo "=== Phase 3: Tests + Coverage ==="
mvn test jacoco:report jacoco:check

echo "=== Phase 4: Security Scan ==="
mvn org.owasp:dependency-check-maven:check

echo "=== Phase 5: Native Compilation ==="
mvn package -Dnative -Dquarkus.native.container-build=true

echo "=== All Phases Complete ==="
echo "Review reports:"
echo "  - Coverage: target/site/jacoco/index.html"
echo "  - Security: target/dependency-check-report.html"
echo "  - Native: target/*-runner"
```

## CI/CD集成 (CI/CD Integration)

### GitHub Actions示例 (GitHub Actions Example)

```yaml
name: Verification

on: [push, pull_request]

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Set up JDK 21
        uses: actions/setup-java@v3
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Cache Maven packages
        uses: actions/cache@v3
        with:
          path: ~/.m2
          key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}

      - name: Build
        run: mvn clean verify -DskipTests

      - name: Test with Coverage
        run: mvn test jacoco:report jacoco:check

      - name: Security Scan
        run: mvn org.owasp:dependency-check-maven:check

      - name: Upload Coverage
        uses: codecov/codecov-action@v3
        with:
          files: target/site/jacoco/jacoco.xml
```

## 最佳实践 (Best Practices)

- 所有PR前执行验证循环
- 在CI/CD流水线中自动化
- 发现问题立即修复，不积累技术债务
- 保持覆盖率在80%以上
- 定期更新依赖项
- 定期测试原生编译
- 监控性能趋势
- 记录破坏性变更
- 审查安全扫描结果
- 按环境验证配置
