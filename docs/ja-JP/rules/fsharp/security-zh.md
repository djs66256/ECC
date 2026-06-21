---
paths:
  - "**/*.fs"
  - "**/*.fsx"
  - "**/*.fsproj"
  - "**/appsettings*.json"
translated_from: security.md
translated_at: 2026-06-21
---
# F# 安全性

> 此文件扩展自 [common/security.md](../common/security.md) 并补充了 F# 特定的内容。

## 密钥管理

- 请勿将 API 密钥、令牌、连接字符串硬编码到源代码中
- 本地开发使用环境变量和用户机密(User Secrets)，生产环境使用密钥管理器(Secret Manager)
- 不要将实际认证信息包含在 `appsettings.*.json` 中

```fsharp
// 错误做法
let apiKey = "sk-live-123"

// 正确做法
let apiKey =
    configuration["OpenAI:ApiKey"]
    |> Option.ofObj
    |> Option.defaultWith (fun () -> failwith "OpenAI:ApiKey is not configured.")
```

## SQL 注入防护

- 在 ADO.NET、Dapper 或 EF Core 中始终使用参数化查询
- 不要将用户输入拼接到 SQL 字符串中
- 在使用动态查询组合之前，验证排序字段和过滤运算符

```fsharp
let findByCustomer (connection: IDbConnection) customerId =
    task {
        let sql = "SELECT * FROM Orders WHERE CustomerId = @customerId"
        return! connection.QueryAsync<Order>(sql, {| customerId = customerId |})
    }
```

## 输入验证

- 使用类型在应用边界处验证输入
- 对已验证的值使用单例判别联合(Single-Case Discriminated Union)
- 在无效输入进入领域逻辑之前予以拒绝

```fsharp
type ValidatedEmail = private ValidatedEmail of string

module ValidatedEmail =
    let create (input: string) =
        if System.Text.RegularExpressions.Regex.IsMatch(input, @"^[^@]+@[^@]+\.[^@]+$") then
            Ok(ValidatedEmail input)
        else
            Error "Invalid email address"

    let value (ValidatedEmail v) = v
```

## 身份验证与授权

- 优先使用框架的身份验证处理器，而非自定义令牌解析
- 在端点或处理器边界强制实施授权策略
- 不要记录原始令牌、密码和 PII（个人身份信息）

## 错误处理

- 向客户端返回安全的消息
- 详细的异常在服务端与结构化上下文一同记录
- 不要在 API 响应中暴露堆栈跟踪、SQL 文本或文件系统路径

## 参考资料

更广泛的应用安全审查清单请参阅 `security-review` 技能。
