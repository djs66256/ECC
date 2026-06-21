# OpenCode ECC 插件

> 警告：本 README 仅针对 OpenCode 使用。
> 如果您通过 npm 安装了 ECC（例如 `npm install opencode-ecc`），请参考根目录的 README。

ECC 插件 for OpenCode —— 包含 agents（代理）、commands（命令）、hooks（钩子）和 skills（技能）。

## 安装

## 安装概览

有两种方式使用 ECC：

1. **npm 包（推荐给大多数用户）**
   通过 npm/bun/yarn 安装，并使用 `ecc-install` CLI 来设置规则和 agents。

2. **直接克隆 / 插件模式**
   克隆仓库并直接在仓库内运行 OpenCode。

请根据您的工作流选择下面的方法。

### 方式一：npm 包

```bash
npm install ecc-universal
```

添加到您的 `opencode.json`：

```json
{
  "plugin": ["ecc-universal"]
}
```

这将从 npm 加载 ECC OpenCode 插件模块：
- hook/event 集成
- 插件导出的捆绑自定义工具

它**不会**自动将完整的 ECC 命令/agent/instruction 目录注册到您的项目配置中。如需完整的 OpenCode 设置，您可以：
- 在此仓库内运行 OpenCode，或者
- 将相关的 `.opencode/commands/`、`.opencode/prompts/`、`.opencode/instructions/` 以及 `instructions`、`agent` 和 `command` 配置条目复制到您自己的项目中

安装后，`ecc-install` CLI 也可使用：

```bash
npx ecc-install typescript
```

### 方式二：直接使用

克隆仓库并在仓库中运行 OpenCode：

```bash
git clone https://github.com/affaan-m/ECC
cd ECC
opencode
```

如果您还想应用 ECC 主目录安装
（`node scripts/install-apply.js --target opencode --profile full`），请先构建插件，
以便编译后的产物存在于 `.opencode/dist/`：

```bash
node scripts/build-opencode.js   # 或：npm run build:opencode
node scripts/install-apply.js --target opencode --profile full
```

没有 `.opencode/dist/index.js`，OpenCode 会检测到斜杠命令，
但会静默跳过插件 hooks 和 tools。如果缺少构建步骤，安装程序现在会快速失败，
并给出指向此命令的提示。

## 功能特性

### Agents（26 个）

| Agent | 描述 |
|-------|------|
| build | 开发工作的主要编码代理 |
| planner | 实现规划 |
| architect | 系统设计 |
| code-reviewer | 代码审查 |
| security-reviewer | 安全分析 |
| tdd-guide | 测试驱动开发 |
| build-error-resolver | 构建错误修复 |
| e2e-runner | E2E 测试 |
| doc-updater | 文档更新 |
| refactor-cleaner | 死代码清理 |
| go-reviewer | Go 代码审查 |
| go-build-resolver | Go 构建错误 |
| database-reviewer | 数据库优化 |
| docs-lookup | 通过 Context7 进行文档查询 |
| harness-optimizer | Harness 配置调优 |
| java-reviewer | Java 代码审查 |
| java-build-resolver | Java 构建错误 |
| kotlin-reviewer | Kotlin 代码审查 |
| kotlin-build-resolver | Kotlin 构建错误 |
| loop-operator | 自主循环执行 |
| php-reviewer | PHP 代码审查 |
| python-reviewer | Python 代码审查 |
| rust-reviewer | Rust 代码审查 |
| rust-build-resolver | Rust 构建错误 |
| cpp-reviewer | C++ 代码审查 |
| cpp-build-resolver | C++ 构建错误 |

### 命令（26 个）

| Command (命令) | 描述 |
|----------------|------|
| `/plan` | 创建实施计划 |
| `/tdd` | TDD 工作流 |
| `/code-review` | 审查代码变更 |
| `/security` | 安全审查 |
| `/build-fix` | 修复构建错误 |
| `/e2e` | E2E 测试 |
| `/refactor-clean` | 移除死代码 |
| `/orchestrate` | 多代理工作流 |
| `/learn` | 提取模式 |
| `/checkpoint` | 保存进度 |
| `/verify` | 验证循环 |
| `/eval` | 评估 |
| `/update-docs` | 更新文档 |
| `/update-codemaps` | 更新代码映射 |
| `/test-coverage` | 覆盖率分析 |
| `/setup-pm` | 包管理器 |
| `/go-review` | Go 代码审查 |
| `/go-test` | Go TDD |
| `/go-build` | Go 构建修复 |
| `/skill-create` | 生成技能 |
| `/instinct-status` | 查看 instincts |
| `/instinct-import` | 导入 instincts |
| `/instinct-export` | 导出 instincts |
| `/evolve` | 聚类 instincts |
| `/promote` | 提升项目 instincts |
| `/projects` | 列出已知项目 |

### 插件 Hooks

| Hook (钩子) | Event (事件) | 用途 |
|-------------|-------------|------|
| Prettier | `file.edited` | 自动格式化 JS/TS |
| TypeScript | `tool.execute.after` | 检查类型错误 |
| console.log | `file.edited` | 警告调试语句 |
| Notification | `session.idle` | 桌面通知（跨平台） |
| Security | `tool.execute.before` | 检查密钥泄露 |
| Git Push Reminder | `tool.execute.before` | 提醒在推送前进行审查 |
| Doc File Warning | `tool.execute.before` | 警告不必要的文档 |
| Long Command Reminder | `tool.execute.before` | 提醒长时间运行的命令 |
| Session Context | `session.created` | 加载项目上下文 |
| Console Log Audit | `session.idle` | 审计已编辑文件中的 console.log |
| File Watcher | `file.watcher.updated` | 跟踪文件系统变更 |
| Todo Progress | `todo.updated` | 记录任务完成进度 |
| Shell Environment | `shell.env` | 注入环境变量 |
| Session Compacting | `experimental.session.compacting` | 在压缩时保留上下文 |
| Permission Auto-Approve | `permission.ask` | 自动批准安全操作 |

### 自定义工具

| 工具 | 描述 |
|------|------|
| run-tests | 带选项运行测试套件 |
| check-coverage | 分析测试覆盖率 |
| security-audit | 安全漏洞扫描 |
| format-code | 检测格式化器并返回命令 |
| lint-check | 检测 linter 并返回命令 |
| git-summary | 生成包含分支、状态和 diff 的 git 摘要 |
| changed-files | 列出会话中变更的文件，以可导航树形结构展示 |
| dependency-analyzer | 分析依赖项中的过期、有漏洞和未使用的包 |

## Hook 事件映射

OpenCode 的插件系统映射到 Claude Code hooks：

| Claude Code | OpenCode |
|-------------|----------|
| PreToolUse | `tool.execute.before` |
| PostToolUse | `tool.execute.after` |
| Stop | `session.idle` |
| SessionStart | `session.created` |
| SessionEnd | `session.deleted` |

OpenCode 拥有 20 多个 Claude Code 中不可用的额外事件。

### Hook 运行时控制

OpenCode 插件 hooks 遵循与 Claude Code/Cursor 相同的运行时控制：

```bash
export ECC_HOOK_PROFILE=standard
export ECC_DISABLED_HOOKS="pre:bash:tmux-reminder,post:edit:typecheck"
```

- `ECC_HOOK_PROFILE`：`minimal`（最小）、`standard`（标准，默认）、`strict`（严格）
- `ECC_DISABLED_HOOKS`：以逗号分隔的要禁用的 hook ID

## Skills

默认的 OpenCode 配置通过 `instructions` 数组加载 11 个精选的 ECC skills：

- coding-standards（编码标准）
- backend-patterns（后端模式）
- frontend-patterns（前端模式）
- frontend-slides（前端幻灯片）
- security-review（安全审查）
- tdd-workflow（TDD 工作流）
- strategic-compact（战略压缩）
- eval-harness（评估框架）
- verification-loop（验证循环）
- api-design（API 设计）
- e2e-testing（E2E 测试）

`skills/` 目录中附带了更多专业 skills，但默认不加载以保持 OpenCode 会话精简：

- article-writing（文章撰写）
- content-engine（内容引擎）
- market-research（市场研究）
- investor-materials（投资者材料）
- investor-outreach（投资者对接）

## 配置

`opencode.json` 中的完整配置：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-sonnet-4-5",
  "small_model": "anthropic/claude-haiku-4-5",
  "plugin": ["./plugins"],
  "instructions": [
    "skills/tdd-workflow/SKILL.md",
    "skills/security-review/SKILL.md"
  ],
  "agent": { /* 12 个 agents */ },
  "command": { /* 24 个 commands */ }
}
```

## 许可证

MIT
