---
paths:
  - "**/*.cs"
  - "**/*.csx"
  - "**/*.csproj"
  - "**/appsettings*.json"
translated_from: security.md
translated_at: 2026-06-22
---
# C# 安全

> 此文件以 C# 特有的内容扩展了 [common/security.md](../common/security.md)。

## 机密管理

- 绝不在源代码中硬编码 API 密钥、令牌或连接字符串
- 使用环境变量、本地开发的用户机密以及生产环境的机密管理器
- 确保 `appsettings.*.json` 不包含真实凭据

```csharp
// 错误做法
const string ApiKey = "sk-live-123";

// 正确做法
var apiKey = builder.Configuration["OpenAI:ApiKey"]
    ?? throw new InvalidOperationException("OpenAI:ApiKey is not configured.");
```

## SQL 注入防护

- 始终使用 ADO.NET、Dapper 或 EF Core 的参数化查询
- 绝不要将用户输入直接拼接到 SQL 字符串中
- 在使用动态查询组合前，验证排序字段和过滤运算符

```csharp
const string sql = "SELECT * FROM Orders WHERE CustomerId = @customerId";
await connection.QueryAsync<Order>(sql, new { customerId });
```

## 输入验证

- 在应用程序边界验证 DTO
- 使用数据注解 (Data Annotations)、FluentValidation 或显式守卫子句
- 在执行业务逻辑之前，拒绝无效的模型状态

## 认证与授权

- 优先使用框架的身份验证处理器 (Auth Handler)，而非自定义令牌解析
- 在端点或处理器边界强制实施授权策略
- 绝不在日志中记录原始令牌、密码或个人身份信息 (PII)

## 错误处理

- 返回安全的面向客户端的消息
- 在服务端使用结构化上下文记录详细的异常信息
- 不要在 API 响应中暴露堆栈跟踪、SQL 文本或文件系统路径

## 参考文档

参见 `security-review` 技能，了解更广泛的应用安全审查清单。
