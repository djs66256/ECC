---
translated_from: COMMANDS-QUICK-REF.md
translated_at: 2026-06-21
---

# 命令快速参考

> 全局已安装 59 个斜杠命令。在任何 Claude Code 会话中键入 `/` 即可调用。

---

## 核心工作流

| 命令 | 功能说明 |
|---------|-------------|
| `/plan` | 重新阐述需求、评估风险、编写逐步实施计划 — **在确认前不会触碰代码** |
| `/tdd` | 强制执行测试驱动开发：搭建接口 → 编写失败测试 → 实现 → 验证 80% 以上覆盖率 |
| `/code-review` | 对变更文件进行全面代码质量、安全性和可维护性审查 |
| `/build-fix` | 检测并修复构建错误 — 自动委托给相应的构建解析代理 |
| `/verify` | 运行完整验证循环：构建 → 代码检查 → 测试 → 类型检查 |
| `/quality-gate` | 根据项目标准进行质量门禁检查 |

---

## 测试

| 命令 | 功能说明 |
|---------|-------------|
| `/tdd` | 通用 TDD 工作流（任何语言） |
| `/e2e` | 生成并运行 Playwright 端到端测试，捕获截图/视频/追踪 |
| `/test-coverage` | 报告测试覆盖率，识别缺口 |
| `/go-test` | Go 语言的 TDD 工作流（表格驱动，使用 `go test -cover` 实现 80% 以上覆盖率） |
| `/kotlin-test` | Kotlin 的 TDD（Kotest + Kover） |
| `/rust-test` | Rust 的 TDD（cargo test，集成测试） |
| `/cpp-test` | C++ 的 TDD（GoogleTest + gcov/lcov） |

---

## 代码审查

| 命令 | 功能说明 |
|---------|-------------|
| `/code-review` | 通用代码审查 |
| `/python-review` | Python — PEP 8、类型提示、安全性、惯用模式 |
| `/go-review` | Go — 惯用模式、并发安全、错误处理 |
| `/kotlin-review` | Kotlin — 空安全、协程安全、整洁架构 |
| `/rust-review` | Rust — 所有权、生命周期、不安全代码使用 |
| `/cpp-review` | C++ — 内存安全、现代惯用法、并发 |

---

## 构建修复

| 命令 | 功能说明 |
|---------|-------------|
| `/build-fix` | 自动检测语言并修复构建错误 |
| `/go-build` | 修复 Go 构建错误和 `go vet` 警告 |
| `/kotlin-build` | 修复 Kotlin/Gradle 编译器错误 |
| `/rust-build` | 修复 Rust 构建 + 借用检查器问题 |
| `/cpp-build` | 修复 C++ CMake 和链接器问题 |
| `/gradle-build` | 修复 Android / KMP 的 Gradle 错误 |

---

## 规划与架构

| 命令 | 功能说明 |
|---------|-------------|
| `/plan` | 含风险评估的实施计划 |
| `/multi-plan` | 多模型协作规划 |
| `/multi-workflow` | 多模型协作开发 |
| `/multi-backend` | 后端多模型开发 |
| `/multi-frontend` | 前端多模型开发 |
| `/multi-execute` | 多模型协作执行 |
| `/orchestrate` | tmux/worktree 多代理编排指南 |
| `/devfleet` | 通过 DevFleet 编排并行 Claude Code 代理 |

---

## 会话管理

| 命令 | 功能说明 |
|---------|-------------|
| `/save-session` | 将当前会话状态保存到 `~/.claude/session-data/` |
| `/resume-session` | 从规范会话存储中加载最近保存的会话，并从上次中断处继续 |
| `/sessions` | 浏览、搜索和管理带有别名的会话历史（位于 `~/.claude/session-data/`，并从 `~/.claude/sessions/` 做遗留读取） |
| `/checkpoint` | 在当前会话中标记检查点 |
| `/aside` | 回答一个快速附带问题，不丢失当前任务上下文 |
| `/context-budget` | 分析上下文窗口使用情况 — 查找令牌开销、优化 |

---

## 学习与改进

| 命令 | 功能说明 |
|---------|-------------|
| `/learn` | 从当前会话中提取可复用模式 |
| `/learn-eval` | 提取模式 + 在保存前自我评估质量 |
| `/evolve` | 分析已学本能，建议演进后的技能结构 |
| `/promote` | 将项目范围的本能提升到全局范围 |
| `/instinct-status` | 显示所有已学得本能（项目 + 全局）及其置信度评分 |
| `/instinct-export` | 将本能导出到文件 |
| `/instinct-import` | 从文件或 URL 导入本能 |
| `/skill-create` | 分析本地 git 历史 → 生成可复用的技能 |
| `/skill-health` | 技能组合健康仪表板与分析 |
| `/rules-distill` | 扫描技能、提取跨领域原则、提炼为规则 |

---

## 重构与清理

| 命令 | 功能说明 |
|---------|-------------|
| `/refactor-clean` | 移除死代码、合并重复项、清理结构 |
| `/prompt-optimize` | 分析提示草稿并输出优化后的 ECC 增强版本 |

---

## 文档与研究

| 命令 | 功能说明 |
|---------|-------------|
| `/docs` | 通过 Context7 查找当前库/API 文档 |
| `/update-docs` | 更新项目文档 |
| `/update-codemaps` | 重新生成代码库的代码映射 |

---

## 循环与自动化

| 命令 | 功能说明 |
|---------|-------------|
| `/loop-start` | 按时间间隔启动循环代理 |
| `/loop-status` | 检查正在运行的循环状态 |
| `/claw` | 启动 NanoClaw v2 — 持久 REPL，支持模型路由、技能热加载、分支和指标 |

---

## 项目与基础设施

| 命令 | 功能说明 |
|---------|-------------|
| `/projects` | 列出已知项目及其本能统计数据 |
| `/harness-audit` | 审计代理工具链配置的可靠性和成本 |
| `/eval` | 运行评估工具链 |
| `/model-route` | 将任务路由到合适的模型（Haiku / Sonnet / Opus） |
| `/pm2` | PM2 进程管理器初始化 |
| `/setup-pm` | 配置包管理器（npm / pnpm / yarn / bun） |

---

## 快速决策指南

```
Starting a new feature?         → /plan first, then /tdd
Code just written?              → /code-review
Build broken?                   → /build-fix
Need live docs?                 → /docs <library>
Session about to end?           → /save-session or /learn-eval
Resuming next day?              → /resume-session
Context getting heavy?          → /context-budget then /checkpoint
Want to extract what you learned? → /learn-eval then /evolve
Running repeated tasks?         → /loop-start
```
