---
name: fsharp-testing
description: F# 测试模式，涵盖 xUnit、FsUnit、Unquote、基于 FsCheck 的属性测试（Property-Based Testing）、集成测试以及测试组织最佳实践。
metadata:
  origin: ECC
translated_from: fsharp-testing/SKILL.md
translated_at: 2026-06-22
---

# F# 测试模式 (F# Testing Patterns)

针对 F# 应用程序的全面测试模式，使用 xUnit、FsUnit、Unquote、FsCheck 以及现代 .NET 测试实践。

## 何时启用 (When to Activate)

- 为 F# 代码编写新测试
- 审查测试质量与覆盖率
- 为 F# 项目搭建测试基础设施
- 调试不稳定或缓慢的测试

## 测试框架栈 (Test Framework Stack)

| 工具 | 用途 |
|---|---|
| **xUnit** | 测试框架（标准 .NET 生态选择） |
| **FsUnit.xUnit** | 面向 xUnit 的 F# 友好断言语法 |
| **Unquote** | 基于 F# 引用的断言库，提供清晰的失败信息 |
| **FsCheck.xUnit** | 与 xUnit 集成的属性测试（Property-Based Testing） |
| **NSubstitute** | .NET 依赖模拟（Mocking） |
| **Testcontainers** | 集成测试中的真实基础设施 |
| **WebApplicationFactory** | ASP.NET Core 集成测试 |

## 使用 xUnit + FsUnit 编写单元测试 (Unit Tests with xUnit + FsUnit)

### 基本测试结构

```fsharp
module OrderServiceTests

open Xunit
open FsUnit.Xunit

[<Fact>]
let ``create sets status to Pending`` () =
    let order = Order.create "cust-1" [ validItem ]
    order.Status |> should equal Pending

[<Fact>]
let ``confirm changes status to Confirmed`` () =
    let order = Order.create "cust-1" [ validItem ]
    let confirmed = Order.confirm order
    confirmed.Status |> should be (ofCase <@ Confirmed @>)
```

### 使用 Unquote 进行断言

Unquote 使用 F# 引用（Quotations），因此失败信息会显示完整的失败表达式，而不仅仅是"期望 X 得到 Y"。

```fsharp
module OrderValidationTests

open Xunit
open Swensen.Unquote

[<Fact>]
let ``PlaceOrder returns success when request is valid`` () =
    let request = { CustomerId = "cust-123"; Items = [ validItem ] }
    let result = OrderService.placeOrder request
    test <@ Result.isOk result @>

[<Fact>]
let ``order total sums item prices`` () =
    let items = [ { Sku = "A"; Quantity = 2; Price = 10m }
                  { Sku = "B"; Quantity = 1; Price = 5m } ]
    let total = Order.calculateTotal items
    test <@ total = 25m @>

[<Fact>]
let ``validated email rejects empty input`` () =
    let result = ValidatedEmail.create ""
    test <@ Result.isError result @>
```

### 异步测试 (Async Tests)

```fsharp
[<Fact>]
let ``PlaceOrder returns success when request is valid`` () = task {
    let deps = createTestDeps ()
    let request = { CustomerId = "cust-123"; Items = [ validItem ] }

    let! result = OrderService.placeOrder deps request

    test <@ Result.isOk result @>
}

[<Fact>]
let ``PlaceOrder returns error when items are empty`` () = task {
    let deps = createTestDeps ()
    let request = { CustomerId = "cust-123"; Items = [] }

    let! result = OrderService.placeOrder deps request

    test <@ Result.isError result @>
}
```

### 使用 Theory 进行参数化测试 (Parameterized Tests with Theory)

```fsharp
[<Theory>]
[<InlineData("")>]
[<InlineData("   ")>]
let ``PlaceOrder rejects empty customer ID`` (customerId: string) =
    let request = { CustomerId = customerId; Items = [ validItem ] }
    let result = OrderService.placeOrder request
    result |> should be (ofCase <@ Error @>)

[<Theory>]
[<InlineData("", false)>]
[<InlineData("a", false)>]
[<InlineData("user@example.com", true)>]
[<InlineData("user+tag@example.co.uk", true)>]
let ``IsValidEmail returns expected result`` (email: string, expected: bool) =
    test <@ EmailValidator.isValid email = expected @>
```

## 使用 FsCheck 进行属性测试 (Property-Based Testing with FsCheck)

### 使用 FsCheck.xUnit

```fsharp
open FsCheck
open FsCheck.Xunit

[<Property>]
let ``order total is always non-negative`` (items: NonEmptyList<PositiveInt * decimal>) =
    let orderItems =
        items.Get
        |> List.map (fun (qty, price) ->
            { Sku = "SKU"; Quantity = qty.Get; Price = abs price })
    let total = Order.calculateTotal orderItems
    total >= 0m

[<Property>]
let ``serialization roundtrips`` (order: Order) =
    let json = JsonSerializer.Serialize order
    let deserialized = JsonSerializer.Deserialize<Order> json
    deserialized = order
```

### 自定义生成器 (Custom Generators)

```fsharp
type OrderGenerators =
    static member ValidEmail () =
        gen {
            let! user = Gen.elements [ "alice"; "bob"; "carol" ]
            let! domain = Gen.elements [ "example.com"; "test.org" ]
            return $"{user}@{domain}"
        }
        |> Arb.fromGen

[<Property(Arbitrary = [| typeof<OrderGenerators> |])>]
let ``valid emails pass validation`` (email: string) =
    EmailValidator.isValid email
```

## 模拟依赖 (Mocking Dependencies)

### 函数桩 (Function Stubs)（推荐）

```fsharp
let createTestDeps () =
    let mutable savedOrders = []
    { FindOrder = fun id -> task { return Map.tryFind id testData }
      SaveOrder = fun order -> task { savedOrders <- order :: savedOrders }
      SendNotification = fun _ -> Task.CompletedTask }

[<Fact>]
let ``PlaceOrder saves the confirmed order`` () = task {
    let mutable saved = []
    let deps =
        { createTestDeps () with
            SaveOrder = fun order -> task { saved <- order :: saved } }

    let! _ = OrderService.placeOrder deps validRequest

    test <@ saved.Length = 1 @>
}
```

### 针对 .NET 接口使用 NSubstitute

```fsharp
open NSubstitute

[<Fact>]
let ``calls repository with correct ID`` () = task {
    let repo = Substitute.For<IOrderRepository>()
    repo.FindByIdAsync(Arg.Any<Guid>(), Arg.Any<CancellationToken>())
        .Returns(Task.FromResult(Some testOrder))

    let service = OrderService(repo)
    let! _ = service.GetOrder(testOrder.Id, CancellationToken.None)

    do! repo.Received(1).FindByIdAsync(testOrder.Id, Arg.Any<CancellationToken>())
}
```

## ASP.NET Core 集成测试

```fsharp
type OrderApiTests (factory: WebApplicationFactory<Program>) =
    interface IClassFixture<WebApplicationFactory<Program>>

    let client =
        factory.WithWebHostBuilder(fun builder ->
            builder.ConfigureServices(fun services ->
                services.RemoveAll<DbContextOptions<AppDbContext>>() |> ignore
                services.AddDbContext<AppDbContext>(fun options ->
                    options.UseInMemoryDatabase("TestDb") |> ignore) |> ignore))
            .CreateClient()

    [<Fact>]
    member _.``GET order returns 404 when not found`` () = task {
        let! response = client.GetAsync($"/api/orders/{Guid.NewGuid()}")
        test <@ response.StatusCode = HttpStatusCode.NotFound @>
    }
```

## 测试组织 (Test Organization)

```
tests/
  MyApp.Tests/
    Unit/
      OrderServiceTests.fs
      PaymentServiceTests.fs
    Integration/
      OrderApiTests.fs
      OrderRepositoryTests.fs
    Properties/
      OrderPropertyTests.fs
    Helpers/
      TestData.fs
      TestDeps.fs
```

## 常见反模式 (Common Anti-Patterns)

| 反模式 (Anti-Pattern) | 修复方法 (Fix) |
|---|---|
| 测试实现细节 | 测试行为与结果 |
| 可变共享测试状态 | 每次测试使用全新状态 |
| 在异步测试中使用 `Thread.Sleep` | 使用带超时的 `Task.Delay` 或轮询辅助函数 |
| 对 `sprintf` 输出进行断言 | 对类型化值和模式匹配进行断言 |
| 忽略 `CancellationToken` | 始终传递并验证取消逻辑 |
| 跳过属性测试 | 对任何具有明确不变量的函数使用 FsCheck |

## 相关技能 (Related Skills)

- `dotnet-patterns` — 惯用 .NET 模式、依赖注入与架构
- `csharp-testing` — C# 测试模式（共享基础设施如 WebApplicationFactory 和 Testcontainers 同样适用于 F#）

## 运行测试 (Running Tests)

```bash
# 运行所有测试
dotnet test

# 带覆盖率运行
dotnet test --collect:"XPlat Code Coverage"

# 运行特定项目
dotnet test tests/MyApp.Tests/

# 按测试名称筛选
dotnet test --filter "FullyQualifiedName~OrderService"

# 开发期间的监听模式
dotnet watch test --project tests/MyApp.Tests/
```
