---
paths:
  - "**/*.fs"
  - "**/*.fsx"
  - "**/*.fsproj"
  - "**/appsettings*.json"
translated_from: security.md
translated_at: 2026-06-22
---

# F# 安全 (F# Security)

> 本文件以 F# 特有内容扩展 [common/security.md](../common/security.md)。

## 密钥管理 (Secret Management)

- 绝不在源代码中硬编码 API 密钥、令牌或连接字符串
- 使用环境变量、本地开发的用户机密 (user secrets) 以及生产环境的密钥管理器
- 确保 `appsettings.*.json` 不包含真实凭据

```fsharp
// BAD
let apiKey = "sk-live-123"

// GOOD
let apiKey =
    configuration["OpenAI:ApiKey"]
    |> Option.ofObj
    |> Option.defaultWith (fun () -> failwith "OpenAI:ApiKey is not configured.")
```

## SQL 注入防范 (SQL Injection Prevention)

- 始终使用 ADO.NET、Dapper 或 EF Core 的参数化查询
- 绝不将用户输入拼接到 SQL 字符串中
- 在动态查询组合前验证排序字段和过滤运算符

```fsharp
let findByCustomer (connection: IDbConnection) customerId =
    task {
        let sql = "SELECT * FROM Orders WHERE CustomerId = @customerId"
        return! connection.QueryAsync<Order>(sql, {| customerId = customerId |})
    }
```

## 输入验证 (Input Validation)

- 在应用边界使用类型验证输入
- 使用单用例可区分联合 (single-case discriminated unions) 表示已验证的值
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

## 身份验证与授权 (Authentication and Authorization)

- 优先使用框架的身份验证处理器，而非自定义令牌解析
- 在端点或处理程序边界强制执行授权策略
- 绝不记录原始令牌、密码或个人身份信息 (PII)

## 错误处理 (Error Handling)

- 返回安全的客户端可见消息
- 在服务端使用结构化上下文记录详细的异常信息
- 不在 API 响应中暴露堆栈跟踪、SQL 文本或文件系统路径

## 参考 (References)

参见技能 `security-review` 以获取更广泛的应用安全审查清单。
