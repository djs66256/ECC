---
description: "涵盖 Kotlin 专用内容的扩展钩子规则"
globs: ["**/*.kt", "**/*.kts", "**/build.gradle.kts"]
alwaysApply: false
translated_from: kotlin-hooks.md
translated_at: 2026-06-21
---

# Kotlin 钩子

> 此文件在通用钩子规则的基础上扩展了 Kotlin 专用内容。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **ktfmt/ktlint**：编辑后自动格式化 `.kt` 和 `.kts` 文件
- **detekt**：编辑 Kotlin 文件后运行静态分析
- **./gradlew build**：变更后验证编译
