---
description: "扩展通用规则的 Kotlin 编码风格"
globs: ["**/*.kt", "**/*.kts", "**/build.gradle.kts"]
alwaysApply: false
translated_from: kotlin-coding-style.md
translated_at: 2026-06-21
---
# Kotlin 编码风格 (Kotlin Coding Style)

> 本文档使用 Kotlin 专属内容扩展通用编码风格规则。

## 格式化

- 通过 **ktfmt** 或 **ktlint** 自动格式化（在 `kotlin-hooks.md` 中配置）
- 多行声明中使用尾随逗号

## 不可变性

全局不可变性要求在通用编码风格规则中强制执行。
针对 Kotlin 的具体要求：

- 优先使用 `val` 而非 `var`
- 使用不可变集合类型（`List`、`Map`、`Set`）
- 使用 `data class` 配合 `copy()` 实现不可变更新

## 空安全

- 避免使用 `!!` —— 优先使用 `?.`、`?:`、`require` 或 `checkNotNull`
- 在 Java 互操作边界处显式处理平台类型

## 表达式体

单表达式函数优先使用表达式体：

```kotlin
fun isAdult(age: Int): Boolean = age >= 18
```

## 参考

有关全面的 Kotlin 惯用法和模式，请参阅技能：`kotlin-patterns`
