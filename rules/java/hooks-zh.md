---
paths:
  - "**/*.java"
  - "**/pom.xml"
  - "**/build.gradle"
  - "**/build.gradle.kts"
translated_from: hooks.md
translated_at: 2026-06-22
---
# Java 钩子

> 本文件在[通用钩子文档](../common/hooks.md)基础上扩展了 Java 专属内容。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **google-java-format**：编辑后自动格式化 `.java` 文件
- **checkstyle**：编辑 Java 文件后运行风格检查
- **./mvnw compile** 或 **./gradlew compileJava**：变更后验证编译是否通过
