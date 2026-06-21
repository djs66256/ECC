---
paths:
  - "**/*.cs"
  - "**/*.csx"
  - "**/*.csproj"
  - "**/appsettings*.json"
translated_from: security.md
translated_at: 2026-06-21
---
# C# 安全性

> 本文是对 [common/security.md](../common/security.md) 的扩展，补充了 C# 特有的内容。

## 密钥管理

- 绝不要将 API 密钥、令牌、连接字符串硬编码到源代码中
- 本地开发使用环境变量和用户机密，生产环境使用密钥管理器
- 不要将真实凭据包含在 `appsettings.*.json` 中

```csharp
// 错误做法
const string ApiKey = "sk-live-123";

// 正确做法
var apiKey = builder.Configuration["OpenAI:ApiKey"]
    ?? throw new InvalidOperationException("OpenAI:ApiKey is not configured.");
```

## SQL 注入防护

- 在 ADO.NET、Dapper、EF Core 中始终使用参数化查询
- 绝不要将用户输入拼接到 SQL 字符串中
- 在使用动态查询构造之前，验证排序字段和过滤运算符

```csharp
const string sql = "SELECT * FROM Orders WHERE CustomerId = @customerId";
await connection.QueryAsync<Order>(sql, new { customerId });
```

## 输入验证

- 在应用程序边界验证 DTO
- 使用数据注解 (Data Annotations)、FluentValidation 或显式守卫子句
- 在执行业务逻辑之前拒绝无效的模型状态

## 认证与授权

- 优先使用框架的认证处理器，而不是自定义令牌解析
- 在端点或处理器边界应用授权策略
- 绝不要将原始令牌、密码、个人身份信息 (PII) 记录到日志中

## 错误处理

- 向客户端返回安全的消息
- 在服务器端记录详细的异常信息及结构化上下文
- 不要在 API 响应中暴露堆栈跟踪、SQL 文本、文件系统路径

## 参考

有关更全面的应用程序安全审查清单，请参阅技能: `security-review`。
