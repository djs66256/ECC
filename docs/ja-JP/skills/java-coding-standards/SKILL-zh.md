---
name: java-coding-standards
description: 面向Spring Boot服务的Java编码规范：命名、不可变性、Optional使用、流式处理、异常、泛型、项目布局。
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Java编码规范

Spring Boot服务中可读且可维护的Java(17+)代码规范。

## 核心原则

- 优先清晰而非巧妙
- 默认不可变；最小化共享可变状态
- 通过有意义的异常尽早失败
- 一致的命名和包结构

## 命名

```java
// PASS: 类/记录：PascalCase
public class MarketService {}
public record Money(BigDecimal amount, Currency currency) {}

// PASS: 方法/字段：camelCase
private final MarketRepository marketRepository;
public Market findBySlug(String slug) {}

// PASS: 常量：UPPER_SNAKE_CASE
private static final int MAX_PAGE_SIZE = 100;
```

## 不可变性

```java
// PASS: 优先使用record和final字段
public record MarketDto(Long id, String name, MarketStatus status) {}

public class Market {
  private final Long id;
  private final String name;
  // 仅含getter，无setter
}
```

## Optional的使用

```java
// PASS: 从find*方法返回Optional
Optional<Market> market = marketRepository.findBySlug(slug);

// PASS: 使用map/flatMap代替get()
return market
    .map(MarketResponse::from)
    .orElseThrow(() -> new EntityNotFoundException("Market not found"));
```

## 流式处理最佳实践

```java
// PASS: 使用流进行转换并保持管道简短
List<String> names = markets.stream()
    .map(Market::name)
    .filter(Objects::nonNull)
    .toList();

// FAIL: 避免复杂的嵌套流；优先使用循环以提高清晰度
```

## 异常

- 对领域错误使用非检查异常；将技术异常与上下文一起包装
- 创建领域特定异常（例如：`MarketNotFoundException`）
- 避免宽泛的`catch (Exception ex)`（除非在集中位置重新抛出/记录日志）

```java
throw new MarketNotFoundException(slug);
```

## 泛型与类型安全

- 避免原始类型；声明泛型参数
- 对可重用工具优先使用有界泛型

```java
public <T extends Identifiable> Map<Long, T> indexById(Collection<T> items) { ... }
```

## 项目结构(Maven/Gradle)

```
src/main/java/com/example/app/
  config/
  controller/
  service/
  repository/
  domain/
  dto/
  util/
src/main/resources/
  application.yml
src/test/java/... (镜像main目录)
```

## 格式与风格

- 统一使用2或4空格（项目标准）
- 每个文件一个公共顶层类型
- 保持方法简短集中；提取辅助方法
- 成员顺序：常量、字段、构造方法、public方法、protected、private

## 应避免的代码坏味道

- 过长的参数列表 → 使用DTO/构建器
- 深层嵌套 → 提前返回
- 魔法数字 → 命名常量
- 静态可变状态 → 优先使用依赖注入
- 静默catch块 → 记录日志并处理或重新抛出

## 日志记录

```java
private static final Logger log = LoggerFactory.getLogger(MarketService.class);
log.info("fetch_market slug={}", slug);
log.error("failed_fetch_market slug={}", slug, ex);
```

## Null处理

- 仅在没有其他选择时接受`@Nullable`；否则使用`@NonNull`
- 对输入使用Bean Validation（`@NotNull`、`@NotBlank`）

## 测试期望

- 使用JUnit 5 + AssertJ进行流畅断言
- 使用Mockito进行模拟；尽量避免部分模拟
- 优先使用确定性测试；不使用隐藏的sleep

**请记住**：保持代码有意性、类型化、可观测性。除非证明有必要，否则优先优化可维护性而非微优化。
