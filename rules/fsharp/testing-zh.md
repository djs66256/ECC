---
paths:
  - "**/*.fs"
  - "**/*.fsx"
  - "**/*.fsproj"
translated_from: testing.md
translated_at: 2026-06-22
---

# F# 测试

> 本文件在[通用测试指南 (common/testing)](../common/testing.md)的基础上补充了 F# 专属内容。

## 测试框架

- 推荐使用 **xUnit** 搭配 **FsUnit.xUnit** 实现 F# 友好的断言
- 使用 **Unquote** 进行基于引用的断言，失败信息清晰明确
- 使用 **FsCheck.xUnit** 进行基于属性的测试
- 使用 **NSubstitute** 或函数桩来模拟依赖项
- 集成测试需要真实基础设施时使用 **Testcontainers**

## 测试组织

- 在 `tests/` 目录下镜像 `src/` 的结构
- 明确区分单元测试、集成测试和端到端测试
- 按行为命名测试，而非按实现细节

```fsharp
open Xunit
open Swensen.Unquote

[<Fact>]
let ``PlaceOrder returns success when request is valid`` () =
    let request = { CustomerId = "cust-123"; Items = [ validItem ] }
    let result = OrderService.placeOrder request
    test <@ Result.isOk result @>

[<Fact>]
let ``PlaceOrder returns error when items are empty`` () =
    let request = { CustomerId = "cust-123"; Items = [] }
    let result = OrderService.placeOrder request
    test <@ Result.isError result @>
```

## 基于 FsCheck 的属性测试 (Property-Based Testing)

```fsharp
open FsCheck.Xunit

[<Property>]
let ``order total is never negative`` (items: OrderItem list) =
    let total = Order.calculateTotal items
    total >= 0m
```

## ASP.NET Core 集成测试

- 使用 `WebApplicationFactory<TEntryPoint>` 进行 API 集成覆盖测试
- 通过 HTTP 测试认证、验证和序列化，而非绕过中间件

## 覆盖率

- 目标行覆盖率达到 80% 以上
- 重点覆盖领域逻辑、验证、认证和失败路径
- 在 CI 中运行 `dotnet test` 并启用覆盖率收集（支持的情况下）
