---
paths:
  - "**/*.kt"
  - "**/*.kts"
  - "**/build.gradle.kts"
translated_from: hooks.md
translated_at: 2026-06-22
---
# Kotlin 钩子

> 本文扩展了 [common/hooks.md](../common/hooks.md)，增加了 Kotlin 专属内容。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **ktfmt/ktlint**：编辑后自动格式化 `.kt` 和 `.kts` 文件
- **detekt**：编辑 Kotlin 文件后运行静态分析
- **./gradlew build**：变更后验证编译是否正确
