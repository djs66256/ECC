---
name: springboot-tdd
description: 使用 JUnit 5、Mockito、MockMvc、Testcontainers 和 JaCoCo 对 Spring Boot 进行测试驱动开发。在添加功能、修复 Bug 或重构时使用。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# Spring Boot TDD 工作流 (Spring Boot TDD Workflow)

针对 Spring Boot 服务的 TDD 指南，要求 80% 以上的覆盖率（单元测试 + 集成测试）。

## 何时使用 (When to Use)

- 新功能或端点
- Bug 修复或重构
- 添加数据访问逻辑或安全规则

## 工作流 (Workflow)

1. 先编写测试（测试应失败）
2. 实现最少代码使其通过
3. 在测试通过状态下重构
4. 强制执行覆盖率检查 (JaCoCo)

## 单元测试 (Unit Tests)（JUnit 5 + Mockito）

```java
@ExtendWith(MockitoExtension.class)
class MarketServiceTest {
  @Mock MarketRepository repo;
  @InjectMocks MarketService service;

  @Test
  void createsMarket() {
    CreateMarketRequest req = new CreateMarketRequest("name", "desc", Instant.now(), List.of("cat"));
    when(repo.save(any())).thenAnswer(inv -> inv.getArgument(0));

    Market result = service.create(req);

    assertThat(result.name()).isEqualTo("name");
    verify(repo).save(any());
  }
}
```

模式 (Patterns)：
- Arrange-Act-Assert（准备-执行-断言）
- 避免部分模拟 (partial mocks)，优先使用显式存根 (explicit stubbing)
- 对变体使用 `@ParameterizedTest`

## Web 层测试 (Web Layer Tests)（MockMvc）

```java
@WebMvcTest(MarketController.class)
class MarketControllerTest {
  @Autowired MockMvc mockMvc;
  @MockBean MarketService marketService;

  @Test
  void returnsMarkets() throws Exception {
    when(marketService.list(any())).thenReturn(Page.empty());

    mockMvc.perform(get("/api/markets"))
        .andExpect(status().isOk())
        .andExpect(jsonPath("$.content").isArray());
  }
}
```

## 集成测试 (Integration Tests)（SpringBootTest）

```java
@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
class MarketIntegrationTest {
  @Autowired MockMvc mockMvc;

  @Test
  void createsMarket() throws Exception {
    mockMvc.perform(post("/api/markets")
        .contentType(MediaType.APPLICATION_JSON)
        .content("""
          {"name":"Test","description":"Desc","endDate":"2030-01-01T00:00:00Z","categories":["general"]}
        """))
      .andExpect(status().isCreated());
  }
}
```

## 持久化测试 (Persistence Tests)（DataJpaTest）

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Import(TestContainersConfig.class)
class MarketRepositoryTest {
  @Autowired MarketRepository repo;

  @Test
  void savesAndFinds() {
    MarketEntity entity = new MarketEntity();
    entity.setName("Test");
    repo.save(entity);

    Optional<MarketEntity> found = repo.findByName("Test");
    assertThat(found).isPresent();
  }
}
```

## Testcontainers

- 使用可重用容器 (reusable containers) 为 Postgres/Redis 搭建与生产环境一致的测试环境
- 通过 `@DynamicPropertySource` 将 JDBC URL 注入 Spring 上下文

## 覆盖率 (Coverage)（JaCoCo）

Maven 代码片段 (Maven snippet)：

```xml
<plugin>
  <groupId>org.jacoco</groupId>
  <artifactId>jacoco-maven-plugin</artifactId>
  <version>0.8.14</version>
  <executions>
    <execution>
      <goals><goal>prepare-agent</goal></goals>
    </execution>
    <execution>
      <id>report</id>
      <phase>verify</phase>
      <goals><goal>report</goal></goals>
    </execution>
  </executions>
</plugin>
```

## 断言 (Assertions)

- 优先使用 AssertJ（`assertThat`）以提高可读性
- 对于 JSON 响应，使用 `jsonPath`
- 对于异常：`assertThatThrownBy(...)`

## 测试数据构建器 (Test Data Builders)

```java
class MarketBuilder {
  private String name = "Test";
  MarketBuilder withName(String name) { this.name = name; return this; }
  Market build() { return new Market(null, name, MarketStatus.ACTIVE); }
}
```

## CI 命令 (CI Commands)

- Maven：`mvn -T 4 test` 或 `mvn verify`
- Gradle：`./gradlew test jacocoTestReport`

**记住 (Remember)**：保持测试快速、隔离和确定。测试行为，而非实现细节。
