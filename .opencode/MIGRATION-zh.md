# 迁移指南：从 Claude Code 到 OpenCode

本指南帮助你在使用 ECC 配置的同时，从 Claude Code 迁移到 OpenCode。

## 概述

OpenCode (开放代码) 是一个用于 AI 辅助开发的替代性 CLI，支持与 Claude Code **完全相同**的功能，但在配置格式上存在一些差异。

## 主要差异

| 功能 | Claude Code | OpenCode | 备注 |
|---------|-------------|----------|-------|
| 配置 | `CLAUDE.md`、`plugin.json` | `opencode.json` | 不同的文件格式 |
| Agent | Markdown 前置元数据 | JSON 对象 | 完全对等 |
| 命令 | `commands/*.md` | `command` 对象或 `.md` 文件 | 完全对等 |
| Skill | `skills/*/SKILL.md` | `instructions` 数组 | 作为上下文加载 |
| **钩子** | `hooks.json`（3 个阶段） | **插件系统（20+ 事件）** | **完全对等且更强大！** |
| 规则 | `rules/*.md` | `instructions` 数组 | 可合并或保持独立 |
| MCP | 完全支持 | 完全支持 | 完全对等 |

## 钩子迁移

**OpenCode 通过其插件系统完全支持钩子**，该系统实际上比 Claude Code 更先进，拥有 20 多种事件类型。

### 钩子事件映射

| Claude Code 钩子 | OpenCode 插件事件 | 备注 |
|-----------------|----------------------|-------|
| `PreToolUse` | `tool.execute.before` | 可修改工具输入 |
| `PostToolUse` | `tool.execute.after` | 可修改工具输出 |
| `Stop` | `session.idle` 或 `session.status` | 会话生命周期 |
| `SessionStart` | `session.created` | 会话开始 |
| `SessionEnd` | `session.deleted` | 会话结束 |
| 不适用 | `file.edited` | OpenCode 独有：文件变更 |
| 不适用 | `file.watcher.updated` | OpenCode 独有：文件系统监听 |
| 不适用 | `message.updated` | OpenCode 独有：消息变更 |
| 不适用 | `lsp.client.diagnostics` | OpenCode 独有：LSP 集成 |
| 不适用 | `tui.toast.show` | OpenCode 独有：通知 |

### 将钩子转换为插件

**Claude Code 钩子 (hooks.json)：**
```json
{
  "PostToolUse": [{
    "matcher": "tool == \"Edit\" && tool_input.file_path matches \"\\\\.(ts|tsx|js|jsx)$\"",
    "hooks": [{
      "type": "command",
      "command": "prettier --write \"$file_path\""
    }]
  }]
}
```

**OpenCode 插件 (.opencode/plugins/prettier-hook.ts)：**
```typescript
export const PrettierPlugin = async ({ $ }) => {
  return {
    "file.edited": async (event) => {
      if (event.path.match(/\.(ts|tsx|js|jsx)$/)) {
        await $`prettier --write ${event.path}`
      }
    }
  }
}
```

### 包含的 ECC 插件钩子

ECC 的 OpenCode 配置包含以下已转换的钩子：

| 钩子 | OpenCode 事件 | 用途 |
|------|----------------|---------|
| Prettier 自动格式化 | `file.edited` | 编辑后格式化 JS/TS 文件 |
| TypeScript 检查 | `tool.execute.after` | 编辑 .ts 文件后运行 tsc |
| console.log 警告 | `file.edited` | 对 console.log 语句发出警告 |
| 会话通知 | `session.idle` | 任务完成时通知 |
| 安全检查 | `tool.execute.before` | 提交前检查密钥/机密 |

## 迁移步骤

### 1. 安装 OpenCode

```bash
# 安装 OpenCode CLI
npm install -g opencode
# 或
curl -fsSL https://opencode.ai/install | bash
```

### 2. 使用 ECC 的 OpenCode 配置

本仓库中的 `.opencode/` 目录包含已转换的配置：

```
.opencode/
├── opencode.json              # 主配置
├── plugins/                   # 钩子插件（从 hooks.json 转换而来）
│   ├── ecc-hooks.ts           # 所有 ECC 钩子作为插件
│   └── index.ts               # 插件导出
├── tools/                     # 自定义工具
│   ├── run-tests.ts           # 运行测试套件
│   ├── check-coverage.ts      # 检查覆盖率
│   └── security-audit.ts      # npm audit 包装器
├── commands/                  # 全部 23 个命令（Markdown）
│   ├── plan.md
│   ├── tdd.md
│   └── ... (还有 21 个)
├── prompts/
│   └── agents/                # Agent 提示文件（12 个）
├── instructions/
│   └── INSTRUCTIONS.md        # 合并后的规则
├── package.json               # 用于 npm 分发
├── tsconfig.json              # TypeScript 配置
└── MIGRATION.md               # 本文件
```

### 3. 运行 OpenCode

```bash
# 在仓库根目录下
opencode

# 配置会自动从 .opencode/opencode.json 检测
```

## 概念映射

### Agent (代理)

**Claude Code：**
```markdown
---
name: planner
description: Expert planning specialist...
tools: ["Read", "Grep", "Glob"]
model: opus
---

You are an expert planning specialist...
```

**OpenCode：**
```json
{
  "agent": {
    "planner": {
      "description": "Expert planning specialist...",
      "mode": "subagent",
      "model": "anthropic/claude-opus-4-5",
      "prompt": "{file:prompts/agents/planner.txt}",
      "tools": { "read": true, "bash": true }
    }
  }
}
```

### 命令 (Commands)

**Claude Code：**
```markdown
---
name: plan
description: Create implementation plan
---

Create a detailed implementation plan for: {input}
```

**OpenCode（JSON）：**
```json
{
  "command": {
    "plan": {
      "description": "Create implementation plan",
      "template": "Create a detailed implementation plan for: $ARGUMENTS",
      "agent": "planner"
    }
  }
}
```

**OpenCode（Markdown - .opencode/commands/plan.md）：**
```markdown
---
description: Create implementation plan
agent: everything-claude-code:planner
---

Create a detailed implementation plan for: $ARGUMENTS
```

### Skill (技能)

**Claude Code：** Skill 从 `skills/*/SKILL.md` 文件加载。

**OpenCode：** Skill 添加到 `instructions` 数组中：
```json
{
  "instructions": [
    "skills/tdd-workflow/SKILL.md",
    "skills/security-review/SKILL.md",
    "skills/coding-standards/SKILL.md"
  ]
}
```

### 规则 (Rules)

**Claude Code：** 规则存放在独立的 `rules/*.md` 文件中。

**OpenCode：** 规则可以合并到 `instructions` 中，或保持独立：
```json
{
  "instructions": [
    "instructions/INSTRUCTIONS.md",
    "rules/common/security.md",
    "rules/common/coding-style.md"
  ]
}
```

## 模型映射

| Claude Code | OpenCode |
|-------------|----------|
| `opus` | `anthropic/claude-opus-4-5` |
| `sonnet` | `anthropic/claude-sonnet-4-5` |
| `haiku` | `anthropic/claude-haiku-4-5` |

## 可用命令

迁移后，全部 23 个命令均可使用：

| 命令 | 描述 |
|---------|-------------|
| `/plan` | 创建实现计划 |
| `/tdd` | 强制执行 TDD 工作流 |
| `/code-review` | 审查代码变更 |
| `/security` | 运行安全审查 |
| `/build-fix` | 修复构建错误 |
| `/e2e` | 生成端到端测试 |
| `/refactor-clean` | 移除死代码 |
| `/orchestrate` | 多 Agent 工作流 |
| `/learn` | 在会话中提取模式 |
| `/checkpoint` | 保存验证状态 |
| `/verify` | 运行验证循环 |
| `/eval` | 运行评估 |
| `/update-docs` | 更新文档 |
| `/update-codemaps` | 更新代码映射 |
| `/test-coverage` | 检查测试覆盖率 |
| `/setup-pm` | 配置包管理器 |
| `/go-review` | Go 代码审查 |
| `/go-test` | Go TDD 工作流 |
| `/go-build` | 修复 Go 构建错误 |
| `/skill-create` | 从 git 历史生成 skill |
| `/instinct-status` | 查看已学习的本能 |
| `/instinct-import` | 导入本能 |
| `/instinct-export` | 导出本能 |
| `/evolve` | 将本能聚类为 skill |
| `/promote` | 将项目本能提升至全局范围 |
| `/projects` | 列出已知项目和本能统计 |

## 可用 Agent (代理)

| Agent | 描述 |
|-------|-------------|
| `planner` | 实现规划 |
| `architect` | 系统设计 |
| `code-reviewer` | 代码审查 |
| `security-reviewer` | 安全分析 |
| `tdd-guide` | 测试驱动开发 |
| `build-error-resolver` | 修复构建错误 |
| `e2e-runner` | 端到端测试 |
| `doc-updater` | 文档更新 |
| `refactor-cleaner` | 死代码清理 |
| `go-reviewer` | Go 代码审查 |
| `go-build-resolver` | Go 构建错误修复 |
| `database-reviewer` | 数据库优化 |

## 插件安装

### 选项 1：直接使用 ECC 配置

`.opencode/` 目录包含所有预配置的内容。

### 选项 2：作为 npm 包安装

```bash
npm install ecc-universal
```

然后在你的 `opencode.json` 中：
```json
{
  "plugin": ["ecc-universal"]
}
```

这仅加载已发布的 ECC OpenCode 插件模块（钩子/事件和导出的插件工具）。
它**不会**自动将 ECC 的完整 `agent`、`command` 或 `instructions` 配置注入到你的项目中。

如果你想要完整的 ECC OpenCode 工作流能力，请使用仓库自带的 `.opencode/opencode.json` 作为基础配置，或将这些部分复制到你的项目中：
- `.opencode/commands/`
- `.opencode/prompts/`
- `.opencode/instructions/INSTRUCTIONS.md`
- 来自 `.opencode/opencode.json` 的 `agent` 和 `command` 部分

## 故障排除

### 配置未加载

1. 确认仓库根目录下存在 `.opencode/opencode.json`
2. 检查 JSON 语法是否有效：`cat .opencode/opencode.json | jq .`
3. 确保所有引用的提示文件都存在

### 插件未加载

1. 确认插件文件存在于 `.opencode/plugins/` 中
2. 检查 TypeScript 语法是否有效
3. 确保 `opencode.json` 中的 `plugin` 数组包含该路径

### Agent 未找到

1. 检查 `opencode.json` 的 `agent` 对象中是否定义了该 agent
2. 确认提示文件路径是否正确
3. 确保提示文件存在于指定路径

### 命令不工作

1. 确认该命令已在 `opencode.json` 中定义，或以 `.md` 文件形式存在于 `.opencode/commands/` 中
2. 检查引用的 agent 是否存在
3. 确保模板使用 `$ARGUMENTS` 来接收用户输入
4. 如果仅安装了 `plugin: ["ecc-universal"]`，请注意 npm 插件安装不会自动将 ECC 命令或 agent 添加到你项目的配置中

## 最佳实践

1. **重新开始**：不要同时运行 Claude Code 和 OpenCode
2. **检查配置**：确认 `opencode.json` 加载无错误
3. **测试命令**：每个命令运行一次以验证其是否正常工作
4. **使用插件**：利用插件钩子实现自动化
5. **使用 Agent**：利用专用 agent 完成各自的设计用途

## 回退到 Claude Code

如果需要切换回来：

1. 直接运行 `claude` 而不是 `opencode`
2. Claude Code 将使用自己的配置（`CLAUDE.md`、`plugin.json` 等）
3. `.opencode/` 目录不会干扰 Claude Code

## 功能对等总结

| 功能 | Claude Code | OpenCode | 状态 |
|---------|-------------|----------|--------|
| Agent | 通过：12 个 agent | 通过：12 个 agent | **完全对等** |
| 命令 | 通过：23 个命令 | 通过：23 个命令 | **完全对等** |
| Skill | 通过：16 个 skill | 通过：16 个 skill | **完全对等** |
| 钩子 | 通过：3 个阶段 | 通过：20+ 事件 | **OpenCode 更多** |
| 规则 | 通过：8 条规则 | 通过：8 条规则 | **完全对等** |
| MCP 服务器 | 通过：完整 | 通过：完整 | **完全对等** |
| 自定义工具 | 通过：通过钩子 | 通过：原生支持 | **OpenCode 更优** |

## 反馈

针对特定问题的反馈：
- **OpenCode CLI**：请向 OpenCode 的问题跟踪器报告
- **ECC 配置**：请向 [github.com/affaan-m/ECC](https://github.com/affaan-m/ECC) 报告
