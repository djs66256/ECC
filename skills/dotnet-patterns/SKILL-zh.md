---
name: dotnet-patterns
description: 地道的 C# 与 .NET 模式、约定、依赖注入 (Dependency Injection)、异步/等待 (async/await) 以及构建健壮、可维护的 .NET 应用程序的最佳实践。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# .NET 开发模式 (.NET Development Patterns)

地道的 C# 与 .NET 模式，用于构建健壮、高性能、可维护的应用程序。

## 何时激活 (When to Activate)

- 编写新的 C# 代码时
- 审查 C# 代码时
- 重构现有 .NET 应用程序时
- 使用 ASP.NET Core 设计服务架构时

## 核心原则 (Core Principles)

### 1. 优先使用不可变性 (Prefer Immutability)

对数据模型使用记录 (record) 和仅初始化 (init-only) 属性。可变性应是一个显式且有充分理由的选择。

```csharp
// 好的做法：不可变值对象 (Immutable value object)
public sealed record Money(decimal Amount, string Currency);

// 好的做法：带 init 设置器的不可变 DTO
public sealed class CreateOrderRequest
{
    public required string CustomerId { get; init; }
    public required IReadOnlyList<OrderItem> Items { get; init; }
}

// 差的实践：带公共设置器的可变模型 (Mutable model)
public class Order
{
    public string CustomerId { get; set; }
    public List<OrderItem> Items { get; set; }
}
```

### 2. 显式优于隐式 (Explicit Over Implicit)

对可空性 (nullability)、访问修饰符 (access modifier) 和意图要清晰明确。

```csharp
// 好的做法：显式的访问修饰符和可空性 (Explicit access modifiers and nullability)
public sealed class UserService
{
    private readonly IUserRepository _repository;
    private readonly ILogger<UserService> _logger;

    public UserService(IUserRepository repository, ILogger<UserService> logger)
    {
        _repository = repository ?? throw new ArgumentNullException(nameof(repository));
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }

    public async Task<User?> FindByIdAsync(Guid id, CancellationToken cancellationToken)
    {
        return await _repository.FindByIdAsync(id, cancellationToken);
    }
}
```

### 3. 依赖抽象 (Depend on Abstractions)

使用接口 (interface) 定义服务边界。通过依赖注入 (Dependency Injection, DI) 容器注册。

```csharp
// 好的做法：基于接口的依赖 (Interface-based dependency)
public interface IOrderRepository
{
    Task<Order?> FindByIdAsync(Guid id, CancellationToken cancellationToken);
    Task<IReadOnlyList<Order>> FindByCustomerAsync(string customerId, CancellationToken cancellationToken);
    Task AddAsync(Order order, CancellationToken cancellationToken);
}

// 注册
builder.Services.AddScoped<IOrderRepository, SqlOrderRepository>();
```

## 异步/等待模式 (Async/Await Patterns)

### 正确使用异步 (Proper Async Usage)

```csharp
// 好的做法：全程异步，携带 CancellationToken
public async Task<OrderSummary> GetOrderSummaryAsync(
    Guid orderId,
    CancellationToken cancellationToken)
{
    var order = await _repository.FindByIdAsync(orderId, cancellationToken)
        ?? throw new NotFoundException($"Order {orderId} not found");

    var customer = await _customerService.GetAsync(order.CustomerId, cancellationToken);

    return new OrderSummary(order, customer);
}

// 差的实践：在异步上阻塞 (Blocking on async)
public OrderSummary GetOrderSummary(Guid orderId)
{
    var order = _repository.FindByIdAsync(orderId, CancellationToken.None).Result; // 死锁风险 (Deadlock risk)
    return new OrderSummary(order);
}
```

### 并行异步操作 (Parallel Async Operations)

```csharp
// 好的做法：并发独立操作 (Concurrent independent operations)
public async Task<DashboardData> LoadDashboardAsync(CancellationToken cancellationToken)
{
    var ordersTask = _orderService.GetRecentAsync(cancellationToken);
    var metricsTask = _metricsService.GetCurrentAsync(cancellationToken);
    var alertsTask = _alertService.GetActiveAsync(cancellationToken);

    await Task.WhenAll(ordersTask, metricsTask, alertsTask);

    return new DashboardData(
        Orders: await ordersTask,
        Metrics: await metricsTask,
        Alerts: await alertsTask);
}
```

## 选项模式 (Options Pattern)

将配置节绑定到强类型对象。

```csharp
public sealed class SmtpOptions
{
    public const string SectionName = "Smtp";

    public required string Host { get; init; }
    public required int Port { get; init; }
    public required string Username { get; init; }
    public bool UseSsl { get; init; } = true;
}

// 注册
builder.Services.Configure<SmtpOptions>(
    builder.Configuration.GetSection(SmtpOptions.SectionName));

// 通过注入使用
public class EmailService(IOptions<SmtpOptions> options)
{
    private readonly SmtpOptions _smtp = options.Value;
}
```

## 结果模式 (Result Pattern)

返回显式的成功/失败，而非对预期内的失败抛出异常。

```csharp
public sealed record Result<T>
{
    public bool IsSuccess { get; }
    public T? Value { get; }
    public string? Error { get; }

    private Result(T value) { IsSuccess = true; Value = value; }
    private Result(string error) { IsSuccess = false; Error = error; }

    public static Result<T> Success(T value) => new(value);
    public static Result<T> Failure(string error) => new(error);
}

// 使用
public async Task<Result<Order>> PlaceOrderAsync(CreateOrderRequest request)
{
    if (request.Items.Count == 0)
        return Result<Order>.Failure("Order must contain at least one item");

    var order = Order.Create(request);
    await _repository.AddAsync(order, CancellationToken.None);
    return Result<Order>.Success(order);
}
```

## 搭配 EF Core 的仓储模式 (Repository Pattern with EF Core)

```csharp
public sealed class SqlOrderRepository : IOrderRepository
{
    private readonly AppDbContext _db;

    public SqlOrderRepository(AppDbContext db) => _db = db;

    public async Task<Order?> FindByIdAsync(Guid id, CancellationToken cancellationToken)
    {
        return await _db.Orders
            .Include(o => o.Items)
            .AsNoTracking()
            .FirstOrDefaultAsync(o => o.Id == id, cancellationToken);
    }

    public async Task<IReadOnlyList<Order>> FindByCustomerAsync(
        string customerId,
        CancellationToken cancellationToken)
    {
        return await _db.Orders
            .Where(o => o.CustomerId == customerId)
            .OrderByDescending(o => o.CreatedAt)
            .AsNoTracking()
            .ToListAsync(cancellationToken);
    }

    public async Task AddAsync(Order order, CancellationToken cancellationToken)
    {
        _db.Orders.Add(order);
        await _db.SaveChangesAsync(cancellationToken);
    }
}
```

## 中间件与管道 (Middleware and Pipeline)

```csharp
// 自定义中间件 (Custom middleware)
public sealed class RequestTimingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestTimingMiddleware> _logger;

    public RequestTimingMiddleware(RequestDelegate next, ILogger<RequestTimingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var stopwatch = Stopwatch.StartNew();
        try
        {
            await _next(context);
        }
        finally
        {
            stopwatch.Stop();
            _logger.LogInformation(
                "Request {Method} {Path} completed in {ElapsedMs}ms with status {StatusCode}",
                context.Request.Method,
                context.Request.Path,
                stopwatch.ElapsedMilliseconds,
                context.Response.StatusCode);
        }
    }
}
```

## 极简 API 模式 (Minimal API Patterns)

```csharp
// 使用路由组组织 (Organized with route groups)
var orders = app.MapGroup("/api/orders")
    .RequireAuthorization()
    .WithTags("Orders");

orders.MapGet("/{id:guid}", async (
    Guid id,
    IOrderRepository repository,
    CancellationToken cancellationToken) =>
{
    var order = await repository.FindByIdAsync(id, cancellationToken);
    return order is not null
        ? TypedResults.Ok(order)
        : TypedResults.NotFound();
});

orders.MapPost("/", async (
    CreateOrderRequest request,
    IOrderService service,
    CancellationToken cancellationToken) =>
{
    var result = await service.PlaceOrderAsync(request, cancellationToken);
    return result.IsSuccess
        ? TypedResults.Created($"/api/orders/{result.Value!.Id}", result.Value)
        : TypedResults.BadRequest(result.Error);
});
```

## 卫语句 (Guard Clauses)

```csharp
// 好的做法：带清晰验证的提前返回 (Early returns with clear validation)
public async Task<ProcessResult> ProcessPaymentAsync(
    PaymentRequest request,
    CancellationToken cancellationToken)
{
    ArgumentNullException.ThrowIfNull(request);

    if (request.Amount <= 0)
        throw new ArgumentOutOfRangeException(nameof(request.Amount), "Amount must be positive");

    if (string.IsNullOrWhiteSpace(request.Currency))
        throw new ArgumentException("Currency is required", nameof(request.Currency));

    // 主路径在此继续，无需嵌套 (Happy path continues here without nesting)
    var gateway = _gatewayFactory.Create(request.Currency);
    return await gateway.ChargeAsync(request, cancellationToken);
}
```

## 应避免的反模式 (Anti-Patterns to Avoid)

| 反模式 (Anti-Pattern) | 修复方案 (Fix) |
|---|---|
| `async void` 方法 | 返回 `Task`（事件处理程序除外） |
| `.Result` 或 `.Wait()` | 使用 `await` |
| `catch (Exception) { }` | 处理或带上下文重新抛出 |
| 构造函数中的 `new Service()` | 使用构造函数注入 (constructor injection) |
| `public` 字段 | 使用带合适访问器的属性 |
| 业务逻辑中的 `dynamic` | 使用泛型 (generics) 或显式类型 |
| 可变的 `static` 状态 | 使用 DI 作用域或 `ConcurrentDictionary` |
| 循环中的 `string.Format` | 使用 `StringBuilder` 或插值字符串处理程序 |
