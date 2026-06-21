---
translated_from: CONTRIBUTING.md
translated_at: 2026-06-21
---

# 为 Everything Claude Code 做贡献

感谢您的贡献！此仓库是为 Claude Code 用户打造的社区资源。

## 目录

- [我们寻找的内容](#我们寻找的内容)
- [快速开始](#快速开始)
- [贡献技能](#贡献技能)
- [贡献代理](#贡献代理)
- [贡献钩子](#贡献钩子)
- [贡献命令](#贡献命令)
- [拉取请求流程](#拉取请求流程)

---

## 我们寻找的内容

### 代理 (Agents)

能够妥善处理特定任务的新代理：
- 语言专用审查者（Python、Go、Rust）
- 框架专家（Django、Rails、Laravel、Spring）
- DevOps 专家（Kubernetes、Terraform、CI/CD）
- 领域专家（ML 流水线、数据工程、移动端）

### 技能 (Skills)

工作流定义和领域知识：
- 语言最佳实践
- 框架模式
- 测试策略
- 架构指南

### 钩子 (Hooks)

有用的自动化：
- 代码检查/格式化钩子
- 安全检查
- 验证钩子
- 通知钩子

### 命令 (Commands)

调用有用工作流的斜杠命令：
- 部署命令
- 测试命令
- 代码生成命令

---

## 快速开始

```bash
# 1. Fork 并克隆
gh repo fork affaan-m/everything-claude-code --clone
cd everything-claude-code

# 2. 创建分支
git checkout -b feat/my-contribution

# 3. 添加贡献（参见以下章节）

# 4. 本地测试
cp -r skills/my-skill ~/.claude/skills/  # 对于技能
# 然后在 Claude Code 中测试

# 5. 提交 PR
git add . && git commit -m "feat: add my-skill" && git push
```

---

## 贡献技能

技能是根据上下文由 Claude Code 加载的知识模块。

### 目录结构

```
skills/
└── your-skill-name/
    └── SKILL.md
```

### SKILL.md 模板

```markdown
---
name: your-skill-name
description: 技能列表中显示的简短描述
---

# Your Skill Title

本技能所涵盖内容的概述。

## Core Concepts

解释主要模式和指南。

## Code Examples

```typescript
// 包含经过实践测试的示例
function example() {
  // 注释完善的代码
}
```

## Best Practices

- 可执行的指南
- 应该做和不应该做的事项
- 应避免的常见陷阱

## When to Use

描述本技能适用的场景。
```

### 技能检查清单

- [ ] 聚焦于单个领域/技术
- [ ] 包含实践性的代码示例
- [ ] 不超过 500 行
- [ ] 使用清晰的章节标题
- [ ] 已在 Claude Code 中测试

### 示例技能

| 技能 | 用途 |
|-------|---------|
| `coding-standards/` | TypeScript/JavaScript 模式 |
| `frontend-patterns/` | React 和 Next.js 最佳实践 |
| `backend-patterns/` | API 和数据库模式 |
| `security-review/` | 安全检查清单 |

---

## 贡献代理

代理是通过 Task 工具调用的特殊助手。

### 文件位置

```
agents/your-agent-name.md
```

### 代理模板

```markdown
---
name: your-agent-name
description: 该代理执行的操作以及 Claude 应何时调用。请具体说明！
tools: ["Read", "Write", "Edit", "Bash", "Grep", "Glob"]
model: sonnet
---

您是[角色]专家。

## Your Role

- 主要职责
- 次要职责
- 您不执行的操作（边界）

## Workflow

### Step 1: Understand
处理任务的方法。

### Step 2: Execute
如何执行工作。

### Step 3: Verify
如何验证结果。

## Output Format

返回给用户的内容。

## Examples

### Example: [Scenario]
Input: [用户提供的内容]
Action: [执行的操作]
Output: [返回的内容]
```

### 代理字段

| 字段 | 说明 | 可选值 |
|-------|-------------|---------|
| `name` | 小写、连字符分隔 | `code-reviewer` |
| `description` | 用于判断是否调用 | 请具体说明！ |
| `tools` | 仅包含所需的工具 | `Read, Write, Edit, Bash, Grep, Glob, WebFetch, Task` |
| `model` | 复杂程度 | `haiku`（简单）、`sonnet`（编码）、`opus`（复杂） |

### 示例代理

| 代理 | 用途 |
|-------|---------|
| `tdd-guide.md` | 测试驱动开发 |
| `code-reviewer.md` | 代码审查 |
| `security-reviewer.md` | 安全扫描 |
| `build-error-resolver.md` | 修复构建错误 |

---

## 贡献钩子

钩子是由 Claude Code 事件触发的自动行为。

### 文件位置

```
hooks/hooks.json
```

### 钩子类型

| 类型 | 触发器 | 用例 |
|------|---------|----------|
| `PreToolUse` | 工具执行前 | 验证、警告、拦截 |
| `PostToolUse` | 工具执行后 | 格式化、检查、通知 |
| `SessionStart` | 会话开始 | 加载上下文 |
| `Stop` | 会话结束 | 清理、审计 |

### 钩子格式

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "tool == \"Bash\" && tool_input.command matches \"rm -rf /\"",
        "hooks": [
          {
            "type": "command",
            "command": "echo '[Hook] BLOCKED: Dangerous command' && exit 1"
          }
        ],
        "description": "拦截危险的 rm 命令"
      }
    ]
  }
}
```

### 匹配器语法

```javascript
// 匹配特定工具
tool == "Bash"
tool == "Edit"
tool == "Write"

// 匹配输入模式
tool_input.command matches "npm install"
tool_input.file_path matches "\\.tsx?$"

// 组合条件
tool == "Bash" && tool_input.command matches "git push"
```

### 钩子示例

```json
// 在 tmux 外拦截开发服务器
{
  "matcher": "tool == \"Bash\" && tool_input.command matches \"npm run dev\"",
  "hooks": [{"type": "command", "command": "echo 'Use tmux for dev servers' && exit 1"}],
  "description": "确保开发服务器在 tmux 中运行"
}

// TypeScript 编辑后自动格式化
{
  "matcher": "tool == \"Edit\" && tool_input.file_path matches \"\\.tsx?$\"",
  "hooks": [{"type": "command", "command": "npx prettier --write \"$file_path\""}],
  "description": "编辑后格式化 TypeScript 文件"
}

// git push 前发出警告
{
  "matcher": "tool == \"Bash\" && tool_input.command matches \"git push\"",
  "hooks": [{"type": "command", "command": "echo '[Hook] Review changes before pushing'"}],
  "description": "推送前审查变更的提醒"
}
```

### 钩子检查清单

- [ ] 匹配器要具体（不要过于宽泛）
- [ ] 包含清晰的错误/信息消息
- [ ] 使用正确的退出码（`exit 1` 为拦截，`exit 0` 为放行）
- [ ] 经过充分测试
- [ ] 包含说明描述

---

## 贡献命令

命令是通过 `/command-name` 调用的用户启动操作。

### 文件位置

```
commands/your-command.md
```

### 命令模板

```markdown
---
description: /help 中显示的简短描述
---

# Command Name

## Purpose

该命令执行的操作。

## Usage

```
/your-command [args]
```

## Workflow

1. 第一步
2. 第二步
3. 最后一步

## Output

用户将收到的内容。
```

### 示例命令

| 命令 | 用途 |
|---------|---------|
| `commit.md` | 创建 git 提交 |
| `code-review.md` | 审查代码变更 |
| `tdd.md` | TDD 工作流 |
| `e2e.md` | E2E 测试 |

---

## 拉取请求流程

### 1. PR 标题格式

```
feat(skills): add rust-patterns skill
feat(agents): add api-designer agent
feat(hooks): add auto-format hook
fix(skills): update React patterns
docs: improve contributing guide
```

### 2. PR 描述

```markdown
## Summary
添加了什么以及为什么。

## Type
- [ ] Skill
- [ ] Agent
- [ ] Hook
- [ ] Command

## Testing
如何测试的。

## Checklist
- [ ] 遵循格式指南
- [ ] 已在 Claude Code 中测试
- [ ] 不包含敏感信息（API 密钥、路径）
- [ ] 描述清晰明确
```

### 3. 审查流程

1. 维护者在 48 小时内审查
2. 如有要求，回应反馈
3. 批准后合并到 main

---

## 指南

### 应该做的事

- 保持贡献专注且模块化
- 包含清晰的描述
- 提交前进行测试
- 遵循现有模式
- 记录依赖关系

### 不应该做的事

- 包含敏感数据（API 密钥、令牌、路径）
- 添加过于复杂或小众的配置
- 提交未经测试的贡献
- 创建与现有功能重复的内容

---

## 文件命名规则

- 使用小写字母和连字符：`python-reviewer.md`
- 命名要具描述性：使用 `tdd-workflow.md` 而非 `workflow.md`
- 让名称与文件名一致

---

## 有疑问吗？

- **Issues:** [github.com/affaan-m/everything-claude-code/issues](https://github.com/affaan-m/everything-claude-code/issues)
- **X/Twitter:** [@affaanmustafa](https://x.com/affaanmustafa)

---

再次感谢您的贡献。让我们一起构建一个出色的资源。
