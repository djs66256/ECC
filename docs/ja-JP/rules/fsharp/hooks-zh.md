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
translated_at: 2026-06-21
---

# F# 钩子 (Hooks)

> 此文件扩展自 [common/hooks.md](../common/hooks.md)，包含 F# 特有内容。

## PostToolUse 钩子 (PostToolUse Hooks)

在 `~/.claude/settings.json` 中配置：

- **fantomas**：自动格式化已编辑的 F# 文件
- **dotnet build**：确保编辑后解决方案或项目仍能编译
- **dotnet test --no-build**：在行为变更后重新运行最近的相关测试项目

## Stop 钩子 (Stop Hooks)

- 在结束涉及大量 F# 变更的会话之前，执行最终的 `dotnet build`
- 对已修改的 `appsettings*.json` 文件发出警告，防止密钥被提交
