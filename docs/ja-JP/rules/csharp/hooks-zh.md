---
paths:
  - "**/*.cs"
  - "**/*.csx"
  - "**/*.csproj"
  - "**/*.sln"
  - "**/Directory.Build.props"
  - "**/Directory.Build.targets"
translated_from: hooks.md
translated_at: 2026-06-21
---
# C# 钩子

> 此文件使用 C# 特有的内容扩展了 [common/hooks.md](../common/hooks.md)。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **dotnet format**：自动格式化编辑过的 C# 文件，并应用分析器的修复
- **dotnet build**：确认编辑后解决方案或项目仍可编译
- **dotnet test --no-build**：在行为变更后重新运行最近的相关测试项目

## 停止钩子

- 在结束包含大量 C# 变更的会话前，运行最终的 `dotnet build`
- 对修改过的 `appsettings*.json` 文件发出警告，防止机密被提交
