---
name: add-language-rules
description: 在 everything-claude-code 中为 add-language-rules 工作流提供的命令脚手架。
allowed_tools: ["Bash", "Read", "Write", "Grep", "Glob"]
translated_from: add-language-rules.md
translated_at: 2026-06-21
---

# /add-language-rules

在 `everything-claude-code` 中处理 **add-language-rules** 相关工作时使用此工作流。

## 目标

向规则系统添加一门新的编程语言，涵盖编码风格、钩子、模式、安全以及测试指南。

## 常见文件

- `rules/{language}/coding-style.md`
- `rules/{language}/hooks.md`
- `rules/{language}/patterns.md`
- `rules/{language}/security.md`
- `rules/{language}/testing.md`

## 建议执行顺序

1. 在开始编辑之前，先了解当前状态和失败模式。
2. 做出满足工作流目标的最小一致性变更。
3. 针对所涉及的文件运行最相关的验证。
4. 总结变更内容以及仍需审查的部分。

## 典型提交信号

- 在 `rules/{language}/` 下创建新目录
- 添加 `coding-style.md`、`hooks.md`、`patterns.md`、`security.md` 和 `testing.md` 文件，内容针对特定语言
- 可选：引用或链接到相关技能

## 备注

- 将其视为脚手架，而非硬编码脚本。
- 如果工作流发生重大变化，请更新该命令。