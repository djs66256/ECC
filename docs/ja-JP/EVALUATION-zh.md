# 仓库评估 vs 当前设置

**日期：** 2026年3月21日
**分支：** `claude/evaluate-repo-comparison-ASZ9Y`

---

## 当前设置（`~/.claude/`）

当前的 Claude Code 安装几乎是极简配置：

| 组件 | 当前 |
|---------------|------|
| 代理 | 0 |
| 技能 | 0（已安装） |
| 命令 | 0 |
| 钩子 | 1（Stop：git 检查） |
| 规则 | 0 |
| MCP 配置 | 0 |

**已安装的钩子：**
- `Stop` -> `stop-hook-git-check.sh` — 在存在未提交更改或未推送提交时阻止会话结束

**已安装的权限：**
- `Skill` — 允许调用技能

**插件：** 仅有 `blocklist.json`（无活跃插件）

---

## 本仓库（`everything-claude-code` v1.9.0）

| 组件 | 仓库 |
|---------------|-----------|
| 代理 | 28 |
| 技能 | 116 |
| 命令 | 59 |
| 规则集 | 12 种语言 + 通用（60 个以上规则文件） |
| 钩子 | 完整系统（PreToolUse、PostToolUse、SessionStart、Stop） |
| MCP 配置 | 1（Context7 + 其他） |
| 模式 | 9 个 JSON 校验器 |
| 脚本/CLI | 46 个以上 Node.js 模块 + 多个 CLI |
| 测试 | 58 个测试文件 |
| 安装配置 | core、developer、security、research、full |
| 支持的框架 | Claude Code、Codex、Cursor、OpenCode |

---

## 差距分析

### 钩子
- **当前：** 1 个 Stop 钩子（git 卫生检查）
- **仓库：** 覆盖以下内容的完整钩子矩阵：
  - 危险命令的阻止（`rm -rf`、强制推送）
  - 文件编辑时的自动格式化
  - 开发服务器的 tmux 强制管理
  - 成本追踪
  - 会话评估与治理捕获
  - MCP 健康监控

### 代理（缺少 28 个）
仓库为每个主要工作流提供专业代理：
- 语言审查员：TypeScript、Python、Go、Java、Kotlin、Rust、C++、Flutter
- 构建解析器：Go、Java、Kotlin、Rust、C++、PyTorch
- 工作流代理：planner、tdd-guide、code-reviewer、security-reviewer、architect
- 自动化：loop-operator、doc-updater、refactor-cleaner、harness-optimizer

### 技能（缺少 116 个）
覆盖以下领域的领域知识模块：
- 语言模式（Python、Go、Kotlin、Rust、C++、Java、Swift、Perl、Laravel、Django）
- 测试策略（TDD、E2E、覆盖率）
- 架构模式（后端、前端、API 设计、数据库迁移）
- AI/ML 工作流（Claude API、评估框架、代理循环、成本感知流水线）
- 商业工作流（投资者资料、市场调研、内容引擎）

### 命令（缺少 59 个）
- `/tdd`、`/plan`、`/e2e`、`/code-review` — 核心开发工作流
- `/sessions`、`/save-session`、`/resume-session` — 会话持久化
- `/orchestrate`、`/multi-plan`、`/multi-execute` — 多代理协作
- `/learn`、`/skill-create`、`/evolve` — 持续改进
- `/build-fix`、`/verify`、`/quality-gate` — 构建/质量自动化

### 规则（缺少 60 个以上文件）
以下语言的编码风格、模式、测试和安全指南：
TypeScript、Python、Go、Java、Kotlin、Rust、C++、C#、Swift、Perl、PHP，以及通用/跨语言规则。

---

## 建议

### 立即获得价值（core 安装）
执行 `ecc install --profile core` 以获取：
- 核心代理（code-reviewer、planner、tdd-guide、security-reviewer）
- 必备技能（tdd-workflow、coding-standards、security-review）
- 主要命令（/tdd、/plan、/code-review、/build-fix）

### 完整安装
执行 `ecc install --profile full` 以获取全部 28 个代理、116 项技能、59 个命令。

### 钩子升级
当前的 Stop 钩子很扎实。仓库的 `hooks.json` 额外提供：
- 危险命令阻止（安全性）
- 自动格式化（质量）
- 成本追踪（可观测性）
- 会话评估（学习）

### 规则
添加语言规则（如 TypeScript、Python）可以提供始终有效的编码指南，无需依赖每次会话的提示。

---

## 当前设置的优势

- `stop-hook-git-check.sh` Stop 钩子是生产质量级的，已经强制了良好的 git 卫生习惯
- `Skill` 权限已正确设置
- 设置干净，没有冲突或垃圾残留

---

## 总结

当前的设置基本上是一张白纸，只有一个实现良好的 git 卫生钩子。本仓库提供了一套完整的、经过生产测试的扩展层，涵盖代理、技能、命令、钩子和规则，并配备了一个选择性安装系统，可以在不使配置臃肿的情况下只添加所需内容。
