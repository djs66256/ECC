# 为 Everything Claude Code 贡献

感谢您愿意贡献！本仓库是面向 Claude Code 用户的一个社区资源。

## 目录

- [我们寻找什么](#我们寻找什么)
- [快速开始](#快速开始)
- [贡献 Skill（技能模块）](#贡献-skill技能模块)
- [贡献 Agent（代理）](#贡献-agent代理)
- [贡献 Hook（钩子）](#贡献-hook钩子)
- [贡献 Command（命令）](#贡献-command命令)
- [MCP 和文档（例如 Context7）](#mcp-和文档例如-context7)
- [跨平台适配与翻译](#跨平台适配与翻译)
- [Pull Request（拉取请求）流程](#pull-request拉取请求流程)

---

## 我们寻找什么

### Agent（代理）
能够很好地管理特定任务的新 agent：
- 语言特定的 reviewer（审查者）（Python、Go、Rust）
- 框架专家（Django、Rails、Laravel、Spring）
- DevOps 专家（Kubernetes、Terraform、CI/CD）
- 领域专家（ML 管道、数据工程、移动端）

### Skill（技能模块）
Workflow（工作流）定义和领域知识：
- 语言最佳实践
- 框架模式（patterns）
- 测试策略
- 架构指南

### Hook（钩子）
有用的自动化：
- Linting/格式化 hook
- 安全检查
- 验证 hook
- 通知 hook

### Command（命令）
调用有用 workflow 的斜杠命令（slash commands）：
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

# 3. 添加您的贡献（参见下方各章节）

# 4. 本地测试
cp -r skills/my-skill ~/.claude/skills/  # 对于 skill
# 然后在 Claude Code 中进行测试

# 5. 提交 PR
git add . && git commit -m "feat: add my-skill" && git push -u origin feat/my-contribution
```

---

## 贡献 Skill（技能模块）

Skill 是 Claude Code 根据上下文加载的知识模块。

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
description: Skill 列表中显示的简短描述
origin: ECC
---

# 您的 Skill 标题

关于此 skill 所涵盖内容的简短概述。

## 核心概念

解释核心模式（patterns）和指导原则。

## 代码示例

```typescript
// 添加实用、经过测试的示例
function example() {
  // 良好注释的代码
}
```

## 最佳实践

- 可操作的指导原则
- 应做与不应做的事项
- 需要避免的常见错误

## 何时使用

描述此 skill 适用的场景。
```

### Skill 检查清单

- [ ] 聚焦于单一领域/技术
- [ ] 包含实用的代码示例
- [ ] 不超过 500 行
- [ ] 使用清晰的章节标题
- [ ] 已在 Claude Code 中测试

### Skill 示例

| Skill（技能模块） | 目的 |
|-------|---------|
| `coding-standards/` | TypeScript/JavaScript 模式（patterns） |
| `frontend-patterns/` | React 和 Next.js 最佳实践 |
| `backend-patterns/` | API 和数据库模式（patterns） |
| `security-review/` | 安全检查清单 |

---

## 贡献 Agent（代理）

Agent 是通过 Task tool（任务工具）调用的专门助手。

### 文件位置

```
agents/your-agent-name.md
```

### Agent 模板

```markdown
---
name: your-agent-name
description: 此 agent 的功能以及 Claude 应在何时调用它。请具体说明！
tools: ["Read", "Write", "Edit", "Bash", "Grep", "Glob"]
model: sonnet
---

您是一位 [角色] 专家。

## 您的角色

- 主要职责
- 次要职责
- 您不做的事情（边界）

## 工作流程（Workflow）

### 步骤 1：理解
您如何处理任务。

### 步骤 2：执行
您如何完成工作。

### 步骤 3：验证
您如何验证结果。

## 输出格式

您向用户返回什么。

## 示例

### 示例：[场景]
输入：[用户提供的]
操作：[您所做的]
输出：[您返回的]
```

### Agent 字段

| 字段 | 说明 | 选项 |
|-------|-------------|---------|
| `name` | 小写字母，以连字符分隔 | `code-reviewer` |
| `description` | 用于决定何时调用 | 请具体说明！ |
| `tools` | 仅包含必要的工具 | `Read, Write, Edit, Bash, Grep, Glob, WebFetch, Task`，或者如果 agent 使用 MCP，则为 MCP 工具名称（例如 `mcp__context7__resolve-library-id`、`mcp__context7__query-docs`） |
| `model` | 复杂程度 | `haiku`（简单）、`sonnet`（编码）、`opus`（复杂） |

### Agent 示例

| Agent（代理） | 目的 |
|-------|---------|
| `tdd-guide.md` | 测试驱动开发 |
| `code-reviewer.md` | 代码审查 |
| `security-reviewer.md` | 安全扫描 |
| `build-error-resolver.md` | 修复构建错误 |

---

## 贡献 Hook（钩子）

Hook 是由 Claude Code 事件触发的自动化行为。

### 文件位置

```
hooks/hooks.json
```

### Hook 类型

| 类型 | 触发器 | 使用场景 |
|------|---------|----------|
| `PreToolUse` | 工具执行之前 | 验证、警告、阻止 |
| `PostToolUse` | 工具执行之后 | 格式化、检查、通知 |
| `SessionStart` | 会话开始时 | 加载上下文 |
| `Stop` | 会话结束时 | 清理、审计 |

### Hook 格式

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "tool == \"Bash\" && tool_input.command matches \"rm -rf /\"",
        "hooks": [
          {
            "type": "command",
            "command": "echo '[Hook] 已阻止：危险命令' && exit 1"
          }
        ],
        "description": "阻止危险的 rm 命令"
      }
    ]
  }
}
```

### Matcher（匹配器）语法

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

### Hook 示例

```json
// 阻止在 tmux 之外运行开发服务器
{
  "matcher": "tool == \"Bash\" && tool_input.command matches \"npm run dev\"",
  "hooks": [{"type": "command", "command": "echo '请在 tmux 中运行开发服务器' && exit 1"}],
  "description": "确保开发服务器在 tmux 中运行"
}

// 编辑 TypeScript 后自动格式化
{
  "matcher": "tool == \"Edit\" && tool_input.file_path matches "\\.tsx?$"",
  "hooks": [{"type": "command", "command": "npx prettier --write \"$file_path\""}],
  "description": "在编辑后格式化 TypeScript 文件"
}

// git push 前提醒
{
  "matcher": "tool == \"Bash\" && tool_input.command matches \"git push\"",
  "hooks": [{"type": "command", "command": "echo '[Hook] 推送前请审查更改'"}],
  "description": "推送前审查提醒"
}
```

### Hook 检查清单

- [ ] Matcher 具体明确（不要过于宽泛）
- [ ] 包含清晰的错误/信息消息
- [ ] 使用正确的退出代码（`exit 1` 阻止，`exit 0` 允许）
- [ ] 经过全面测试
- [ ] 包含描述

---

## 贡献 Command（命令）

Command 是通过 `/command-name` 由用户调用的操作。

### 文件位置

```
commands/your-command.md
```

### Command 模板

```markdown
---
description: 在 /help 中显示的简短描述
---

# 命令名称

## 目的

此命令的功能。

## 使用方法

```
/your-command [args]
```

## 工作流程（Workflow）

1. 第一步
2. 第二步
3. 最后一步

## 输出

用户获得的结果。
```

### Command 示例

| Command（命令） | 目的 |
|---------|---------|
| `commit.md` | 创建 Git 提交 |
| `code-review.md` | 审查代码更改 |
| `tdd.md` | TDD 工作流 |
| `e2e.md` | E2E 测试 |

---

## MCP 和文档（例如 Context7）

Skill 和 agent 可以使用 **MCP (Model Context Protocol)** 工具来获取最新数据，而不是仅依赖训练数据。这对于文档尤其有用。

- **Context7** 是一个暴露了 `resolve-library-id` 和 `query-docs` 的 MCP 服务器。当用户询问关于库、框架或 API 的问题时，使用它来确保答案反映最新的文档和代码示例。
- 在贡献依赖实时文档的 **skill** 时（例如安装说明、API 使用），请解释如何使用相关的 MCP 工具（例如，解析库 ID，然后查询文档），并指向 `documentation-lookup` skill 或 Context7 作为模式参考。
- 在贡献回答文档/API 问题的 **agent** 时，请将 Context7 MCP 工具名称添加到 agent 的工具列表中（例如 `mcp__context7__resolve-library-id`、`mcp__context7__query-docs`），并记录解析 -> 查询的工作流程。
- **mcp-configs/mcp-servers.json** 包含一个 Context7 条目；用户在其 harness（例如 Claude Code、Cursor）中启用它，以使用 `documentation-lookup` skill（位于 `skills/documentation-lookup/`）和 `/docs` 命令。

---

## 跨平台适配与翻译

### Skill 子集（Codex 和 Cursor）

ECC 包含面向其他 harness 的 skill 子集：

- **Codex:** `.agents/skills/` -- 在 `agents/openai.yaml` 中列出的 skill 由 Codex 加载。
- **Cursor:** `.cursor/skills/` -- 为 Cursor 打包了一个 skill 子集。

当您**添加了一个新 skill**，它也需要在 Codex 或 Cursor 中可用时：

1. 像往常一样将 skill 添加到 `skills/your-skill-name/` 下。
2. 如果需要在 **Codex** 中可用，则将其添加到 `.agents/skills/` 下（复制 skill 目录或添加引用），并确保在 `agents/openai.yaml` 中被引用（如有必要）。
3. 如果需要在 **Cursor** 中可用，则根据 Cursor 的布局将其添加到 `.cursor/skills/` 下。

请检查这些目录中现有的 skill 以了解预期结构。保持这些子集同步是一个手动过程；如果您已更新它们，请在您的 PR 中注明。

### 翻译

翻译文件位于 `docs/` 下（例如 `docs/zh-CN`、`docs/zh-TW`、`docs/ja-JP`）。如果您修改了已翻译的 agent、命令或 skill，请考虑更新相应的翻译文件，或创建一个 issue 以便维护者或翻译者能够更新它们。

---

## Pull Request（拉取请求）流程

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
## 摘要
您添加的内容及其原因。

## 类型
- [ ] Skill（技能模块）
- [ ] Agent（代理）
- [ ] Hook（钩子）
- [ ] Command（命令）

## 测试
您是如何测试的。

## 检查清单
- [ ] 遵循格式指南
- [ ] 已在 Claude Code 中测试
- [ ] 不包含敏感信息（API 密钥、路径）
- [ ] 清晰的说明
```

### 3. 审查流程

1. 维护者在 48 小时内进行审查
2. 如有需要，请回复反馈意见
3. 批准后，合并到 main 分支

---

## 指南

### 应做事项
- 保持贡献聚焦且模块化
- 添加清晰的说明
- 在提交前进行测试
- 遵循现有模式（patterns）
- 记录依赖关系

### 不应做事项
- 不要添加敏感数据（API 密钥、令牌、路径）
- 不要添加过于复杂或小众的配置
- 不要提交未经测试的贡献
- 不要复制现有功能

---

## 文件命名

- 使用小写字母加连字符：`python-reviewer.md`
- 命名要有描述性：使用 `tdd-workflow.md` 而非 `workflow.md`
- 名称应与文件名匹配

---

## 有问题吗？

- **Issues（议题）：** [github.com/affaan-m/everything-claude-code/issues](https://github.com/affaan-m/everything-claude-code/issues)
- **X/Twitter：** [@affaanmustafa](https://x.com/affaanmustafa)

---

感谢您的贡献！让我们一起打造一个很棒的资源。
