---
paths:
  - "**/*.fs"
  - "**/*.fsx"
translated_from: coding-style.md
translated_at: 2026-06-22
---

# F# 编码风格 (F# Coding Style)

> 本文在 [common/coding-style.md](../common/coding-style.md) 的基础上增加了 F# 专属内容。

## 标准 (Standards)

- 遵循标准 F# 约定，利用类型系统确保正确性
- 默认优先使用不可变性（immutability）；仅在性能需要时使用 `mutable`
- 保持模块职责清晰、内聚

## 类型与模型 (Types and Models)

- 在领域建模中优先使用可区分联合（discriminated unions），而非类层次结构
- 对具有命名字段的数据使用记录（records）
- 对基本类型使用单用例联合（single-case unions）实现类型安全包装
- 除非互操作或可变状态需要，否则避免使用类（classes）

```fsharp
type EmailAddress = EmailAddress of string

type OrderStatus =
    | Pending
    | Confirmed of confirmedAt: DateTimeOffset
    | Shipped of trackingNumber: string
    | Cancelled of reason: string

type Order =
    { Id: Guid
      CustomerId: string
      Status: OrderStatus
      Items: OrderItem list }
```

## 不可变性 (Immutability)

- 记录（records）默认不可变；使用 `with` 表达式进行更新
- 优先使用 `list`、`map`、`set` 而非可变集合
- 在领域逻辑中避免使用 `ref` 单元格和可变字段

```fsharp
let rename (profile: UserProfile) newName =
    { profile with Name = newName }
```

## 函数风格 (Function Style)

- 优先使用小而可组合的函数，而非大型方法
- 使用管道运算符 `|>` 构建可读的数据处理管线
- 优先使用模式匹配（pattern matching）而非 if/else 链
- 使用 `Option` 替代 null；对可能失败的操作使用 `Result`

```fsharp
let processOrder order =
    order
    |> validateItems
    |> Result.bind calculateTotal
    |> Result.map applyDiscount
    |> Result.mapError OrderError
```

## 异步与错误处理 (Async and Error Handling)

- 使用 `task { }` 与 .NET 异步 API 互操作
- 使用 `async { }` 处理 F# 原生异步工作流
- 通过公共异步 API 传播 `CancellationToken`
- 对预期内的失败，优先使用 `Result` 和面向铁路的编程（railway-oriented programming），而非异常

```fsharp
let loadOrderAsync (orderId: Guid) (ct: CancellationToken) =
    task {
        let! order = repository.FindAsync(orderId, ct)
        return
            order
            |> Option.defaultWith (fun () ->
                failwith $"Order {orderId} was not found.")
    }
```

## 格式化 (Formatting)

- 使用 `fantomas` 进行自动格式化
- 优先使用有意义的空格；避免不必要的括号
- 移除未使用的 `open` 声明

### Open 声明顺序 (Open Declaration Order)

将 `open` 语句分为四个区域，每个区域之间用空行分隔，各区域内部按字典序排序：

1. `System.*`
2. `Microsoft.*`
3. 第三方命名空间
4. 第一方/项目命名空间

```fsharp
open System
open System.Collections.Generic
open System.Threading.Tasks

open Microsoft.AspNetCore.Http
open Microsoft.Extensions.Logging

open FsCheck.Xunit
open Swensen.Unquote

open MyApp.Domain
open MyApp.Infrastructure
```
