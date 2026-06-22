---
paths:
  - "**/*.fs"
  - "**/*.fsx"
translated_from: patterns.md
translated_at: 2026-06-22
---

# F# 模式

> 此文件使用 F# 特定内容扩展了 [common/patterns.md](../common/patterns.md)。

## 用于错误处理的 Result 类型

对于预期内的失败，使用 `Result<'T, 'TError>` 配合面向铁路编程（railway-oriented programming），而非异常。

```fsharp
type OrderError =
    | InvalidCustomer of string
    | EmptyItems
    | ItemOutOfStock of sku: string

let validateOrder (request: CreateOrderRequest) : Result<ValidatedOrder, OrderError> =
    if String.IsNullOrWhiteSpace request.CustomerId then
        Error(InvalidCustomer "CustomerId is required")
    elif request.Items |> List.isEmpty then
        Error EmptyItems
    else
        Ok { CustomerId = request.CustomerId; Items = request.Items }
```

## 用于缺失值的 Option

优先使用 `Option<'T>` 而非 null。使用 `Option.map`、`Option.bind` 和 `Option.defaultValue` 进行转换。

```fsharp
let findUser (id: Guid) : User option =
    users |> Map.tryFind id

let getUserEmail userId =
    findUser userId
    |> Option.map (fun u -> u.Email)
    |> Option.defaultValue "unknown@example.com"
```

## 用于领域建模的可区分联合（Discriminated Union）

显式地对业务状态进行建模。编译器会强制进行穷举处理。

```fsharp
type PaymentState =
    | AwaitingPayment of amount: decimal
    | Paid of paidAt: DateTimeOffset * transactionId: string
    | Refunded of refundedAt: DateTimeOffset * reason: string
    | Failed of error: string

let describePayment = function
    | AwaitingPayment amount -> $"Awaiting payment of {amount:C}"
    | Paid (at, txn) -> $"Paid at {at} (txn: {txn})"
    | Refunded (at, reason) -> $"Refunded at {at}: {reason}"
    | Failed error -> $"Payment failed: {error}"
```

## 计算表达式（Computation Expression）

使用计算表达式简化可能失败的连续操作。

```fsharp
let placeOrder request =
    result {
        let! validated = validateOrder request
        let! inventory = checkInventory validated.Items
        let! order = createOrder validated inventory
        return order
    }
```

## 模块组织

- 将相关函数分组到模块中，而非类中
- 使用 `[<RequireQualifiedAccess>]` 防止名称冲突
- 保持模块小巧且专注于单一职责

```fsharp
[<RequireQualifiedAccess>]
module Order =
    let create customerId items = { Id = Guid.NewGuid(); CustomerId = customerId; Items = items; Status = Pending }
    let confirm order = { order with Status = Confirmed(DateTimeOffset.UtcNow) }
    let cancel reason order = { order with Status = Cancelled reason }
```

## 依赖注入（Dependency Injection）

- 将依赖项定义为函数参数或函数记录（record-of-functions）
- 谨慎使用接口，主要在与 .NET 库交互的边界处使用
- 优先使用偏函数应用（partial application）将依赖注入到管道中

```fsharp
type OrderDeps =
    { FindOrder: Guid -> Task<Order option>
      SaveOrder: Order -> Task<unit>
      SendNotification: Order -> Task<unit> }

let processOrder (deps: OrderDeps) orderId =
    task {
        match! deps.FindOrder orderId with
        | None -> return Error "Order not found"
        | Some order ->
            let confirmed = Order.confirm order
            do! deps.SaveOrder confirmed
            do! deps.SendNotification confirmed
            return Ok confirmed
    }
```
