---
paths:
  - "**/*.fs"
  - "**/*.fsx"
  - "**/*.fsproj"
translated_from: testing.md
translated_at: 2026-06-21
---
# F# 测试

> 此文件扩展了 [common/testing.md](../common/testing.md) 中的 F# 特有内容。

## 测试框架

- 优先使用 **xUnit** 与 **FsUnit.xUnit** 进行 F# 友好的断言
- 使用 **Unquote** 进行基于引用的断言，以获得清晰的失败消息
- 使用 **FsCheck.xUnit** 进行基于属性的测试
- 使用 **NSubstitute** 或函数桩来模拟依赖关系
- 在集成测试中需要实际基础设施时使用 **Testcontainers**

## 测试组织

- 在 `tests/` 下反映 `src/` 的目录结构
- 明确分离单元测试、集成测试和端到端测试的覆盖范围
- 根据行为而非实现细节来命名测试

```fsharp
open Xunit
open Swensen.Unquote

[<Fact>]
let ``当请求有效时，PlaceOrder 返回成功`` () =
    let request = { CustomerId = "cust-123"; Items = [ validItem ] }
    let result = OrderService.placeOrder request
    test <@ Result.isOk result @>

[<Fact>]
let ``当项目为空时，PlaceOrder 返回错误`` () =
    let request = { CustomerId = "cust-123"; Items = [] }
    let result = OrderService.placeOrder request
    test <@ Result.isError result @>
```

## 使用 FsCheck 进行基于属性的测试

```fsharp
open FsCheck.Xunit

[<Property>]
let ``订单总额不会为负`` (items: OrderItem list) =
    let total = Order.calculateTotal items
    total >= 0m
```

## ASP.NET Core 集成测试

- 使用 `WebApplicationFactory<TEntryPoint>` 覆盖 API 集成
- 通过 HTTP 测试身份验证、验证和序列化，而不是绕过中间件

## 覆盖率

- 以 80% 以上的行覆盖率为目标
- 重点覆盖领域逻辑、验证、身份验证和失败路径
- 在 CI 中运行 `dotnet test` 并启用覆盖率收集（如可用）
