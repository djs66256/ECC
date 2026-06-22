---
paths:
  - "**/*.cs"
  - "**/*.csx"
  - "**/*.csproj"
translated_from: testing.md
translated_at: 2026-06-22
---
# C# 测试

> 本文扩展了 [common/testing.md](../common/testing.md) 中与 C# 相关的内容。

## 测试框架

- 单元测试和集成测试推荐使用 **xUnit**
- 使用 **FluentAssertions** 编写可读性强的断言
- 使用 **Moq** 或 **NSubstitute** 模拟依赖
- 当集成测试需要真实基础设施时，使用 **Testcontainers**

## 测试组织

- 在 `tests/` 下镜像 `src/` 的目录结构
- 清晰区分单元测试、集成测试和端到端测试
- 根据行为命名测试，而非根据实现细节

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

- 使用 `WebApplicationFactory<TEntryPoint>` 进行 API 集成覆盖
- 通过 HTTP 测试认证、验证和序列化，而非绕过中间件

## 覆盖率

- 目标：80% 以上的行覆盖率
- 将覆盖重点放在领域逻辑、验证、认证和失败路径上
- 在 CI 中运行 `dotnet test`，并在可用时启用覆盖率收集
