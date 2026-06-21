---
paths:
  - "**/*.java"
  - "**/pom.xml"
  - "**/build.gradle"
  - "**/build.gradle.kts"
translated_from: hooks.md
translated_at: 2026-06-21
---

# Java 钩子

> 此文件通过 Java 特定内容扩展了 [common/hooks.md](../common/hooks.md)。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **google-java-format**: 编辑后自动格式化 `.java` 文件
- **checkstyle**: Java 文件编辑后执行样式检查
- **./mvnw compile** 或 **./gradlew compileJava**: 修改后验证编译
