---
description: 检测项目构建系统，通过最小安全变更增量修复构建/类型错误。
translated_from: build-fix.md
translated_at: 2026-06-21
---

# 构建和修复 (Build and Fix)

通过最小安全变更增量修复构建和类型错误。

## 步骤 1：检测构建系统 (Detect Build System)

识别项目的构建工具并运行构建命令：

| 判断依据 | 构建命令 |
|-----------|---------------|
| 包含 `build` 脚本的 `package.json` | `npm run build` 或 `pnpm build` |
| `tsconfig.json`（仅 TypeScript） | `npx tsc --noEmit` |
| `Cargo.toml` | `cargo build 2>&1` |
| `pom.xml` | `mvn compile` |
| `build.gradle` | `./gradlew compileJava` |
| `go.mod` | `go build ./...` |
| `pyproject.toml` | `python -m compileall -q .` 或 `mypy .` |

## 步骤 2：解析和分组错误 (Parse and Group Errors)

1. 运行构建命令并捕获标准错误输出
2. 按文件路径对错误进行分组
3. 按依赖顺序排序（先修复导入/类型错误，再修复逻辑错误）
4. 统计错误总数以跟踪进度

## 步骤 3：修复循环——每次处理一个错误 (Fix Loop: One Error at a Time)

对每个错误执行：

1. **读取文件** — 使用 Read 工具查看错误上下文（错误周围 10 行）
2. **诊断** — 确定根本原因（缺少导入、类型错误、语法错误）
3. **最小化修复** — 使用 Edit 工具进行最小变更以解决错误
4. **重新运行构建** — 验证错误已消失且未引入新错误
5. **继续下一个** — 处理剩余错误

## 步骤 4：防护措施 (Guardrails)

在以下情况下停止并向用户询问：

- 修复引入的**错误比解决的还多**
- **同个错误在 3 次尝试后依然存在**（很可能是更深层的问题）
- 修复需要**架构变更**（不仅仅是构建修复）
- 构建错误源于**缺少依赖**（需要 `npm install`、`cargo add` 等）

## 步骤 5：总结 (Summary)

展示结果：

- 已修复的错误（含文件路径）
- 剩余的错误（如有）
- 新引入的错误（应为零）
- 对未解决问题的后续步骤建议

## 恢复策略 (Recovery Strategies)

| 情况 | 操作 |
|-----------|--------|
| 缺少模块/导入 | 检查包是否已安装；建议安装命令 |
| 类型不匹配 | 读取两种类型定义；修复范围较窄的类型 |
| 循环依赖 | 通过导入图识别循环；建议提取解耦 |
| 版本冲突 | 检查 `package.json` / `Cargo.toml` 的版本约束 |
| 构建工具配置错误 | 读取配置文件；与正常工作默认值比对 |

为安全起见，每次只修复一个错误。优先选择最小差异，而非重构。
