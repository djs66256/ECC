---
paths:
  - "**/*.cs"
  - "**/*.csx"
translated_from: coding-style.md
translated_at: 2026-06-22
---

# C# 编码风格 (C# Coding Style)

> 此文件以 C# 特定的内容扩展了 [common/coding-style.md](../common/coding-style.md)。

## 标准 (Standards)

- 遵循当前的 .NET 约定并启用可空引用类型
- 在公共和内部 API 上优先使用显式访问修饰符
- 保持文件与其定义的主要类型对齐

## 类型与模型 (Types and Models)

- 对于不可变的值类型模型，优先使用 `record` 或 `record struct`
- 对于具有标识和生命周期的实体或类型，使用 `class`
- 对于服务边界和抽象，使用 `interface`
- 在应用代码中避免使用 `dynamic`；优先使用泛型或显式模型

```csharp
public sealed record UserDto(Guid Id, string Email);

public interface IUserRepository
{
    Task<UserDto?> FindByIdAsync(Guid id, CancellationToken cancellationToken);
}
```

## 不可变性 (Immutability)

- 对于共享状态，优先使用 `init` 设置器、构造函数参数和不可变集合
- 在生成更新状态时，不要就地修改输入模型

```csharp
public sealed record UserProfile(string Name, string Email);

public static UserProfile Rename(UserProfile profile, string name) =>
    profile with { Name = name };
```

## 异步与错误处理 (Async and Error Handling)

- 优先使用 `async`/`await`，而非 `.Result` 或 `.Wait()` 等阻塞调用
- 在公共异步 API 中传递 `CancellationToken`
- 抛出特定异常并使用结构化属性记录日志

```csharp
public async Task<Order> LoadOrderAsync(
    Guid orderId,
    CancellationToken cancellationToken)
{
    try
    {
        return await repository.FindAsync(orderId, cancellationToken)
            ?? throw new InvalidOperationException($"Order {orderId} was not found.");
    }
    catch (Exception ex)
    {
        logger.LogError(ex, "Failed to load order {OrderId}", orderId);
        throw;
    }
}
```

## 格式化 (Formatting)

- 使用 `dotnet format` 进行格式化和分析器修复
- 保持 `using` 指令有序并移除未使用的导入
- 仅在保持可读性的前提下使用表达式体成员
