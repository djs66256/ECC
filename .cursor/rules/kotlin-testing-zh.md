---
description: "Kotlin 测试——扩展通用规则"
globs: ["**/*.kt", "**/*.kts", "**/build.gradle.kts"]
alwaysApply: false
translated_from: kotlin-testing.md
translated_at: 2026-06-21
---
# Kotlin 测试 (Kotlin Testing)

> 本文使用 Kotlin 特有的内容对通用测试规则进行扩展。

## 框架 (Framework)

使用 **Kotest** 及其规范风格（字符串规范 `StringSpec`、函数规范 `FunSpec`、行为规范 `BehaviorSpec`），并使用 **MockK** 进行模拟。

## 协程测试 (Coroutine Testing)

使用 `kotlinx-coroutines-test` 中的 `runTest`：

```kotlin
test("async operation completes") {
    runTest {
        val result = service.fetchData()
        result.shouldNotBeEmpty()
    }
}
```

## 覆盖率 (Coverage)

使用 **Kover** 进行覆盖率报告：

```bash
./gradlew koverHtmlReport
./gradlew koverVerify
```

## 参考 (Reference)

详见技能文件：`kotlin-testing`，其中包含详细的 Kotest 模式、MockK 用法以及基于属性的测试。
