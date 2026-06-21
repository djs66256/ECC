---
translated_from: CONTRIBUTING.md
translated_at: 2026-06-21
---

# 为 Everything Claude Code 做贡献

感谢您愿意贡献！本仓库是 Claude Code 用户的社区资源。

## 目录

- [我们寻找什么](#我们寻找什么)
- [快速开始](#快速开始)
- [贡献 Skills](#贡献-skills)
- [技能改编政策](#技能改编政策)
- [贡献 Agents](#贡献-agents)
- [贡献 Hooks](#贡献-hooks)
- [贡献 Commands](#贡献-commands)
- [MCP 与文档（例如 Context7）](#mcp-与文档例如-context7)
- [跨平台与翻译](#跨平台与翻译)
- [Pull Request 流程](#pull-request-流程)

---

## 我们寻找什么

### Agents
能够高效处理特定任务的新 agent：
- 特定语言的审查者（Python、Go、Rust）
- 框架专家（Django、Rails、Laravel、Spring）
- DevOps 专家（Kubernetes、Terraform、CI/CD）
- 领域专家（ML 流水线、数据工程、移动端）

### Skills
工作流定义和领域知识：
- 各语言的最佳实践
- 框架模式
- 测试策略
- 架构指南

### Hooks
实用的自动化功能：
- 代码检查/格式化 hooks
- 安全检查
- 验证 hooks
- 通知 hooks

### Commands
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
git checkout -b feat/mi-contribucion

# 3. 添加你的贡献（见下方各节）

# 4. 本地测试
cp -r skills/mi-skill ~/.claude/skills/  # 针对 skills
# 然后在 Claude Code 中测试

# 5. 提交 PR
git add . && git commit -m "feat: add mi-skill" && git push -u origin feat/mi-contribucion
```

---

## 贡献 Skills

Skills 是 Claude Code 根据上下文加载的知识模块。

> **完整指南：** 关于如何创建有效 skill 的详细指导，请参阅 [Skill 开发指南](../SKILL-DEVELOPMENT-GUIDE.md)。其中涵盖：
> - Skill 的架构与分类
> - 编写包含示例的有效内容
> - 最佳实践与常见模式
> - 测试与验证
> - 完整示例库

### 目录结构

```
skills/
└── nombre-de-tu-skill/
    └── SKILL.md
```

### SKILL.md 模板

```markdown
---
name: nombre-de-tu-skill
description: 显示在 skill 列表中并用于自动激活的简短描述
origin: ECC
---

# 你的 Skill 标题

本 skill 涵盖内容的简要概述。

## 何时激活

描述 Claude 应使用本 skill 的场景。这对于自动激活至关重要。

## 关键概念

解释主要模式和指导原则。

## 代码示例

\`\`\`typescript
// 包含实用且经过测试的示例
function ejemplo() {
  // 注释充分的代码
}
\`\`\`

## 反模式

通过示例展示不应该做什么。

## 最佳实践

- 可操作的指导原则
- 该做与不该做
- 需要避免的常见错误

## 相关 Skills

链接到互补的 skill（例如 `skill-relacionada-1`、`skill-relacionada-2`）。
```

### Skill 分类

| 分类 | 目的 | 示例 |
|-----------|---------|----------|
| **语言标准 (Language Standards)** | 惯用法、约定、最佳实践 | `python-patterns`、`golang-patterns` |
| **框架模式 (Framework Patterns)** | 特定框架的指导 | `django-patterns`、`nextjs-patterns` |
| **工作流 (Workflow)** | 分步骤流程 | `tdd-workflow`、`refactoring-workflow` |
| **领域知识 (Domain Knowledge)** | 专业领域 | `security-review`、`api-design` |
| **工具集成 (Tool Integration)** | 工具/库的使用 | `docker-patterns`、`supabase-patterns` |
| **模板 (Template)** | 项目特定的 skill 模板 | `docs/examples/project-guidelines-template.md` |

### 技能改编政策

如果你正在改编其他仓库、插件、平台或自定义提示包中的创意，请在开启 PR 前阅读[技能改编政策](../skill-adaptation-policy.md)。

简要版本：

- 复制的是底层创意，而非外部产品的身份标识
- 当 ECC 实质性改变或扩展了覆盖范围时，需重命名 skill
- 默认优先使用 ECC 原生的规则、skills、脚本和 MCP，而非新的第三方依赖
- 不要发布主要价值是告诉用户安装未经验证包的 skill

### Skill 检查清单

- [ ] 专注于一个领域/技术（不要过于宽泛）
- [ ] 包含"何时激活"部分以实现自动激活
- [ ] 包含实用且可复用的代码示例
- [ ] 展示反模式（不应该做什么）
- [ ] 少于 500 行（最多 800 行）
- [ ] 使用清晰的章节标题
- [ ] 已通过 Claude Code 测试
- [ ] 链接到相关 skills
- [ ] 不包含敏感数据（API 密钥、令牌、路径）
- [ ] frontmatter 中声明的 `name:` 与目录名一致
- [ ] frontmatter 中的 `description:` 是行内字符串或折叠标量 (`>`) — 不要使用字面块 (`|`、`|-` 或 `|+`)，因为它们会保留内部换行符，从而破坏扁平表格渲染器

### Skill 示例

| Skill | 分类 | 目的 |
|-------|----------|---------|
| `coding-standards/` | 语言标准 | TypeScript/JavaScript 模式 |
| `frontend-patterns/` | 框架模式 | React 和 Next.js 最佳实践 |
| `backend-patterns/` | 框架模式 | API 和数据库模式 |
| `security-review/` | 领域知识 | 安全检查清单 |
| `tdd-workflow/` | 工作流 | 测试驱动开发流程 |
| `docs/examples/project-guidelines-template.md` | 模板 | 项目特定的 skill 模板 |

---

## 贡献 Agents

Agents 是通过 Task 工具调用的专业助手。

### 文件位置

```
agents/nombre-de-tu-agente.md
```

### Agent 模板

```markdown
---
name: nombre-de-tu-agente
description: 该 agent 做什么以及 Claude 何时应调用它。请具体说明！
tools: ["Read", "Write", "Edit", "Bash", "Grep", "Glob"]
model: sonnet
---

你是 [角色] 方面的专家。

## 你的角色

- 主要职责
- 次要职责
- 你不做什么（边界）

## 工作流

### 第 1 步：理解
如何处理任务。

### 第 2 步：执行
如何完成工作。

### 第 3 步：验证
如何验证结果。

## 输出格式

返回给用户的内容。

## 示例

### 示例：[场景]
输入：[用户提供什么]
行动：[你做什么]
输出：[你返回什么]
```

### Agent 字段

| 字段 | 描述 | 选项 |
|-------|-------------|---------|
| `name` | 小写，用连字符分隔 | `code-reviewer` |
| `description` | 用于决定何时调用 | 请具体说明！ |
| `tools` | 仅包含需要的工具 | `Read, Write, Edit, Bash, Grep, Glob, WebFetch, Task`，或 MCP 工具名称（例如 `mcp__context7__resolve-library-id`、`mcp__context7__query-docs`），当 agent 使用 MCP 时 |
| `model` | 复杂度级别 | `haiku`（简单）、`sonnet`（编码）、`opus`（复杂） |

### Agent 示例

| Agent | 目的 |
|-------|---------|
| `tdd-guide.md` | 测试驱动开发 |
| `code-reviewer.md` | 代码审查 |
| `security-reviewer.md` | 安全分析 |
| `build-error-resolver.md` | 修复构建错误 |

---

## 贡献 Hooks

Hooks 是由 Claude Code 事件触发的自动行为。

### 文件位置

```
hooks/hooks.json
```

### Hook 类型

| 类型 | 触发器 | 使用场景 |
|------|---------|----------|
| `PreToolUse` | 工具执行之前 | 验证、警告、阻止 |
| `PostToolUse` | 工具执行之后 | 格式化、检查、通知 |
| `SessionStart` | 会话开始 | 加载上下文 |
| `Stop` | 会话结束 | 清理、审计 |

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

### Matcher 语法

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

### Hook 检查清单

- [ ] matcher 是具体的（不要过于宽泛）
- [ ] 包含清晰的错误/信息提示
- [ ] 使用正确的退出码（`exit 1` 阻止，`exit 0` 允许）
- [ ] 已充分测试
- [ ] 包含描述

---

## 贡献 Commands

Commands 是用户通过 `/nombre-del-comando` 调用的操作。

### 文件位置

```
commands/tu-comando.md
```

### Command 模板

```markdown
---
description: 在 /help 中显示的简短描述
---

# 命令名称

## 目的

此命令的功能。

## 用法

\`\`\`
/tu-comando [参数]
\`\`\`

## 工作流

1. 第一步
2. 第二步
3. 最后一步

## 输出

用户将收到的内容。
```

---

## MCP 与文档（例如 Context7）

Skills 和 agents 可以使用 **MCP (Model Context Protocol)** 工具获取最新数据，而不必仅依赖训练数据。这对于文档尤其有用。

- **Context7** 是一个 MCP 服务器，提供 `resolve-library-id` 和 `query-docs` 功能。当用户询问关于库、框架或 API 的问题时使用它，以使回答反映最新的文档和代码示例。
- 在贡献依赖于实时文档（例如配置、API 使用）的 **skills** 时，描述如何使用相关的 MCP 工具（例如解析库 ID，然后查询文档），并指向 `documentation-lookup` skill 或 Context7 作为模式。
- 在贡献回答文档/API 问题的 **agents** 时，在 agent 的工具中包含 Context7 的 MCP 工具名称（例如 `mcp__context7__resolve-library-id`、`mcp__context7__query-docs`），并记录解析 -> 查询的工作流。
- **mcp-configs/mcp-servers.json** 包含 Context7 的条目；用户在其平台（例如 Claude Code、Cursor）中启用它，以使用文档查询 skill（位于 `skills/documentation-lookup/`）和 `/docs` 命令。

---

## 跨平台与翻译

### Skill 子集（Codex 和 Cursor）

ECC 为其他平台包含了 skill 子集：

- **Codex:** `.agents/skills/` — 列在 `agents/openai.yaml` 中的 skills 由 Codex 加载。
- **Cursor:** `.cursor/skills/` — 为 Cursor 打包了一个 skill 子集。

当**添加一个应同时在 Codex 或 Cursor 上可用的新 skill** 时：

1. 照常在 `skills/nombre-de-tu-skill/` 下添加 skill。
2. 如果它应在 **Codex** 上可用，则将其添加到 `.agents/skills/`（复制 skill 目录或添加引用），并确保在必要时在 `agents/openai.yaml` 中引用。
3. 如果它应在 **Cursor** 上可用，则按照 Cursor 的设计将其添加到 `.cursor/skills/` 下。

请参考这些目录中的现有 skills 了解期望的结构。保持这些子集同步是手动的；如果你更新了它们，请在 PR 中注明。

### 翻译

翻译文件位于 `docs/` 下（例如 `docs/zh-CN`、`docs/zh-TW`、`docs/ja-JP`）。如果你更改了已翻译的 agents、commands 或 skills，请考虑更新相应的翻译文件，或提交一个 issue 以便维护者或翻译者可以更新它们。

---

## Pull Request 流程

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
## 概述
你在添加什么以及为什么。

## 类型
- [ ] Skill
- [ ] Agent
- [ ] Hook
- [ ] Command

## 测试
你是如何测试的。

## 检查清单
- [ ] 遵循格式指南
- [ ] 已通过 Claude Code 测试
- [ ] 不包含敏感信息（API 密钥、路径）
- [ ] 描述清晰
```

### 3. 审查流程

1. 维护者在 48 小时内审查
2. 如被要求，处理反馈
3. 批准后合并到 main

---

## 指南

### 应该做的
- 保持贡献专注且模块化
- 包含清晰的描述
- 提交前进行测试
- 遵循现有模式
- 记录依赖关系

### 不应该做的
- 包含敏感数据（API 密钥、令牌、路径）
- 添加过于复杂或小众的配置
- 提交未测试的贡献
- 创建已有功能的重复内容

---

## 文件命名

- 使用小写加连字符：`python-reviewer.md`
- 具有描述性：`tdd-workflow.md` 而不是 `workflow.md`
- 名称与文件名一致

---

## 有问题？

- **Issues：** [github.com/affaan-m/everything-claude-code/issues](https://github.com/affaan-m/everything-claude-code/issues)
- **X/Twitter：** [@affaanmustafa](https://x.com/affaanmustafa)

---

感谢你的贡献！让我们共同建设一个伟大的资源。
