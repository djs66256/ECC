---
description: 增量修复 Kotlin/Gradle 构建错误、编译器警告和依赖问题。调用 kotlin-build-resolver 代理进行最小范围的外科手术式修复。
translated_from: kotlin-build.md
translated_at: 2026-06-21
---

# Kotlin 构建与修复

此命令调用 **kotlin-build-resolver** 代理，以最小变更增量修复 Kotlin（Kotlin）构建错误。

## 此命令的工作方式

1. **执行诊断**: 运行 `./gradlew build`、`detekt`、`ktlintCheck`
2. **分析错误**: 按文件分组，按严重性排序
3. **增量修复**: 一次修复一个错误
4. **验证每次修复**: 每次变更后重新构建
5. **报告摘要**: 显示已修复和剩余内容

## 使用时机

以下情况使用 `/kotlin-build`:
- `./gradlew build` 因错误而失败
- Kotlin（Kotlin）编译器报告错误
- `./gradlew detekt` 报告违规
- Gradle（Gradle）依赖解析失败
- 拉取了破坏构建的变更之后

## 执行的诊断命令

```bash
# 主要构建检查
./gradlew build 2>&1

# 静态分析
./gradlew detekt 2>&1 || echo "detekt not configured"
./gradlew ktlintCheck 2>&1 || echo "ktlint not configured"

# 依赖问题
./gradlew dependencies --configuration runtimeClasspath 2>&1 | head -100

# 当缓存或依赖元数据可疑时的可选深度刷新
./gradlew build --refresh-dependencies
```

## 会话示例

````text
User: /kotlin-build

Agent:
# Kotlin构建解决

## 初始诊断

```bash
$ ./gradlew build
e: src/main/kotlin/com/example/service/UserService.kt:25:15 Unresolved reference: UserRepository
e: src/main/kotlin/com/example/routes/UserRoutes.kt:42:9 Type mismatch: inferred type is String but Int was expected
e: src/main/kotlin/com/example/routes/UserRoutes.kt:58:5 'when' expression must be exhaustive
```

检测到错误: 3

## 修复 1: 未解析的引用

File: src/main/kotlin/com/example/service/UserService.kt:25
Error: Unresolved reference: UserRepository
Cause: 缺少 import

```kotlin
// 添加 import
import com.example.repository.UserRepository
```

```bash
$ ./gradlew build
# 剩余错误: 2
```

## 修复 2: 类型不匹配

File: src/main/kotlin/com/example/routes/UserRoutes.kt:42
Error: Type mismatch: inferred type is String but Int was expected

```kotlin
// 修改前
val count = call.parameters["count"]
// 修改后
val count = call.parameters["count"]?.toIntOrNull()
    ?: return@get call.respond(HttpStatusCode.BadRequest, "Invalid count")
```

```bash
$ ./gradlew build
# 剩余错误: 1
```

## 修复 3: 非穷尽的 When（when 表达式必须穷尽所有分支）

File: src/main/kotlin/com/example/routes/UserRoutes.kt:58
Error: 'when' expression must be exhaustive

```kotlin
// 添加缺失的分支
when (user.role) {
    Role.ADMIN -> handleAdmin(user)
    Role.USER -> handleUser(user)
    Role.MODERATOR -> handleModerator(user) // 添加
}
```

```bash
$ ./gradlew build
# 构建成功！
```

## 最终验证

```bash
$ ./gradlew detekt
# 无问题

$ ./gradlew test
# 所有测试通过
```

## 摘要

| 指标       | 数量 |
|-----------|------|
| 已修复的构建错误 | 3 |
| 已修复的 Detekt 问题 | 0 |
| 变更的文件       | 2 |
| 剩余问题         | 0 |

构建状态: PASS: SUCCESS
````

## 常见的可修复错误

| 错误                                      | 典型修复                     |
|------------------------------------------|-----------------------------|
| `Unresolved reference: X`                | 添加 import 或依赖            |
| `Type mismatch`                          | 修正类型转换或赋值            |
| `'when' must be exhaustive`              | 添加缺失的密封类分支          |
| `Suspend function can only be called from coroutine` | 添加 `suspend` 修饰符          |
| `Smart cast impossible`                  | 使用局部 `val` 或 `let`       |
| `None of the following candidates is applicable` | 修正参数类型                 |
| `Could not resolve dependency`           | 修正版本或添加仓库            |

## 修复策略

1. **先修复构建错误** — 代码必须能够编译
2. **其次修复 Detekt 违规** — 修复代码质量问题
3. **第三修复 ktlint 警告** — 修正格式
4. **一次只修复一个** — 每次变更后验证
5. **最小变更** — 仅修复，不重构

## 停止条件

代理在以下情况下停止并报告:
- 经过 3 次尝试后同一错误依然存在
- 修复引入了更多错误
- 需要架构变更
- 缺少外部依赖

## 相关命令

- `/kotlin-test` — 构建成功后运行测试
- `/kotlin-review` — 审查代码质量
- `verification-loop` 技能 — 完整的验证循环

## 相关

- 代理: `agents/kotlin-build-resolver.md`
- 技能: `skills/kotlin-patterns/`
