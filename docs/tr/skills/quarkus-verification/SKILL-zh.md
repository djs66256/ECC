---
name: quarkus-verification
description: "Quarkus 项目的验证循环：发布或 PR 前的构建、静态分析、带覆盖率的测试、安全扫描、Native 编译及差异审查。"
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Quarkus 验证循环 (Quarkus Dogrulama Dongusu)

在 PR 之前、重大更改之后以及部署之前运行。

## 何时启用 (Ne Zaman Aktif Edilir)

- 在为 Quarkus 服务打开 Pull Request 之前
- 在大规模重构或依赖升级之后
- 在 Staging 或 Production 部署之前进行验证
- 运行完整的 Build → Lint → Test → 安全扫描 → Native 编译流水线 (Pipeline)
- 验证测试覆盖率满足阈值（80%+）
- 测试 Native Image 兼容性

## 阶段 1：构建 (Faz 1: Build)

```bash
# Maven
mvn clean verify -DskipTests

# Gradle
./gradlew clean assemble -x test
```

如果构建失败，请停止并修复编译错误。

## 阶段 2：静态分析 (Faz 2: Static Analiz)

### Checkstyle, PMD, SpotBugs (Maven)

```bash
mvn checkstyle:check pmd:check spotbugs:check
```

### SonarQube（如果已配置）(yapilandirilmissa)

```bash
mvn sonar:sonar \
  -Dsonar.projectKey=my-quarkus-project \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=${SONAR_TOKEN}
```

### 常见待处理问题 (Ele Alinacak Yaygin Sorunlar)

- 未使用的导入 (Import) 或变量
- 复杂方法（高 Cyclomatic Complexity 圈复杂度）
- 潜在的空指针解引用 (Null Pointer Dereference)
- SpotBugs 标记的安全问题

## 阶段 3：测试 + 覆盖率 (Faz 3: Testler + Kapsam)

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

### 测试分类 (Test Kategorileri)

#### 单元测试 (Unit Testler)
使用 Mock 的依赖项测试服务逻辑：

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
  @Mock UserRepository userRepository;
  @InjectMocks UserService userService;

  @Test
  void createUser_validInput_returnsUser() {
    var dto = new CreateUserDto("Alice", "alice@example.com");

    // Panache persist() void döndürür — doNothing + verify kullanın
    doNothing().when(userRepository).persist(any(User.class));

    User result = userService.create(dto);

    assertThat(result.name).isEqualTo("Alice");
    verify(userRepository).persist(any(User.class));
  }
}
```

#### 集成测试 (Entegrasyon Testleri)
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

#### API 测试 (API Testleri)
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

### 覆盖率报告 (Kapsam Raporu)

查看 `target/site/jacoco/index.html` 页面了解详细的覆盖率信息：
- 总体行覆盖率（目标：80%+）
- 分支覆盖率（目标：70%+）
- 识别未覆盖的关键路径

## 阶段 4：安全扫描 (Faz 4: Guvenlik Taramasi)

### 依赖安全漏洞检查（Maven）(Bagimlilik Guvenlik Aciklari (Maven))

```bash
mvn org.owasp:dependency-check-maven:check
```

查看 `target/dependency-check-report.html` 报告中的 CVE（通用漏洞披露）。

### Quarkus 安全审计 (Quarkus Guvenlik Denetimi)

```bash
# 检查存在安全漏洞的扩展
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

### 常见安全检查 (Yaygin Guvenlik Kontrolleri)

- [ ] 所有机密信息在环境变量中（不在代码中）
- [ ] 所有端点进行输入验证
- [ ] 已配置身份验证/授权
- [ ] CORS 正确配置
- [ ] 安全头已设置
- [ ] 密码使用 BCrypt 进行哈希处理
- [ ] SQL 注入防护（参数化查询）
- [ ] 公共端点上的速率限制 (Rate Limiting)

## 阶段 5：Native 编译 (Faz 5: Native Derleme)

测试 GraalVM Native Image 兼容性：

```bash
# 生成 Native 可执行文件
mvn package -Dnative

# 或使用容器
mvn package -Dnative -Dquarkus.native.container-build=true

# 测试 Native 可执行文件
./target/*-runner

# 运行基本冒烟测试
curl http://localhost:8080/q/health/live
curl http://localhost:8080/q/health/ready
```

### Native Image 故障排除 (Native Image Sorun Giderme)

常见问题：
- **Reflection（反射）**：为动态类添加 Reflection 配置
- **Resources（资源）**：使用 `quarkus.native.resources.includes` 包含资源文件
- **JNI**：如果使用 Native 库，请注册 JNI 类

示例反射配置：
```java
@RegisterForReflection(targets = {MyDynamicClass.class})
public class ReflectionConfiguration {}
```

## 阶段 6：性能测试 (Faz 6: Performans Testi)

### 使用 K6 进行负载测试 (K6 ile Yuk Testi)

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

### 监控指标 (Izlenecek Metrikler)

- 响应时间（p50、p95、p99）
- 吞吐量（请求/秒）
- 错误率
- 内存使用
- CPU 使用

## 阶段 7：健康检查 (Faz 7: Saglik Kontrolleri)

```bash
# Liveness
curl http://localhost:8080/q/health/live

# Readiness
curl http://localhost:8080/q/health/ready

# 所有健康检查
curl http://localhost:8080/q/health

# 指标（如果已启用）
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

## 阶段 8：容器镜像构建 (Faz 8: Container Image Build)

```bash
# 构建容器镜像
mvn package -Dquarkus.container-image.build=true

# 或指定镜像仓库
mvn package \
  -Dquarkus.container-image.build=true \
  -Dquarkus.container-image.registry=docker.io \
  -Dquarkus.container-image.group=myorg \
  -Dquarkus.container-image.tag=1.0.0

# 测试容器
docker run -p 8080:8080 myorg/my-quarkus-app:1.0.0
```

### 容器安全扫描 (Container Guvenlik Taramasi)

```bash
# Trivy
trivy image myorg/my-quarkus-app:1.0.0

# Grype
grype myorg/my-quarkus-app:1.0.0
```

## 阶段 9：配置验证 (Faz 9: Yapilandirma Dogrulama)

```bash
# 检查所有配置属性
mvn quarkus:info

# 列出所有配置源
curl http://localhost:8080/q/dev/io.quarkus.quarkus-vertx-http/config
```

### 环境特定检查 (Ortama Ozgu Kontroller)

- [ ] 数据库 URL 按环境配置
- [ ] 敏感信息已外部化（Vault、环境变量）
- [ ] 日志级别适当
- [ ] CORS 源地址设置正确
- [ ] 已配置速率限制 (Rate Limiting)
- [ ] 已启用监控/链路追踪 (Tracing)

## 阶段 10：文档审查 (Faz 10: Dokumantasyon Incelemesi)

- [ ] OpenAPI/Swagger 文档是最新的（`/q/swagger-ui`）
- [ ] README 包含安装说明
- [ ] API 变更已记录
- [ ] 破坏性变更 (Breaking Change) 的迁移指南
- [ ] 配置属性已记录

生成 OpenAPI 规范：
```bash
curl http://localhost:8080/q/openapi -o openapi.json
```

## 验证检查清单 (Dogrulama Kontrol Listesi)

### 代码质量 (Kod Kalitesi)
- [ ] 构建无警告通过
- [ ] 静态分析干净（无高/中风险问题）
- [ ] 代码遵循团队规范
- [ ] PR 中无注释掉的代码或 TODO (待办项)

### 测试 (Test)
- [ ] 所有测试通过
- [ ] 代码覆盖率 ≥ 80%
- [ ] 使用真实数据库的集成测试
- [ ] 安全测试通过
- [ ] 性能在可接受范围内

### 安全 (Guvenlik)
- [ ] 无依赖安全漏洞
- [ ] 身份验证/授权已测试
- [ ] 输入验证已完成
- [ ] 敏感信息不在源代码中
- [ ] 安全头已配置

### 部署 (Deployment)
- [ ] Native 编译成功
- [ ] 容器镜像正常构建
- [ ] 健康检查返回正确响应
- [ ] 目标环境的配置有效

### Native Image
- [ ] Native 可执行文件正常生成
- [ ] Native 测试通过
- [ ] 启动时间 < 100 毫秒
- [ ] 内存占用可接受

## 自动验证脚本 (Otomatik Dogrulama Script'i)

```bash
#!/bin/bash
set -e

echo "=== Faz 1: Build ==="
mvn clean verify -DskipTests

echo "=== Faz 2: Static Analiz ==="
mvn checkstyle:check pmd:check spotbugs:check

echo "=== Faz 3: Testler + Kapsam ==="
mvn test jacoco:report jacoco:check

echo "=== Faz 4: Guvenlik Taramasi ==="
mvn org.owasp:dependency-check-maven:check

echo "=== Faz 5: Native Derleme ==="
mvn package -Dnative -Dquarkus.native.container-build=true

echo "=== Tum Fazlar Tamamlandi ==="
echo "Raporlari inceleyin:"
echo "  - Kapsam: target/site/jacoco/index.html"
echo "  - Guvenlik: target/dependency-check-report.html"
echo "  - Native: target/*-runner"
```

## CI/CD 集成 (CI/CD Entegrasyonu)

### GitHub Actions 示例 (GitHub Actions Ornegi)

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

## 最佳实践 (En Iyi Uygulamalar)

- 在每个 PR 之前运行验证循环
- 在 CI/CD 流水线 (Pipeline) 中自动化
- 立即修复问题；不积累技术债务
- 保持覆盖率在 80% 以上
- 定期更新依赖项
- 定期测试 Native 编译
- 监控性能趋势
- 记录破坏性变更 (Breaking Change)
- 审查安全扫描结果
- 验证每个环境的配置
