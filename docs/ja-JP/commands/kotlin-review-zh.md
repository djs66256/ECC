---
description: 关于Kotlin惯用模式、空安全、协程安全、安全性的全面代码审查。调用kotlin-reviewer代理。
translated_from: kotlin-review.md
translated_at: 2026-06-21
---

# Kotlin代码审查

此命令调用**kotlin-reviewer**代理，执行针对Kotlin的全面代码审查。

## 此命令的工作方式

1. **识别Kotlin变更**: 通过`git diff`检测变更的`.kt`和`.kts`文件
2. **执行构建与静态分析**: 运行`./gradlew build`、`detekt`、`ktlintCheck`
3. **安全扫描**: 检查SQL注入、命令注入、硬编码密钥
4. **空安全审查**: 分析`!!`的使用、平台类型处理、不安全类型转换
5. **协程审查**: 检查结构化并发、调度器使用、取消机制
6. **生成报告**: 按严重程度对问题分类

## 使用时机

在以下情况下使用`/kotlin-review`:
- 编写或修改Kotlin代码后
- 在提交Kotlin变更之前
- 审查包含Kotlin代码的拉取请求时
- 接入新的Kotlin代码库时
- 学习惯用Kotlin模式时

## 审查类别

### CRITICAL（必须修复）
- SQL/命令注入漏洞
- 无正当理由的强制解包`!!`
- 平台类型的空安全违规
- GlobalScope的使用（违反结构化并发）
- 硬编码的凭据
- 不安全反序列化

### HIGH（应当修复）
- 可变状态而不可变即可的情况
- 协程上下文中的阻塞调用
- 长循环中缺少取消检查
- 对密封类型（sealed class）的非穷尽`when`
- 过大的函数（超过50行）
- 过深的嵌套（超过4层）

### MEDIUM（应考虑）
- 非惯用Kotlin（Java风格的模式）
- 缺少尾随逗号（trailing comma）
- 作用域函数（scope function）的误用或嵌套
- 在大型集合链中缺少sequence
- 冗余的显式类型

## 执行的自动检查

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
User: /kotlin-review

Agent:
# Kotlin代码审查报告

## 审查目标文件
- src/main/kotlin/com/example/service/UserService.kt（变更）
- src/main/kotlin/com/example/routes/UserRoutes.kt（变更）

## 静态分析结果
✓ 构建: 成功
✓ detekt: 无问题
WARNING: ktlint: 格式警告2条

## 检测到的问题

[CRITICAL] 强制解包空安全
File: src/main/kotlin/com/example/service/UserService.kt:28
Issue: 对可空的仓库结果使用了!!
```kotlin
val user = repository.findById(id)!!  // NPE风险
```
Fix: 使用安全调用和错误处理
```kotlin
val user = repository.findById(id)
    ?: throw UserNotFoundException("User $id not found")
```

[HIGH] GlobalScope的使用
File: src/main/kotlin/com/example/routes/UserRoutes.kt:45
Issue: GlobalScope的使用破坏了结构化并发
```kotlin
GlobalScope.launch {
    notificationService.sendWelcome(user)
}
```
Fix: 使用调用方的协程作用域
```kotlin
launch {
    notificationService.sendWelcome(user)
}
```

## 摘要
- CRITICAL: 1
- HIGH: 1
- MEDIUM: 0

建议: FAIL: 在CRITICAL问题修复之前阻止合并
````

## 批准标准

| 状态 | 条件 |
|-----------|------|
| PASS: 批准 | 没有CRITICAL或HIGH的问题 |
| WARNING: 警告 | 仅有MEDIUM的问题（谨慎合并） |
| FAIL: 阻止 | 检测到CRITICAL或HIGH的问题 |

## 与其他命令的集成

- 首先使用`/kotlin-test`确认测试通过
- 如果发生构建错误，使用`/kotlin-build`
- 在提交前使用`/kotlin-review`
- 对于非Kotlin特定问题，使用`/code-review`

## 相关

- 代理: `agents/kotlin-reviewer.md`
- 技能: `skills/kotlin-patterns/`、`skills/kotlin-testing/`
