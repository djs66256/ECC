---
name: build-fix
description: 通过最小安全变更逐步修复 build 和类型错误。
translated_from: build-fix.md
translated_at: 2026-06-21
---

# 修复 Build 错误

通过最小安全变更逐步修复 build 和类型错误。

## 第 1 步：检测 Build 系统

识别项目的构建工具并执行 build：

| 识别标准 | Build 命令 |
|-----------|---------------|
| `package.json` 包含 `build` 脚本 | `npm run build` 或 `pnpm build` |
| `tsconfig.json`（TypeScript 专用） | `npx tsc --noEmit` |
| `Cargo.toml` | `cargo build 2>&1` |
| `pom.xml` | `mvn compile` |
| `build.gradle` | `./gradlew compileJava` |
| `go.mod` | `go build ./...` |
| `pyproject.toml` | `python -m compileall .` 或 `mypy .` |

## 第 2 步：解析和分组错误

1. 执行 build 命令并捕获 stderr
2. 按文件路径对错误进行分组
3. 按依赖顺序排序（先修复 import/类型错误，再修复逻辑错误）
4. 统计错误总数以跟踪进度

## 第 3 步：修复循环（一次修复一个错误）

针对每个错误：

1. **读取文件** — 使用 Read 工具查看错误前后各 10 行的上下文
2. **诊断** — 确定根本原因（缺失的 import、错误的类型、语法错误）
3. **最小化修复** — 使用 Edit 工具应用解决错误的最小变更
4. **重新执行 Build** — 验证错误已解决且没有引入新错误
5. **继续下一个** — 继续处理剩余错误

## 第 4 步：安全措施

在以下情况下请求用户确认：

- 修复导致**新增错误多于修复的错误**
- **同一错误在尝试 3 次后仍然存在**（可能存在更深层次的问题）
- 修复需要**架构变更**（不仅仅是简单的 build 修复）
- Build 错误源于**缺少依赖**（需要 `npm install`、`cargo add` 等）

## 第 5 步：总结

展示结果：
- 已修复的错误（包含文件路径）
- 剩余错误（如有）
- 新引入的错误（应为 0）
- 针对未解决问题的后续步骤建议

## 恢复策略

| 情况 | 操作 |
|-----------|--------|
| 模块/import 缺失 | 检查包是否已安装并建议安装命令 |
| 类型不匹配 | 检查两端的类型定义并修正较窄的类型 |
| 循环依赖 | 通过 import 图识别循环并提出解耦建议 |
| 版本冲突 | 检查 `package.json` / `Cargo.toml` 中的版本约束 |
| Build 工具配置错误 | 检查配置文件并与正常工作的默认值进行比较 |

为安全起见，请一次只修复一个错误。优先选择最小 diff，而非重构。
