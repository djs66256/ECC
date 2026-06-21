---
name: feature-development
description: 功能开发（feature-development）工作流命令脚手架，适用于 everything-claude-code。
allowed_tools: ["Bash", "Read", "Write", "Grep", "Glob"]
translated_from: feature-development.md
translated_at: 2026-06-21
---

# /feature-development

在处理 `everything-claude-code` 中的 **功能开发（feature-development）** 时使用此工作流。

## 目标

标准功能实现工作流

## 常见文件

- `manifests/*`
- `schemas/*`
- `**/*.test.*`
- `**/api/**`

## 建议执行顺序

1. 在编辑前了解当前状态和失败模式。
2. 做出满足工作流目标的最小且连贯的变更。
3. 运行与被修改文件最相关的验证检查。
4. 总结变更内容以及仍需审查的部分。

## 典型的提交信号

- 添加功能实现
- 为功能添加测试
- 更新文档

## 备注

- 将此视为一个脚手架，而不是硬编码的脚本。
- 如果工作流发生实质性变化，请更新该命令。