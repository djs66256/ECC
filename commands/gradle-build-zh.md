---
description: 修复 Android 和 KMP 项目的 Gradle 构建错误
translated_from: gradle-build.md
translated_at: 2026-06-21
---

# Gradle 构建修复 (Gradle Build Fix)

针对 Android 和 Kotlin Multiplatform 项目，逐步修复 Gradle 构建和编译错误。

## 步骤 1：检测构建配置

识别项目类型并运行相应的构建命令：

| 指示条件 | 构建命令 |
|-----------|---------------|
| 存在 `build.gradle.kts` + `composeApp/`（KMP 项目） | `./gradlew composeApp:compileKotlinMetadata 2>&1` |
| 存在 `build.gradle.kts` + `app/`（Android 项目） | `./gradlew app:compileDebugKotlin 2>&1` |
| 存在带模块的 `settings.gradle.kts` | `./gradlew assemble 2>&1` |
| 配置了 Detekt | `./gradlew detekt 2>&1` |

同时检查 `gradle.properties` 和 `local.properties` 中的配置。

## 步骤 2：解析并归类错误

1. 运行构建命令并捕获输出
2. 将 Kotlin 编译错误与 Gradle 配置错误分开归类
3. 按模块和文件路径分组
4. 排序：先处理配置错误，然后按依赖顺序处理编译错误

## 步骤 3：修复循环

对每个错误执行以下操作：

1. **读取文件** — 获取错误行周围的完整上下文
2. **诊断** — 常见类别：
   - 缺少导入或未解析的引用
   - 类型不匹配或不兼容类型
   - `build.gradle.kts` 中缺少依赖
   - Expect/actual 不匹配（KMP 项目）
   - Compose 编译器错误
3. **最小化修复** — 以最小改动解决错误
4. **重新运行构建** — 验证修复并检查新错误
5. **继续** — 处理下一个错误

## 步骤 4：安全防护

在以下情况下停止并询问用户：

- 修复引入的错误数量超过已解决的错误
- 同一错误在 3 次尝试后仍然存在
- 错误需要添加新依赖或更改模块结构
- Gradle 同步本身失败（配置阶段错误）
- 错误发生在生成的代码中（Room、SQLDelight、KSP）

## 步骤 5：总结

报告以下内容：

- 已修复的错误（模块、文件、描述）
- 剩余错误
- 新引入的错误（应为零）
- 建议的后续步骤

## 常见 Gradle/KMP 修复

| 错误 | 修复 |
|-------|-----|
| `commonMain` 中未解析的引用 | 检查依赖是否在 `commonMain.dependencies {}` 中 |
| 有 Expect 声明但缺少 Actual | 在每个平台源码集中添加 `actual` 实现 |
| Compose 编译器版本不匹配 | 在 `libs.versions.toml` 中对齐 Kotlin 和 Compose 编译器版本 |
| 重复类 | 使用 `./gradlew dependencies` 检查冲突的依赖 |
| KSP 错误 | 运行 `./gradlew kspCommonMainKotlinMetadata` 以重新生成 |
| 配置缓存问题 | 检查不可序列化的任务输入 |
