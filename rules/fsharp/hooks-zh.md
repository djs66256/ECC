---
paths:
  - "**/*.fs"
  - "**/*.fsx"
  - "**/*.fsproj"
  - "**/*.sln"
  - "**/*.slnx"
  - "**/Directory.Build.props"
  - "**/Directory.Build.targets"
translated_from: hooks.md
translated_at: 2026-06-22
---
# F# 钩子

> 本文档以 F# 特定内容扩展了 [common/hooks.md](../common/hooks.md)。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **fantomas**：自动格式化已编辑的 F# 文件
- **dotnet build**：验证解决方案或项目在编辑后仍能编译
- **dotnet test --no-build**：在行为更改后重新运行最近的相关测试项目

## Stop 钩子

- 在结束包含大量 F# 更改的会话前，运行一次最终的 `dotnet build`
- 对已修改的 `appsettings*.json` 文件发出警告，以防止密钥被提交
