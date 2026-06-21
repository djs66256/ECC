---
description: 强制执行 Kotlin 的 TDD 工作流。先编写 Kotest 测试，然后实现代码。使用 Kover 验证 80% 以上的覆盖率。
translated_from: kotlin-test.md
translated_at: 2026-06-21
---

# Kotlin TDD 命令

该命令强制使用 Kotest、MockK 和 Kover 对 Kotlin 代码进行测试驱动开发。

## 命令工作原理

1. **定义类型/接口**：先搭建函数签名骨架
2. **编写 Kotest 测试**：创建全面的测试规范（RED）
3. **执行测试**：验证测试因正确的原因失败
4. **实现代码**：编写使测试通过的最小代码（GREEN）
5. **重构**：在保持测试通过的前提下改进代码
6. **检查覆盖率**：使用 Kover 确保 80% 以上覆盖率

## 使用时机

使用 `/kotlin-test`：
- 实现新的 Kotlin 函数或类时
- 为现有 Kotlin 代码添加测试覆盖率时
- 修复 Bug 时（先编写会失败的测试）
- 构建关键业务逻辑时
- 学习 Kotlin 中的 TDD 工作流时

## TDD 周期

```
RED     -> 编写会失败的 Kotest 测试
GREEN   -> 实现使测试通过的最小代码
REFACTOR -> 改进代码，测试保持通过
REPEAT  -> 进入下一个测试用例
```

## 会话示例

````text
User: /kotlin-test 我需要一个验证用户注册请求的函数

Agent:
# TDD 会话：注册验证器

## 步骤 1：接口定义

```kotlin
// validator/RegistrationValidator.kt
package com.example.validator

data class RegistrationRequest(
    val name: String,
    val email: String,
    val password: String,
)

sealed class ValidationResult {
    data object Valid : ValidationResult()
    data class Invalid(val errors: List<String>) : ValidationResult()
}

fun validateRegistration(request: RegistrationRequest): ValidationResult {
    TODO("not implemented")
}
```

## 步骤 2：编写 Kotest 测试（RED）

```kotlin
// validator/RegistrationValidatorTest.kt
package com.example.validator

import io.kotest.core.spec.style.FunSpec
import io.kotest.matchers.shouldBe
import io.kotest.matchers.types.shouldBeInstanceOf

class RegistrationValidatorTest : FunSpec({
    test("valid registration returns Valid") {
        val request = RegistrationRequest(
            name = "Alice",
            email = "alice@example.com",
            password = "SecureP@ss1",
        )

        val result = validateRegistration(request)

        result.shouldBeInstanceOf<ValidationResult.Valid>()
    }

    test("blank name returns Invalid") {
        val request = RegistrationRequest(
            name = "",
            email = "alice@example.com",
            password = "SecureP@ss1",
        )

        val result = validateRegistration(request)

        val invalid = result.shouldBeInstanceOf<ValidationResult.Invalid>()
        invalid.errors shouldBe listOf("Name is required")
    }

    test("invalid email returns Invalid") {
        val request = RegistrationRequest(
            name = "Alice",
            email = "not-an-email",
            password = "SecureP@ss1",
        )

        val result = validateRegistration(request)

        val invalid = result.shouldBeInstanceOf<ValidationResult.Invalid>()
        invalid.errors shouldBe listOf("Invalid email format")
    }

    test("short password returns Invalid") {
        val request = RegistrationRequest(
            name = "Alice",
            email = "alice@example.com",
            password = "short",
        )

        val result = validateRegistration(request)

        val invalid = result.shouldBeInstanceOf<ValidationResult.Invalid>()
        invalid.errors shouldBe listOf("Password must be at least 8 characters")
    }

    test("multiple errors returns all errors") {
        val request = RegistrationRequest(
            name = "",
            email = "bad",
            password = "short",
        )

        val result = validateRegistration(request)

        val invalid = result.shouldBeInstanceOf<ValidationResult.Invalid>()
        invalid.errors.size shouldBe 3
    }
})
```

## 步骤 3：执行测试 - 确认失败

```bash
$ ./gradlew test

RegistrationValidatorTest > valid registration returns Valid FAILED
  kotlin.NotImplementedError: An operation is not implemented

FAILED (5 tests, 0 passed, 5 failed)
```

✓ 测试按预期失败（NotImplementedError）。

## 步骤 4：实现最小代码（GREEN）

```kotlin
// validator/RegistrationValidator.kt
package com.example.validator

private val EMAIL_REGEX = Regex("^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$")
private const val MIN_PASSWORD_LENGTH = 8

fun validateRegistration(request: RegistrationRequest): ValidationResult {
    val errors = buildList {
        if (request.name.isBlank()) add("Name is required")
        if (!EMAIL_REGEX.matches(request.email)) add("Invalid email format")
        if (request.password.length < MIN_PASSWORD_LENGTH) add("Password must be at least $MIN_PASSWORD_LENGTH characters")
    }

    return if (errors.isEmpty()) ValidationResult.Valid
    else ValidationResult.Invalid(errors)
}
```

## 步骤 5：执行测试 - 确认通过

```bash
$ ./gradlew test

RegistrationValidatorTest > valid registration returns Valid PASSED
RegistrationValidatorTest > blank name returns Invalid PASSED
RegistrationValidatorTest > invalid email returns Invalid PASSED
RegistrationValidatorTest > short password returns Invalid PASSED
RegistrationValidatorTest > multiple errors returns all errors PASSED

PASSED (5 tests, 5 passed, 0 failed)
```

✓ 全部测试通过！

## 步骤 6：检查覆盖率

```bash
$ ./gradlew koverHtmlReport

Coverage: 100.0% of statements
```

✓ 覆盖率：100%

## TDD 完成！
````

## 测试模式

### StringSpec（最简单）

```kotlin
class CalculatorTest : StringSpec({
    "add two positive numbers" {
        Calculator.add(2, 3) shouldBe 5
    }
})
```

### BehaviorSpec（BDD）

```kotlin
class OrderServiceTest : BehaviorSpec({
    Given("a valid order") {
        When("placed") {
            Then("should be confirmed") { /* ... */ }
        }
    }
})
```

### 数据驱动测试

```kotlin
class ParserTest : FunSpec({
    context("valid inputs") {
        withData("2026-01-15", "2026-12-31", "2000-01-01") { input ->
            parseDate(input).shouldNotBeNull()
        }
    }
})
```

### 协程测试

```kotlin
class AsyncServiceTest : FunSpec({
    test("concurrent fetch completes") {
        runTest {
            val result = service.fetchAll()
            result.shouldNotBeEmpty()
        }
    }
})
```

## 覆盖命令

```bash
# 带覆盖率的测试执行
./gradlew koverHtmlReport

# 验证覆盖率阈值
./gradlew koverVerify

# CI 用 XML 报告
./gradlew koverXmlReport

# 打开 HTML 报告
open build/reports/kover/html/index.html

# 运行特定测试类
./gradlew test --tests "com.example.UserServiceTest"

# 详细输出执行
./gradlew test --info
```

## 覆盖目标

| 代码类型 | 目标 |
|-------------|------|
| 关键业务逻辑 | 100% |
| 公开 API | 90% 以上 |
| 一般代码 | 80% 以上 |
| 生成代码 | 排除 |

## TDD 最佳实践

**应该做的：**
- 先编写测试，再编写实现
- 每次变更后运行测试
- 使用 Kotest 匹配器编写表达力强的断言
- 对挂起函数使用 MockK 的 `coEvery`/`coVerify`
- 测试行为而非实现细节
- 包含边界情况（空值、null、最大值）

**不应该做的：**
- 在编写测试之前编写实现
- 跳过 RED 阶段
- 直接测试私有函数
- 在协程测试中使用 `Thread.sleep()`
- 忽视不稳定的测试

## 相关命令

- `/kotlin-build` — 修复构建错误
- `/kotlin-review` — 实现后审查代码
- `verification-loop` 技能 — 执行完整的验证循环

## 相关内容

- 技能：`skills/kotlin-testing/`
- 技能：`skills/tdd-workflow/`
