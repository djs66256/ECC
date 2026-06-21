---
paths:
  - "**/*.fs"
  - "**/*.fsx"
translated_from: coding-style.md
translated_at: 2026-06-21
---
# F# 编码风格 (F# Coding Style)

> 本文件是对 [common/coding-style.md](../common/coding-style.md) 的扩展，补充 F# 特有内容。

## 标准 (Standards)

- 遵循标准 F# 约定，利用类型系统确保正确性
- 默认优先采用不可变性（immutability），仅在性能需要时使用 `mutable`
- 保持模块聚焦且内聚

## 类型与模型 (Types and Models)

- 优先使用判别联合（discriminated unions）而非类层次结构进行领域建模
- 对含命名字段的数据使用记录（records）类型
- 对基本类型的类型安全包装使用单用例联合（single-case unions）
- 除非需要互操作或可变状态，否则避免使用类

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

- 记录类型默认不可变，使用 `with` 表达式进行更新
- 优先使用 `list`、`map`、`set` 而非可变集合
- 在领域逻辑中避免使用 `ref` 单元和可变字段

```fsharp
let rename (profile: UserProfile) newName =
    { profile with Name = newName }
```

## 函数风格 (Function Style)

- 优先使用小而可组合的函数，而非大型方法
- 使用管道运算符 `|>` 构建易读的数据管道
- 优先使用模式匹配而非 if/else 链
- 使用 `Option` 代替 null，对可能失败的操作使用 `Result`

```fsharp
let processOrder order =
    order
    |> validateItems
    |> Result.bind calculateTotal
    |> Result.map applyDiscount
    |> Result.mapError OrderError
```

## 异步与错误处理 (Async and Error Handling)

- 与 .NET 异步 API 互操作时使用 `task { }`
- F# 原生异步工作流使用 `async { }`
- 通过公共异步 API 传播 `CancellationToken`
- 对预期内的错误优先使用 `Result` 与 Railway 导向编程（Railway-oriented programming），而非异常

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
- 优先使用有意义的空格，避免不必要的括号
- 删除未使用的 `open` 声明

### open 声明的顺序 (Open Declaration Order)

`open` 语句按空行分隔为 4 个区域，每个区域内按字典序排列：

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
