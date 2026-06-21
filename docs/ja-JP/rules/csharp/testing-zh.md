---
paths:
  - "**/*.cs"
  - "**/*.csx"
  - "**/*.csproj"
translated_from: testing.md
translated_at: 2026-06-21
---
# C# 测试

> 此文件使用 C# 特定内容扩展了 [common/testing.md](../common/testing.md)。

## 测试框架

- 单元测试和集成测试优先选择 **xUnit**
- 使用 **FluentAssertions** 编写可读性强的断言
- 使用 **Moq** 或 **NSubstitute** 模拟依赖关系
- 集成测试需要实际基础设施时使用 **Testcontainers**

## 测试组织

- 在 `tests/` 下反映 `src/` 结构
- 明确分离单元测试、集成测试和端到端覆盖
- 按行为而非实现细节为测试命名

```csharp
public sealed class OrderServiceTests
{
    [Fact]
    public async Task FindByIdAsync_ReturnsOrder_WhenOrderExists()
    {
        // Arrange
        // Act
        // Assert
    }
}
```

## ASP.NET Core 集成测试

- 使用 `WebApplicationFactory<TEntryPoint>` 实现 API 集成覆盖
- 通过 HTTP 测试身份验证、验证和序列化，而不是绕过中间件

## 覆盖率

- 目标行覆盖率 80% 以上
- 将覆盖率集中在领域逻辑、验证、身份验证和失败路径
- 在 CI 中运行 `dotnet test`，并在可用时启用覆盖率收集
