---
paths:
  - "**/*.kt"
  - "**/*.kts"
  - "**/build.gradle.kts"
translated_from: hooks.md
translated_at: 2026-06-21
---
# Kotlin 钩子

> 此文件使用 Kotlin 特定的内容扩展了 [common/hooks.md](../common/hooks.md)。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置:

- **ktfmt/ktlint**: 编辑后自动格式化 `.kt` 和 `.kts` 文件
- **detekt**: 编辑 Kotlin 文件后执行静态分析
- **./gradlew build**: 变更后验证编译
