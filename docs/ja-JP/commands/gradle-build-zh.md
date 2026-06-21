---
description: 修复 Android 和 KMP 项目的 Gradle 构建错误
translated_from: gradle-build.md
translated_at: 2026-06-21
---

# Gradle 构建修复

增量修复 Android 和 Kotlin Multiplatform 项目的 Gradle 构建及编译错误。

## 步骤 1: 检测构建配置

识别项目类型并执行适当的构建：

| 指示器 | 构建命令 |
|--------------|--------------|
| `build.gradle.kts` + `composeApp/`（KMP） | `./gradlew composeApp:compileKotlinMetadata 2>&1` |
| `build.gradle.kts` + `app/`（Android） | `./gradlew app:compileDebugKotlin 2>&1` |
| 带模块的 `settings.gradle.kts` | `./gradlew assemble 2>&1` |
| 已配置 Detekt | `./gradlew detekt 2>&1` |

同时检查 `gradle.properties` 和 `local.properties` 的配置。

## 步骤 2: 分析与分组错误

1. 执行构建命令并捕获输出
2. 分离 Kotlin 编译错误与 Gradle 配置错误
3. 按模块和文件路径分组
4. 排序：配置错误优先，然后按依赖顺序排列编译错误

## 步骤 3: 修复循环

针对每个错误：

1. **读取文件** — 错误行周围的完整上下文
2. **诊断** — 常见类别：
   - import 缺失或未解决的引用
   - 类型不匹配或不兼容的类型
   - `build.gradle.kts` 中的依赖项缺失
   - Expect/actual 不匹配（KMP）
   - Compose 编译器错误
3. **最小限度修改** — 解决错误所需的最小更改
4. **重新构建** — 验证修改并检查新错误
5. **继续** — 处理下一个错误

## 步骤 4: 安全护栏

在以下情况下停止并向用户确认：
- 修改引入了比解决更多的错误
- 尝试 3 次后同一错误仍未解决
- 错误需要添加新的依赖项或更改模块结构
- Gradle sync 本身失败（配置阶段错误）
- 错误位于生成的代码中（Room、SQLDelight、KSP）

## 步骤 5: 总结

报告内容：
- 已修复的错误（模块、文件、说明）
- 剩余错误
- 引入的新错误（应该为零）
- 建议的后续步骤

## 常见 Gradle/KMP 修复

| 错误 | 修复 |
|--------|------|
| `commonMain` 中未解析的引用 | 确认依赖项位于 `commonMain.dependencies {}` 中 |
| 没有 actual 的 Expect 声明 | 为各平台源码集添加 `actual` 实现 |
| Compose 编译器版本不一致 | 在 `libs.versions.toml` 中对齐 Kotlin 和 Compose 编译器版本 |
| 重复类 | 通过 `./gradlew dependencies` 检查冲突的依赖项 |
| KSP 错误 | 执行 `./gradlew kspCommonMainKotlinMetadata` 重新生成 |
| 设置缓存问题 | 检查不可序列化的任务输入 |
