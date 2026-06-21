---
paths:
  - "**/*.cs"
  - "**/*.csx"
translated_from: coding-style.md
translated_at: 2026-06-21
---

# C# 编码风格 (C# Coding Style)

> 此文件扩展了 [common/coding-style.md](../common/coding-style.md) 的 C# 特定内容。

## 标准

- 遵循当前 .NET 约定，启用可为空引用类型 (nullable reference types)
- 公有和内部 API 优先使用显式访问修饰符
- 文件应按照其中定义的主要类型进行组织

## 类型与模型

- 对于不可变值类模型，优先使用 `record` 或 `record struct`
- 对于具有标识和生命周期 (ID and lifecycle) 的实体和类型，使用 `class`
- 对于服务边界和抽象，使用 `interface`
- 避免在应用程序代码中使用 `dynamic`；优先使用泛型或显式模型

```csharp
public sealed record UserDto(Guid Id, string Email);

public interface IUserRepository
{
    Task<UserDto?> FindByIdAsync(Guid id, CancellationToken cancellationToken);
}
```

## 不可变性

- 对于共享状态，优先使用 `init` 设置器、构造函数参数和不可变集合
- 在生成更新状态时，不要原地修改 (mutate) 输入模型

```csharp
public sealed record UserProfile(string Name, string Email);

public static UserProfile Rename(UserProfile profile, string name) =>
    profile with { Name = name };
```

## 异步与错误处理

- 优先使用 `async`/`await`，而不是 `.Result` 或 `.Wait()` 等阻塞调用
- 通过公有异步 API 传递 `CancellationToken`
- 抛出特定异常，并使用结构化属性记录日志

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

## 格式

- 使用 `dotnet format` 进行格式化和分析器修复
- 整理 `using` 指令，删除未使用的导入
- 仅在可保持可读性的情况下，优先使用表达式主体成员
