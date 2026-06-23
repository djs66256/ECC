---
name: quarkus-verification
description: "Quarkus 项目的验证循环：构建、静态分析、覆盖测试、安全扫描、原生编译以及在发布或 PR 前的差异审查。"
metadata:
  origin: ECC
translated_from: en
translated_at: 2026-06-22
---

# Quarkus 验证循环 (Verification Loop)

在 PR 前、重大变更后以及部署前运行。

## 何时激活 (When to Activate)

- 在提交 Quarkus 服务的拉取请求之前
- 在重大重构或依赖升级之后
- 预部署验证，用于预发或生产环境
- 运行完整的构建 → 代码检查 → 测试 → 安全扫描 → 原生编译 (Native Compilation) 流水线
- 验证测试覆盖率满足阈值（80% 以上）
- 测试原生镜像 (Native Image) 兼容性

## 阶段 1：构建 (Build)

```bash
# Maven
mvn clean verify -DskipTests

# Gradle
./gradlew clean assemble -x test
```

如果构建失败，请停止并修复编译错误。

## 阶段 2：静态分析 (Static Analysis)

### Checkstyle、PMD、SpotBugs (Maven)

```bash
mvn checkstyle:check pmd:check spotbugs:check
```

### SonarQube（如已配置）

```bash
mvn sonar:sonar \
  -Dsonar.projectKey=my-quarkus-project \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=${SONAR_TOKEN}
```

### 需要解决的常见问题 (Common Issues to Address)

- 未使用的导入或变量
- 复杂方法（高圈复杂度）
- 潜在的空指针解引用
- SpotBugs 标记的安全问题

## 阶段 3：测试 + 覆盖率 (Tests + Coverage)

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

### 测试分类 (Test Categories)

#### 单元测试 (Unit Tests)
使用模拟依赖测试服务逻辑：

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
  @Mock UserRepository userRepository;
  @InjectMocks UserService userService;

  @Test
  void createUser_validInput_returnsUser() {
    var dto = new CreateUserDto("Alice", "alice@example.com");

    // Panache persist() is void — use doNothing + verify
    doNothing().when(userRepository).persist(any(User.class));

    User result = userService.create(dto);

    assertThat(result.name).isEqualTo("Alice");
    verify(userRepository).persist(any(User.class));
  }
}
```

#### 集成测试 (Integration Tests)
使用真实数据库（Testcontainers）进行测试：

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

#### API 测试 (API Tests)
使用 REST Assured 测试 REST 端点：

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

查看 `target/site/jacoco/index.html` 获取详细覆盖率：
- 总体行覆盖率（目标：80%+）
- 分支覆盖率（目标：70%+）
- 识别未覆盖的关键路径

## 阶段 4：安全扫描 (Security Scanning)

### 依赖漏洞 (Maven)

```bash
mvn org.owasp:dependency-check-maven:check
```

查看 `target/dependency-check-report.html` 中的 CVE 信息。

### Quarkus 安全审计 (Security Audit)

```bash
# 检查易受攻击的扩展
mvn quarkus:audit

# 列出所有扩展
mvn quarkus:list-extensions
```

### OWASP ZAP（API 安全测试）

```bash
docker run -t owasp/zap2docker-stable zap-api-scan.py \
  -t http://localhost:8080/q/openapi \
  -f openapi
```

### 常见安全检查 (Common Security Checks)

- [ ] 所有密钥存储在环境变量中（不在代码中）
- [ ] 所有端点进行输入验证
- [ ] 配置了认证/授权
- [ ] 正确配置了 CORS
- [ ] 设置了安全头
- [ ] 使用 BCrypt 对密码进行哈希处理
- [ ] SQL 注入防护（参数化查询）
- [ ] 公共端点的速率限制 (Rate Limiting)

## 阶段 5：原生编译 (Native Compilation)

测试 GraalVM 原生镜像兼容性：

```bash
# 构建原生可执行文件
mvn package -Dnative

# 或使用容器构建
mvn package -Dnative -Dquarkus.native.container-build=true

# 测试原生可执行文件
./target/*-runner

# 运行基础冒烟测试
curl http://localhost:8080/q/health/live
curl http://localhost:8080/q/health/ready
```

### 原生镜像故障排查 (Native Image Troubleshooting)

常见问题：
- **反射 (Reflection)**：为动态类添加反射配置
- **资源 (Resources)**：使用 `quarkus.native.resources.includes` 包含资源
- **JNI**：如果使用原生库，注册 JNI 类

反射配置示例：
```java
@RegisterForReflection(targets = {MyDynamicClass.class})
public class ReflectionConfiguration {}
```

## 阶段 6：性能测试 (Performance Testing)

### 使用 K6 进行负载测试 (Load Testing with K6)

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

运行：
```bash
k6 run load-test.js
```

### 需要监控的指标 (Metrics to Monitor)

- 响应时间（p50、p95、p99）
- 吞吐量（请求/秒）
- 错误率
- 内存使用情况
- CPU 使用情况

## 阶段 7：健康检查 (Health Checks)

```bash
# 存活检查
curl http://localhost:8080/q/health/live

# 就绪检查
curl http://localhost:8080/q/health/ready

# 所有健康检查
curl http://localhost:8080/q/health

# 指标（如已启用）
curl http://localhost:8080/q/metrics
```

预期响应：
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

## 阶段 8：容器镜像构建 (Container Image Build)

```bash
# 构建容器镜像
mvn package -Dquarkus.container-image.build=true

# 或使用特定仓库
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

## 阶段 9：配置验证 (Configuration Validation)

```bash
# 检查所有配置属性
mvn quarkus:info

# 列出所有配置源
curl http://localhost:8080/q/dev/io.quarkus.quarkus-vertx-http/config
```

### 环境特定检查 (Environment-Specific Checks)

- [ ] 按环境配置数据库 URL
- [ ] 密钥外部化（Vault、环境变量）
- [ ] 日志级别设置适当
- [ ] CORS 源正确设置
- [ ] 已配置速率限制
- [ ] 启用监控/链路追踪

## 阶段 10：文档审查 (Documentation Review)

- [ ] OpenAPI/Swagger 文档是最新的（`/q/swagger-ui`）
- [ ] README 包含设置说明
- [ ] API 变更已记录
- [ ] 破坏性变更的迁移指南
- [ ] 配置属性已记录

生成 OpenAPI 规范：
```bash
curl http://localhost:8080/q/openapi -o openapi.json
```

## 验证清单 (Verification Checklist)

### 代码质量 (Code Quality)
- [ ] 构建通过，无警告
- [ ] 静态分析干净（无高/中等级问题）
- [ ] 代码遵循团队约定
- [ ] PR 中没有被注释掉的代码或 TODO

### 测试 (Testing)
- [ ] 所有测试通过
- [ ] 代码覆盖率 ≥ 80%
- [ ] 使用真实数据库的集成测试
- [ ] 安全测试通过
- [ ] 性能在可接受范围内

### 安全 (Security)
- [ ] 无依赖漏洞
- [ ] 认证/授权已测试
- [ ] 输入验证完整
- [ ] 密钥不在源代码中
- [ ] 安全头已配置

### 部署 (Deployment)
- [ ] 原生编译成功
- [ ] 容器镜像构建成功
- [ ] 健康检查响应正确
- [ ] 配置对目标环境有效

### 原生镜像 (Native Image)
- [ ] 原生可执行文件构建成功
- [ ] 原生测试通过
- [ ] 启动时间 < 100ms
- [ ] 内存占用可接受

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

## CI/CD 集成 (CI/CD Integration)

### GitHub Actions 示例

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

- 在每次 PR 前运行验证循环
- 在 CI/CD 流水线中自动化
- 立即修复问题；不要累积技术债务 (Technical Debt)
- 保持覆盖率在 80% 以上
- 定期更新依赖
- 定期测试原生编译
- 监控性能趋势
- 记录破坏性变更
- 审查安全扫描结果
- 为每个环境验证配置
