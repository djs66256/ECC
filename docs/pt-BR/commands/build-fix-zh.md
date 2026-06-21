# 构建与修复 (Build e Correção)

以最小且安全的变更，增量式地修复构建错误和类型错误。

## 第一步：检测构建系统 (Build System)

识别项目的构建工具并执行构建：

| 指示项 (Indicator) | 构建命令 (Build Command) |
|-----------|---------------|
| 包含 `build` 脚本的 `package.json` | `npm run build` 或 `pnpm build` |
| `tsconfig.json`（仅 TypeScript） | `npx tsc --noEmit` |
| `Cargo.toml` | `cargo build 2>&1` |
| `pom.xml` | `mvn compile` |
| `build.gradle` | `./gradlew compileJava` |
| `go.mod` | `go build ./...` |
| `pyproject.toml` | `python -m py_compile` 或 `mypy .` |

## 第二步：解析并分组错误 (Parsear e Agrupar Erros)

1. 执行构建命令并捕获 stderr 输出
2. 按文件路径对错误进行分组
3. 按依赖顺序排序（先修复 import/类型错误，再修复逻辑错误）
4. 统计错误总数以跟踪进度

## 第三步：修复循环（一次一个错误）(Loop de Correção)

针对每个错误：

1. **读取文件** — 使用 Read 工具查看错误上下文（错误位置前后 10 行）
2. **诊断** — 识别根本原因（缺少导入、类型错误、语法错误）
3. **最小化修复** — 使用 Edit 工具进行最小的改动以解决错误
4. **重新运行构建** — 验证错误已消失且未引入新错误
5. **进入下一个** — 继续处理剩余错误

## 第四步：防护准则 (Guardrails)

遇到以下情况时，暂停并询问用户：
- 修复引入的**错误比解决的还多**
- **同一错误在 3 次尝试后仍然存在**（可能存在更深层的问题）
- 修复需要**架构层面的更改**（而不仅仅是构建修复）
- 构建错误源于**缺少依赖**（需要 `npm install`、`cargo add` 等）

## 第五步：总结 (Resumo)

展示结果：
- 已修复的错误（附文件路径）
- 剩余错误（如有）
- 新引入的错误（应为零）
- 针对未解决问题的后续步骤建议

## 恢复策略 (Estratégias de Recuperação)

| 情况 (Situation) | 操作 (Action) |
|-----------|--------|
| 缺少模块/导入 (Missing module/import) | 检查包是否已安装；建议安装命令 |
| 类型不匹配 (Type mismatch) | 读取两个类型定义；修复较窄的类型 |
| 循环依赖 (Circular dependency) | 通过导入图识别循环；建议提取重构 |
| 版本冲突 (Version conflict) | 检查 `package.json` / `Cargo.toml` 中的版本约束 |
| 构建工具配置错误 (Build tool misconfiguration) | 读取配置文件；与可正常工作的默认配置进行对比 |

为安全起见，每次只修复一个错误。优先采用最小差异 (diff)，而非重构。
