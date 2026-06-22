---
paths:
  - "**/*.cs"
  - "**/*.csx"
translated_from: patterns.md
translated_at: 2026-06-22
---

# C# 模式 (C# Patterns)

> 本文档使用 C# 特定内容扩展了 [common/patterns.md](../common/patterns.md)。

## API 响应模式 (API Response Pattern)

```csharp
public sealed record ApiResponse<T>(
    bool Success,
    T? Data = default,
    string? Error = null,
    object? Meta = null);
```

## 仓储模式 (Repository Pattern)

```csharp
public interface IRepository<T>
{
    Task<IReadOnlyList<T>> FindAllAsync(CancellationToken cancellationToken);
    Task<T?> FindByIdAsync(Guid id, CancellationToken cancellationToken);
    Task<T> CreateAsync(T entity, CancellationToken cancellationToken);
    Task<T> UpdateAsync(T entity, CancellationToken cancellationToken);
    Task DeleteAsync(Guid id, CancellationToken cancellationToken);
}
```

## 选项模式 (Options Pattern)

使用强类型选项进行配置，而不是在整个代码库中直接读取原始字符串。

```csharp
public sealed class PaymentsOptions
{
    public const string SectionName = "Payments";
    public required string BaseUrl { get; init; }
    public required string ApiKeySecretName { get; init; }
}
```

## 依赖注入 (Dependency Injection)

- 在服务边界依赖接口
- 保持构造函数专注；如果服务需要过多依赖，拆分职责
- 有意图地注册生命周期：无状态/共享服务使用单例 (singleton)，请求数据使用作用域 (scoped)，轻量级纯工作组件使用瞬态 (transient)
