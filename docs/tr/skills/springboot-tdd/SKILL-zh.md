---
name: springboot-tdd
description: 使用 JUnit 5、Mockito、MockMvc、Testcontainers 和 JaCoCo 进行 Spring Boot 的测试驱动开发 (Test-driven Development)。适用于添加功能、修复 Bug 或重构时使用。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Spring Boot TDD 工作流

面向 Spring Boot 服务的 TDD（测试驱动开发，Test-driven Development）指南，覆盖率 80%+（单元测试 + 集成测试）。

## 何时使用

- 新功能或端点 (endpoint)
- Bug 修复或重构 (refactoring)
- 添加数据访问逻辑或安全规则

## 工作流

1) 先编写测试（它们应该失败）
2) 实现最简代码使其通过
3) 在保持测试通过（绿色）的同时进行重构 (refactor)
4) 强制执行覆盖率 (JaCoCo)

## 单元测试 (Unit Test, JUnit 5 + Mockito)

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
- Arrange-Act-Assert（安排-执行-断言）
- 避免部分模拟 (partial mock)；优先使用显式桩代码 (explicit stubbing)
- 对不同变体使用 `@ParameterizedTest`

## Web 层测试 (Web Layer Test, MockMvc)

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

## 集成测试 (Integration Test, SpringBootTest)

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

## 持久化测试 (Persistence Test, DataJpaTest)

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

- 使用可复用容器 (container) 运行 Postgres/Redis 以模拟生产环境
- 通过 `@DynamicPropertySource` 将 JDBC URL 注入到 Spring 上下文中

## 覆盖率 (Coverage, JaCoCo)

Maven 片段 (snippet)：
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
- 对 JSON 响应使用 `jsonPath`
- 对于异常 (Exception)：使用 `assertThatThrownBy(...)`

## 测试数据构建器 (Test Data Builder)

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

**请记住**：保持测试快速、隔离且确定。测试行为而非实现细节。
