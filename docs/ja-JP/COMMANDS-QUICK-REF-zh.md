# 命令快速参考

> 59 个斜杠命令已全局安装。在任何 Claude Code 会话中输入 `/` 即可调用。

---

## 核心工作流

| 命令 | 功能 |
|---------|------|
| `/plan` | 重新确认需求、评估风险、创建逐步实现计划 — **在接触代码前等待确认** |
| `/tdd` | 强制测试驱动开发：接口脚手架 → 编写失败测试 → 实现 → 验证 80% 以上覆盖率 |
| `/code-review` | 对变更文件进行完整的代码质量、安全性和可维护性审查 |
| `/build-fix` | 检测并修复构建错误 — 自动委派给合适的构建解析器代理 |
| `/verify` | 执行完整验证循环：构建 → 代码检查 → 测试 → 类型检查 |
| `/quality-gate` | 对照项目标准执行质量门禁检查 |

---

## 测试

| 命令 | 功能 |
|---------|------|
| `/tdd` | 通用 TDD 工作流（任意语言） |
| `/e2e` | 生成并运行 Playwright E2E 测试，捕获截图/视频/跟踪 |
| `/test-coverage` | 报告测试覆盖率，识别缺口 |
| `/go-test` | Go 语言 TDD 工作流（表格驱动，`go test -cover` 确保 80% 以上覆盖率） |
| `/kotlin-test` | Kotlin 语言 TDD（Kotest + Kover） |
| `/rust-test` | Rust 语言 TDD（cargo test、集成测试） |
| `/cpp-test` | C++ 语言 TDD（GoogleTest + gcov/lcov） |

---

## 代码审查

| 命令 | 功能 |
|---------|------|
| `/code-review` | 通用代码审查 |
| `/python-review` | Python — PEP 8、类型提示、安全性、惯用模式 |
| `/go-review` | Go — 惯用模式、并发安全、错误处理 |
| `/kotlin-review` | Kotlin — 空安全、协程安全、整洁架构 |
| `/rust-review` | Rust — 所有权、生命周期、unsafe 使用 |
| `/cpp-review` | C++ — 内存安全、现代惯用法、并发性 |

---

## 构建修复

| 命令 | 功能 |
|---------|------|
| `/build-fix` | 自动检测语言并修复构建错误 |
| `/go-build` | 修复 Go 构建错误和 `go vet` 警告 |
| `/kotlin-build` | 修复 Kotlin/Gradle 编译器错误 |
| `/rust-build` | 修复 Rust 构建及借用检查器问题 |
| `/cpp-build` | 修复 C++ CMake 和链接器问题 |
| `/gradle-build` | 修复 Android / KMP 的 Gradle 错误 |

---

## 规划与架构

| 命令 | 功能 |
|---------|------|
| `/plan` | 带风险评估的实现计划 |
| `/multi-plan` | 多模型协作规划 |
| `/multi-workflow` | 多模型协作开发 |
| `/multi-backend` | 侧重后端的多模型开发 |
| `/multi-frontend` | 侧重前端的多模型开发 |
| `/multi-execute` | 多模型协作执行 |
| `/orchestrate` | 通过 tmux/工作树引导多代理编排 |
| `/devfleet` | 通过 DevFleet 编排并行 Claude Code 代理 |

---

## 会话管理

| 命令 | 功能 |
|---------|------|
| `/save-session` | 将会话状态保存到 `~/.claude/session-data/` |
| `/resume-session` | 从正式的会话存储加载最新的已保存会话，从中断处继续 |
| `/sessions` | 浏览、搜索、管理 `~/.claude/session-data/` 中的会话历史（也支持从 `~/.claude/sessions/` 读取旧版数据） |
| `/checkpoint` | 为当前会话设置检查点 |
| `/aside` | 在不丢失当前任务上下文的情况下回答旁侧问题 |
| `/context-budget` | 分析上下文窗口使用量 — 发现令牌开销、进行优化 |

---

## 学习与改进

| 命令 | 功能 |
|---------|------|
| `/learn` | 从当前会话中提取可复用的模式 |
| `/learn-eval` | 提取模式并在保存前自我评估质量 |
| `/evolve` | 分析已学习的本能，提出演进后的技能结构 |
| `/promote` | 将项目级别的本能提升为全局级别 |
| `/instinct-status` | 显示所有已学习的本能（项目 + 全局），附带可信度评分 |
| `/instinct-export` | 将本能导出到文件 |
| `/instinct-import` | 从文件或 URL 导入本能 |
| `/skill-create` | 分析本地 git 历史 → 生成可复用的技能 |
| `/skill-health` | 技能组合的健康仪表板和分析 |
| `/rules-distill` | 扫描技能，提取跨领域原则，凝练为规则 |

---

## 重构与清理

| 命令 | 功能 |
|---------|------|
| `/refactor-clean` | 清除死代码、合并重复项、清理结构 |
| `/prompt-optimize` | 分析草稿提示词，输出优化后的 ECC 增强版本 |

---

## 文档与研究

| 命令 | 功能 |
|---------|------|
| `/docs` | 通过 Context7 搜索最新的库/API 文档 |
| `/update-docs` | 更新项目文档 |
| `/update-codemaps` | 重新生成代码库的代码映射 |

---

## 循环与自动化

| 命令 | 功能 |
|---------|------|
| `/loop-start` | 以固定间隔启动定期代理循环 |
| `/loop-status` | 查看运行中循环的状态 |
| `/claw` | 启动 NanoClaw v2 — 支持模型路由、技能热加载、分支、指标持久化 REPL |

---

## 项目与基础设施

| 命令 | 功能 |
|---------|------|
| `/projects` | 列出已知项目及本能统计数据 |
| `/harness-audit` | 对代理框架配置进行可靠性与成本审计 |
| `/eval` | 运行评估框架 |
| `/model-route` | 将任务路由到合适的模型（Haiku / Sonnet / Opus） |
| `/pm2` | 初始化 PM2 进程管理器 |
| `/setup-pm` | 设置包管理器（npm / pnpm / yarn / bun） |

---

## 快速判断指南

```
开始新功能？                → 先 /plan，再 /tdd
刚写完代码？                → /code-review
构建坏了？                  → /build-fix
需要最新文档？              → /docs <库名>
会话即将结束？              → /save-session 或 /learn-eval
明天继续？                  → /resume-session
上下文太沉重？              → /context-budget → /checkpoint
想提取学到的内容？          → /learn-eval → /evolve
重复执行任务？              → /loop-start
```
