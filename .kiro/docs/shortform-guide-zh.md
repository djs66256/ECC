---
translated_from: shortform-guide.md
translated_at: 2026-06-21
---

# 快速参考指南 (Quick Reference Guide)

## 安装 (Installation)

```bash
# Clone the repository
git clone https://github.com/yourusername/ecc-kiro-public-repo.git
cd ecc-kiro-public-repo

# Install to current project
./install.sh

# Install globally to ~/.kiro/
./install.sh ~
```

## 代理 (Agents)

### 切换到某个代理 (Swap to an Agent)

```
/agent swap <agent-name>
```

### 可用代理列表 (Available Agents)

| 代理 (Agent) | 模型 (Model) | 用途 (Use For) |
|-------|-------|---------|
| `planner` | Opus | 将复杂功能拆解为任务 |
| `code-reviewer` | Sonnet | 代码质量与最佳实践审查 |
| `tdd-guide` | Sonnet | 测试驱动开发工作流 |
| `security-reviewer` | Sonnet | 安全审计与漏洞检查 |
| `architect` | Opus | 系统设计与架构决策 |
| `build-error-resolver` | Sonnet | 修复构建和编译错误 |
| `doc-updater` | Haiku | 更新文档和注释 |
| `refactor-cleaner` | Sonnet | 代码重构与清理 |
| `go-reviewer` | Sonnet | Go 语言代码审查 |
| `python-reviewer` | Sonnet | Python 语言代码审查 |
| `database-reviewer` | Sonnet | 数据库 schema 与查询审查 |
| `e2e-runner` | Sonnet | 端到端测试创建与执行 |
| `harness-optimizer` | Opus | 测试框架优化 |
| `loop-operator` | Sonnet | 验证循环执行 |
| `chief-of-staff` | Opus | 项目协调与规划 |
| `go-build-resolver` | Sonnet | Go 构建错误解决 |

## 技能 (Skills)

### 调用某个技能 (Invoke a Skill)

在聊天中输入 `/` 并从菜单中选择，或使用：

```
#skill-name
```

### 可用技能列表 (Available Skills)

| 技能 (Skill) | 用途 (Use For) |
|-------|---------|
| `tdd-workflow` | 红-绿-重构 TDD 循环 |
| `security-review` | 全面安全审计 |
| `verification-loop` | 持续验证与改进 |
| `coding-standards` | 代码风格与规范执行 |
| `api-design` | RESTful API 设计模式 |
| `frontend-patterns` | React/Vue/Angular 最佳实践 |
| `backend-patterns` | 服务端架构模式 |
| `e2e-testing` | 端到端测试策略 |
| `golang-patterns` | Go 语言惯用模式 |
| `golang-testing` | Go 测试最佳实践 |
| `python-patterns` | Python 语言惯用模式 |
| `python-testing` | Python 测试（pytest, unittest） |
| `database-migrations` | 数据库 schema 演进 |
| `postgres-patterns` | PostgreSQL 优化 |
| `docker-patterns` | 容器最佳实践 |
| `deployment-patterns` | 部署策略 |
| `search-first` | 搜索驱动开发 |
| `agentic-engineering` | 智能体工作流模式 |

## 引导文件 (Steering Files)

### 自动加载（始终生效）

- `coding-style.md` - 代码组织与命名规范
- `development-workflow.md` - 开发流程与 PR 工作流
- `git-workflow.md` - 提交规范与分支策略
- `security.md` - 安全最佳实践
- `testing.md` - 测试标准
- `patterns.md` - 设计模式
- `performance.md` - 性能指南
- `lessons-learned.md` - 项目特定模式

### 文件匹配（特定文件时加载）

- `typescript-patterns.md` - 用于 `*.ts`、`*.tsx` 文件
- `python-patterns.md` - 用于 `*.py` 文件
- `golang-patterns.md` - 用于 `*.go` 文件
- `swift-patterns.md` - 用于 `*.swift` 文件

### 手动调用（使用 # 触发）

```
#dev-mode          # 开发上下文
#review-mode       # 代码审查上下文
#research-mode     # 研究与探索上下文
```

## 钩子 (Hooks)

### 查看钩子 (View Hooks)

打开 Kiro 侧边栏中的代理钩子 (Agent Hooks) 面板。

### 可用钩子列表 (Available Hooks)

| 钩子 (Hook) | 触发方式 (Trigger) | 动作 (Action) |
|------|---------|--------|
| `quality-gate` | 手动 | 运行完整质量检查（构建、类型检查、代码检查、测试） |
| `typecheck-on-edit` | 保存 `*.ts`、`*.tsx` | 运行 TypeScript 类型检查 |
| `console-log-check` | 保存 `*.js`、`*.ts`、`*.tsx` | 检查 console.log 语句 |
| `tdd-reminder` | 创建 `*.ts`、`*.tsx` | 提醒先编写测试 |
| `git-push-review` | 执行 shell 命令前 | 在 git push 前进行审查 |
| `code-review-on-write` | 文件写入后 | 审查已编写的代码 |
| `auto-format` | 保存 `*.ts`、`*.tsx`、`*.js` | 使用 biome/prettier 自动格式化 |
| `extract-patterns` | 代理停止时 | 建议用于 lessons-learned 的模式 |
| `session-summary` | 代理停止时 | 总结会话 |
| `doc-file-warning` | 文件写入前 | 提醒关于文档文件的注意事项 |

### 启用/禁用钩子 (Enable/Disable Hooks)

在代理钩子 (Agent Hooks) 面板中切换钩子开关，或编辑 `.kiro/hooks/*.kiro.hook` 文件。

## 脚本 (Scripts)

### 手动运行脚本 (Run Scripts Manually)

```bash
# Full quality check
.kiro/scripts/quality-gate.sh

# Format a file
.kiro/scripts/format.sh path/to/file.ts
```

## MCP 服务器 (MCP Servers)

### 配置 MCP 服务器 (Configure MCP Servers)

1. 复制示例文件：`cp .kiro/settings/mcp.json.example .kiro/settings/mcp.json`
2. 编辑 `.kiro/settings/mcp.json`，填入你的 API 密钥
3. 重启 Kiro 或从 MCP 服务器视图重新连接服务器

### 可用 MCP 服务器示例 (Available MCP Servers (Example))

- `github` - GitHub API 集成
- `sequential-thinking` - 增强推理能力
- `memory` - 跨会话的持久记忆
- `context7` - 扩展上下文管理
- `vercel` - Vercel 部署
- `railway` - Railway 部署
- `cloudflare-docs` - Cloudflare 文档

## 常见工作流 (Common Workflows)

### 功能开发 (Feature Development)

```
1. /agent swap planner
   "规划一个用户认证功能"

2. /agent swap tdd-guide
   #tdd-workflow
   "实现用户认证功能"

3. /agent swap code-reviewer
   "审查认证实现代码"
```

### 缺陷修复 (Bug Fix)

```
1. /agent swap planner
   "调查登录在移动端失败的原因"

2. /agent swap build-error-resolver
   "修复登录缺陷"

3. /agent swap security-reviewer
   "确保修复方案是安全的"
```

### 安全审计 (Security Audit)

```
1. /agent swap security-reviewer
   #security-review
   "审计认证模块"

2. 审查发现的问题并进行修复

3. 将模式更新到 lessons-learned.md
```

### 重构 (Refactoring)

```
1. /agent swap architect
   "分析用户模块架构"

2. /agent swap refactor-cleaner
   #verification-loop
   "基于分析结果进行重构"

3. /agent swap code-reviewer
   "审查重构后的代码"
```

## 提示 (Tips)

### 最大化代理效能 (Get the Most from Agents)

- **明确意图**：说"添加基于 JWT 的用户认证"，而不是"写一些认证代码"
- **让代理做规划**：不要过度干预实现细节
- **提供上下文**：使用 `#file:path/to/file.ts` 引用文件
- **通过反馈迭代**：说"错误处理需要改进"，而不是"全部重写"

### 保持质量 (Maintain Quality)

- **尽早启用钩子**：立即发现问题
- **使用 TDD 工作流**：测试记录行为并捕获回归
- **持续更新 lessons-learned**：一次捕捉模式，永久使用
- **审查代理输出**：代理功能强大但并非万无一失

### 加速开发 (Speed Up Development)

- **使用专业化代理**：它们拥有优化的提示和工具
- **串联代理**：planner → tdd-guide → code-reviewer
- **利用技能 (Skills)**：复杂工作流编码为可复用的模式
- **使用上下文模式**：#dev-mode 追求速度，#review-mode 追求质量

## 故障排除 (Troubleshooting)

### 代理不可用 (Agent Not Available)

```
# 列出可用代理
/agent list

# 验证安装
ls .kiro/agents/
```

### 技能未显示 (Skill Not Appearing)

```
# 验证安装
ls .kiro/skills/

# 检查 SKILL.md 格式
cat .kiro/skills/skill-name/SKILL.md
```

### 钩子未触发 (Hook Not Triggering)

1. 检查钩子是否在代理钩子面板中已启用
2. 验证文件模式是否匹配：`"patterns": ["*.ts", "*.tsx"]`
3. 检查钩子 JSON 语法：`cat .kiro/hooks/hook-name.kiro.hook`

### 引导文件未加载 (Steering File Not Loading)

1. 检查前置元数据：`inclusion: auto` 或 `fileMatch` 或 `manual`
2. 对于 fileMatch，验证模式：`fileMatchPattern: "*.ts,*.tsx"`
3. 对于 manual 方式，使用 `#filename` 调用

### 脚本未执行 (Script Not Executing)

```bash
# 赋予执行权限
chmod +x .kiro/scripts/*.sh

# 手动测试
.kiro/scripts/quality-gate.sh
```

## 获取帮助 (Getting Help)

- **详细指南 (Longform Guide)**：`docs/longform-guide.md` - 深入探讨智能体工作流
- **安全指南 (Security Guide)**：`docs/security-guide.md` - 安全最佳实践
- **迁移指南 (Migration Guide)**：`docs/migration-from-ecc.md` - 面向 Claude Code 用户
- **GitHub Issues**：报告缺陷和请求功能
- **Kiro 文档 (Kiro Documentation)**：https://kiro.dev/docs

## 自定义 (Customization)

### 添加自定义代理 (Add Your Own Agent)

1. 创建 `.kiro/agents/my-agent.json`：
```json
{
  "name": "my-agent",
  "description": "My custom agent",
  "prompt": "You are a specialized agent for...",
  "model": "claude-sonnet-4-5"
}
```

2. 使用命令：`/agent swap my-agent`

### 添加自定义技能 (Add Your Own Skill)

1. 创建 `.kiro/skills/my-skill/SKILL.md`：
```markdown
---
name: my-skill
description: My custom skill
---

# My Skill

Instructions for the agent...
```

2. 使用方式：`/` 菜单或 `#my-skill`

### 添加自定义引导文件 (Add Your Own Steering File)

1. 创建 `.kiro/steering/my-rules.md`：
```markdown
---
inclusion: auto
description: My custom rules
---

# My Rules

Rules and patterns...
```

2. 每次对话自动加载

### 添加自定义钩子 (Add Your Own Hook)

1. 创建 `.kiro/hooks/my-hook.kiro.hook`：
```json
{
  "name": "my-hook",
  "version": "1.0.0",
  "description": "My custom hook",
  "enabled": true,
  "when": {
    "type": "fileEdited",
    "patterns": ["*.ts"]
  },
  "then": {
    "type": "runCommand",
    "command": "echo 'File edited'"
  }
}
```

2. 在代理钩子面板中切换开关
