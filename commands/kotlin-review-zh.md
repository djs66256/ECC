---
description: 对 Kotlin 代码进行全面的审查，涵盖惯用模式、空安全、协程安全和安全性。调用 kotlin-reviewer 智能体。
translated_from: kotlin-review.md
translated_at: 2026-06-21
---

# Kotlin 代码审查 (Kotlin Code Review)

该命令调用 **kotlin-reviewer** 智能体，对 Kotlin 代码进行全面的专项审查。

## 功能说明

1. **识别 Kotlin 变更**：通过 `git diff` 查找修改的 `.kt` 和 `.kts` 文件
2. **运行构建与静态分析**：执行 `./gradlew build`、`detekt`、`ktlintCheck`
3. **安全扫描**：检查 SQL 注入、命令注入、硬编码密钥
4. **空安全审查**：分析 `!!` 的使用、平台类型处理、不安全的类型转换
5. **协程审查**：检查结构化并发、调度器使用、取消机制
6. **生成报告**：按严重程度对问题进行分类

## 使用时机

在以下情况下使用 `/kotlin-review`：
- 在编写或修改 Kotlin 代码之后
- 在提交 Kotlin 变更之前
- 审查包含 Kotlin 代码的拉取请求 (Pull Request) 时
- 接手一个新的 Kotlin 代码库时
- 学习地道的 Kotlin 编程模式时

## 审查分类

### 严重（必须修复）
- SQL/命令注入漏洞
- 未经充分理由强行非空断言 `!!`
- 平台类型空安全违规
- 使用 GlobalScope（违反结构化并发）
- 硬编码凭据
- 不安全的反序列化

### 高优（建议修复）
- 可变状态，但使用不可变状态即可满足需求
- 在协程上下文中进行阻塞调用
- 长循环中缺少取消检查
- 密封类型上的 `when` 未穷举
- 大型函数（超过 50 行）
- 深度嵌套（超过 4 层）

### 中等（可考虑）
- 非惯用 Kotlin 写法（沿用 Java 风格模式）
- 缺少尾随逗号
- 作用域函数误用或嵌套
- 大型集合链缺少序列 (Sequence) 优化
- 冗余的显式类型声明

## 自动执行的检查

```bash
# 构建检查
./gradlew build

# 静态分析
./gradlew detekt

# 格式检查
./gradlew ktlintCheck

# 测试
./gradlew test
```

## 使用示例

````text
用户：/kotlin-review

智能体：
# Kotlin 代码审查报告

## 审查的文件
- src/main/kotlin/com/example/service/UserService.kt（已修改）
- src/main/kotlin/com/example/routes/UserRoutes.kt（已修改）

## 静态分析结果
✓ 构建：成功
✓ detekt：无问题
WARNING: ktlint：2 个格式警告

## 发现的问题

[严重] 强制非空断言违反空安全
文件：src/main/kotlin/com/example/service/UserService.kt:28
问题：对可空的 repository 结果使用了 !!
```kotlin
val user = repository.findById(id)!!  // NPE 风险
```
修复：使用安全调用并配合错误处理
```kotlin
val user = repository.findById(id)
    ?: throw UserNotFoundException("User $id not found")
```

[高优] 使用了 GlobalScope
文件：src/main/kotlin/com/example/routes/UserRoutes.kt:45
问题：使用 GlobalScope 破坏了结构化并发
```kotlin
GlobalScope.launch {
    notificationService.sendWelcome(user)
}
```
修复：使用调用方的协程作用域
```kotlin
launch {
    notificationService.sendWelcome(user)
}
```

## 总结
- 严重：1
- 高优：1
- 中等：0

建议：不通过 (FAIL)：修复严重问题前阻止合并
````

## 审批标准

| 状态 | 条件 |
|--------|-----------|
| PASS: 批准 | 无严重或高优问题 |
| WARNING: 警告 | 仅存在中等问题（谨慎合并） |
| FAIL: 阻止 | 发现严重或高优问题 |

## 与其他命令的集成

- 先使用 `/kotlin-test` 确保测试通过
- 如果出现构建错误，使用 `/kotlin-build`
- 提交前使用 `/kotlin-review`
- 对于非 Kotlin 相关的问题，使用 `/code-review`

## 相关资源

- 智能体：`agents/kotlin-reviewer.md`
- Skill 技能：`skills/kotlin-patterns/`、`skills/kotlin-testing/`
