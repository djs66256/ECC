---
paths:
  - "**/*.java"
translated_from: coding-style.md
translated_at: 2026-06-21
---

# Java 编码风格

> 此文件使用 Java 特定内容扩展了 [common/coding-style.md](../common/coding-style.md)。

## 格式

- 使用 **google-java-format** 或 **Checkstyle**（Google 或 Sun 风格）强制执行
- 每个文件一个 public 顶层类型
- 一致的缩进：2 或 4 个空格（遵循项目标准）
- 成员顺序：常量、字段、构造函数、public 方法、protected、private

## 不可变性

- 值类型优先使用 `record`（Java 16+）
- 字段默认设为 `final` — 仅在必要时使用可变状态
- 从 public API 返回防御性副本：`List.copyOf()`、`Map.copyOf()`、`Set.copyOf()`
- 写时复制：返回新实例，而非修改现有实例

```java
// GOOD — 不可变的值类型
public record OrderSummary(Long id, String customerName, BigDecimal total) {}

// GOOD — final 字段，无 setter
public class Order {
    private final Long id;
    private final List<LineItem> items;

    public List<LineItem> getItems() {
        return List.copyOf(items);
    }
}
```

## 命名

遵循标准 Java 惯例：
- `PascalCase` — 类、接口、记录、枚举
- `camelCase` — 方法、字段、参数、局部变量
- `SCREAMING_SNAKE_CASE` — `static final` 常量
- 包：全部小写，反向域名（`com.example.app.service`）

## 现代 Java 特性

使用提升清晰度的现代语言特性：
- **记录 (Record)** — DTO 与值类型（Java 16+）
- **密封类 (Sealed Class)** — 封闭类型层级（Java 17+）
- **模式匹配 (Pattern Matching)** — `instanceof` 无需显式转换（Java 16+）
- **文本块 (Text Block)** — 多行字符串（SQL、JSON 模板）（Java 15+）
- **Switch 表达式** — 箭头语法（Java 14+）
- **switch 模式匹配** — 穷尽的密封类型处理（Java 21+）

```java
// 模式匹配 instanceof
if (shape instanceof Circle c) {
    return Math.PI * c.radius() * c.radius();
}

// 密封类型层级
public sealed interface PaymentMethod permits CreditCard, BankTransfer, Wallet {}

// Switch 表达式
String label = switch (status) {
    case ACTIVE -> "Active";
    case SUSPENDED -> "Suspended";
    case CLOSED -> "Closed";
};
```

## Optional 的使用

- 从可能无结果的查询方法中返回 `Optional<T>`
- 使用 `map()`、`flatMap()`、`orElseThrow()` — 不在没有 `isPresent()` 的情况下调用 `get()`
- 不要将 `Optional` 用作字段类型或方法参数

```java
// GOOD
return repository.findById(id)
    .map(ResponseDto::from)
    .orElseThrow(() -> new OrderNotFoundException(id));

// BAD — 作为参数的 Optional
public void process(Optional<String> name) {}
```

## 错误处理

- 领域错误优先使用非受检异常
- 创建继承 `RuntimeException` 的领域特定异常
- 除顶层处理器外，避免宽泛的 `catch (Exception e)`
- 在异常消息中包含上下文信息

```java
public class OrderNotFoundException extends RuntimeException {
    public OrderNotFoundException(Long id) {
        super("Order not found: id=" + id);
    }
}
```

## 流 (Stream)

- 使用流进行转换；保持管道简短（最多 3-4 个操作）
- 在可读性允许时优先使用方法引用：`.map(Order::getTotal)`
- 避免流操作中的副作用
- 复杂逻辑情况下，优先使用循环而非复杂的流管道

## 参考

- 技能：请参阅 `java-coding-standards` 了解完整的编码规范与示例。
- 技能：请参阅 `jpa-patterns` 了解 JPA/Hibernate 实体设计模式。
