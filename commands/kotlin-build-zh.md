---
description: 以渐进方式修复 Kotlin/Gradle 构建错误、编译器警告和依赖问题。调用 kotlin-build-resolver agent，进行最小化、精准修复。
translated_from: kotlin-build.md
translated_at: 2026-06-21
---

# Kotlin 构建与修复 (Kotlin Build and Fix)

此命令调用 **kotlin-build-resolver** agent，以最小变更逐步修复 Kotlin 构建错误。

## 功能说明

1. **运行诊断**：执行 `./gradlew build`、`detekt`、`ktlintCheck`
2. **解析错误**：按文件分组并按严重性排序
3. **逐步修复**：一次修复一个错误
4. **验证每次修复**：每次更改后重新运行构建
5. **报告摘要**：显示已修复和剩余问题

## 何时使用

在以下情况下使用 `/kotlin-build`：
- `./gradlew build` 执行失败并报告错误
- Kotlin 编译器报告错误
- `./gradlew detekt` 报告违规
- Gradle 依赖解析失败
- 拉取变更后构建被破坏

## 运行的诊断命令

```bash
# 主要构建检查
./gradlew build 2>&1

# 静态分析
./gradlew detekt 2>&1 || echo "detekt not configured"
./gradlew ktlintCheck 2>&1 || echo "ktlint not configured"

# 依赖问题
./gradlew dependencies --configuration runtimeClasspath 2>&1 | head -100

# 可选深度刷新（当缓存或依赖元数据可疑时）
./gradlew build --refresh-dependencies
```

## 示例会话

````text
用户: /kotlin-build

Agent:
# Kotlin 构建问题解决 (Kotlin Build Resolution)

## 初始诊断

```bash
$ ./gradlew build
e: src/main/kotlin/com/example/service/UserService.kt:25:15 Unresolved reference: UserRepository
e: src/main/kotlin/com/example/routes/UserRoutes.kt:42:9 Type mismatch: inferred type is String but Int was expected
e: src/main/kotlin/com/example/routes/UserRoutes.kt:58:5 'when' expression must be exhaustive
```

发现错误: 3 个

## 修复 1: 未解析的引用 (Unresolved Reference)

文件: src/main/kotlin/com/example/service/UserService.kt:25
错误: Unresolved reference: UserRepository
原因: 缺少导入

```kotlin
// 添加了导入
import com.example.repository.UserRepository
```

```bash
$ ./gradlew build
# 剩余 2 个错误
```

## 修复 2: 类型不匹配 (Type Mismatch)

文件: src/main/kotlin/com/example/routes/UserRoutes.kt:42
错误: Type mismatch: inferred type is String but Int was expected

```kotlin
// 修改前
val count = call.parameters["count"]
// 修改后
val count = call.parameters["count"]?.toIntOrNull()
    ?: return@get call.respond(HttpStatusCode.BadRequest, "Invalid count")
```

```bash
$ ./gradlew build
# 剩余 1 个错误
```

## 修复 3: 非穷尽 When 表达式 (Non-Exhaustive When)

文件: src/main/kotlin/com/example/routes/UserRoutes.kt:58
错误: 'when' expression must be exhaustive

```kotlin
// 添加了缺失的分支
when (user.role) {
    Role.ADMIN -> handleAdmin(user)
    Role.USER -> handleUser(user)
    Role.MODERATOR -> handleModerator(user) // 已添加
}
```

```bash
$ ./gradlew build
# 构建成功!
```

## 最终验证

```bash
$ ./gradlew detekt
# 无问题

$ ./gradlew test
# 所有测试通过
```

## 摘要

| 指标 | 数量 |
|--------|-------|
| 构建错误已修复 | 3 |
| Detekt 问题已修复 | 0 |
| 修改的文件 | 2 |
| 剩余问题 | 0 |

构建状态: PASS: SUCCESS
````

## 常见已修复错误

| 错误 | 典型修复 |
|-------|-------------|
| `Unresolved reference: X` | 添加 import 或依赖 |
| `Type mismatch` | 修正类型转换或赋值 |
| `'when' must be exhaustive` | 添加缺失的密封类分支 |
| `Suspend function can only be called from coroutine` | 添加 `suspend` 修饰符 |
| `Smart cast impossible` | 使用局部 `val` 或 `let` |
| `None of the following candidates is applicable` | 修正参数类型 |
| `Could not resolve dependency` | 修正版本或添加仓库 |

## 修复策略

1. **优先构建错误** - 代码必须能编译
2. **其次 Detekt 违规** - 修复代码质量问题
3. **然后 ktlint 警告** - 修复格式问题
4. **一次修复一个** - 验证每次更改
5. **最小化变更** - 只做修复，不做重构

## 停止条件

Agent 会在以下情况下停止并报告：
- 同一错误在 3 次尝试后仍然存在
- 修复引入了更多错误
- 需要架构级变更
- 缺少外部依赖

## 相关命令

- `/kotlin-test` - 构建成功后运行测试
- `/kotlin-review` - 审查代码质量
- `verification-loop` 技能 - 完整验证循环

## 相关资源

- Agent: `agents/kotlin-build-resolver.md`
- 技能: `skills/kotlin-patterns/`
