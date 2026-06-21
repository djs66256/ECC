---
translated_from: CONTRIBUTING.md
translated_at: 2026-06-21
---

# 为 Everything Claude Code 做贡献

感谢您愿意贡献！本仓库是面向 Claude Code 用户的社区资源。

## 目录

- [我们寻找的贡献](#我们寻找的贡献)
- [快速开始](#快速开始)
- [贡献 Skill](#贡献-skill)
- [Skill 改编政策](#skill-改编政策)
- [贡献 Agent](#贡献-agent)
- [贡献 Hook](#贡献-hook)
- [贡献 Command](#贡献-command)
- [MCP 与文档（例如 Context7）](#mcp-与文档例如-context7)
- [跨平台与翻译](#跨平台与翻译)
- [Pull Request 流程](#pull-request-流程)

---

## 我们寻找的贡献

### Agent（代理）
能妥善处理特定任务的新代理：
- 语言特定的审查者（Python、Go、Rust）
- 框架专家（Django、Rails、Laravel、Spring）
- DevOps 专家（Kubernetes、Terraform、CI/CD）
- 领域专家（ML 流水线、数据工程、移动端）

### Skill（技能）
工作流定义与领域知识：
- 语言最佳实践
- 框架模式
- 测试策略
- 架构指南

### Hook（钩子）
有用的自动化功能：
- 代码检查/格式化钩子
- 安全检查
- 验证钩子
- 通知钩子

### Command（命令）
调用有用工作流的斜杠命令：
- 部署命令
- 测试命令
- 代码生成命令

---

## 快速开始

```bash
# 1. Fork 并克隆
gh repo fork affaan-m/ECC --clone
cd ECC

# 2. 创建分支
git checkout -b feat/my-contribution

# 3. 添加您的贡献（参见下方各小节）

# 4. 本地测试
cp -r skills/my-skill ~/.claude/skills/  # 针对 skill
# 然后在 Claude Code 中测试

# 5. 提交 PR
git add . && git commit -m "feat: add my-skill" && git push -u origin feat/my-contribution
```

---

## 贡献 Skill

Skill 是 Claude Code 根据上下文加载的知识模块。

> **综合指南：** 有关创建有效 Skill 的详细指导，请参阅 [Skill 开发指南](docs/SKILL-DEVELOPMENT-GUIDE.md)。其中涵盖：
> - Skill 架构与分类
> - 通过示例编写有效内容
> - 最佳实践与常见模式
> - 测试与验证
> - 完整示例集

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
description: 在技能列表中显示的简短描述，用于自动激活
origin: ECC
---

# 您的 Skill 标题

本技能涵盖内容的简要概述。

## 何时激活

描述 Claude 应使用本技能的场景。这对自动激活至关重要。

## 核心概念

解释关键模式与指南。

## 代码示例

\`\`\`typescript
// 包含实用、经过测试的示例
function example() {
  // 注释完善的代码
}
\`\`\`

## 反模式

通过示例展示不应做的做法。

## 最佳实践

- 可操作的指南
- 该做的与不该做的
- 需避免的常见陷阱

## 相关技能

链接到互补技能（例如 `related-skill-1`、`related-skill-2`）。
```

### Skill 分类

| 分类 | 用途 | 示例 |
|----------|---------|----------|
| **语言标准 (Language Standards)** | 惯用法、约定、最佳实践 | `python-patterns`、`golang-patterns` |
| **框架模式 (Framework Patterns)** | 特定框架的指导 | `django-patterns`、`nextjs-patterns` |
| **工作流 (Workflow)** | 分步流程 | `tdd-workflow`、`refactoring-workflow` |
| **领域知识 (Domain Knowledge)** | 专业领域 | `security-review`、`api-design` |
| **工具集成 (Tool Integration)** | 工具/库使用 | `docker-patterns`、`supabase-patterns` |
| **模板 (Template)** | 项目特定的技能模板 | `docs/examples/project-guidelines-template.md` |

### Skill 改编政策

如果您从其他仓库、插件、平台或个人提示包移植想法，请在提交 PR 前阅读 [Skill 改编政策](docs/skill-adaptation-policy.md)。

简要版本：

- 复制的是底层思想，而非外部产品的身份标识
- 当 ECC 实质性更改或扩展技能覆盖面时，需重命名该 skill
- 优先使用 ECC 原生的规则、技能、脚本和 MCP，而非新增默认的第三方依赖
- 不要发布其主要价值是让用户安装未经审查的包的工具

### Skill 清单

- [ ] 聚焦于一个领域/技术（不宜过宽）
- [ ] 包含"何时激活"部分以便自动激活
- [ ] 包含实用、可直接复制的代码示例
- [ ] 展示反模式（不应做的做法）
- [ ] 少于 500 行（最多 800 行）
- [ ] 使用清晰的章节标题
- [ ] 已在 Claude Code 中测试
- [ ] 链接到相关技能
- [ ] 不包含敏感数据（API 密钥、令牌、路径）
- [ ] Frontmatter 中的 `name:` 与目录名一致
- [ ] Frontmatter 中的 `description:` 使用内联字符串或折叠（`>`）标量——不要使用字面量块（`|`、`|-` 或 `|+`），因为后者会保留内部换行，破坏扁平表格渲染器

### 示例 Skill

| Skill | 分类 | 用途 |
|-------|----------|---------|
| `coding-standards/` | 语言标准 (Language Standards) | TypeScript/JavaScript 模式 |
| `frontend-patterns/` | 框架模式 (Framework Patterns) | React 和 Next.js 最佳实践 |
| `backend-patterns/` | 框架模式 (Framework Patterns) | API 和数据库模式 |
| `security-review/` | 领域知识 (Domain Knowledge) | 安全检查清单 |
| `tdd-workflow/` | 工作流 (Workflow) | 测试驱动开发流程 |
| `docs/examples/project-guidelines-template.md` | 模板 (Template) | 项目特定技能模板 |

---

## 贡献 Agent

Agent 是通过 Task 工具调用的专业助手。

### 文件位置

```
agents/your-agent-name.md
```

### Agent 模板

```markdown
---
name: your-agent-name
description: 本代理的职责以及 Claude 何时应调用它。请具体描述！
tools: ["Read", "Write", "Edit", "Bash", "Grep", "Glob"]
model: sonnet
---

您是一名 [角色] 专家。

## 您的职责

- 主要职责
- 次要职责
- 不做的事项（边界）

## 工作流

### 步骤 1：理解
您处理任务的方式。

### 步骤 2：执行
您执行工作的方式。

### 步骤 3：验证
您验证结果的方式。

## 输出格式

您返回给用户的内容。

## 示例

### 示例：[场景]
输入：[用户提供的内容]
操作：[您的操作]
输出：[您返回的内容]
```

### Agent 字段

| 字段 | 描述 | 选项 |
|-------|-------------|---------|
| `name` | 小写、连字符分隔 | `code-reviewer` |
| `description` | 用于决定何时调用 | 请具体描述！ |
| `tools` | 仅包含所需工具 | `Read, Write, Edit, Bash, Grep, Glob, WebFetch, Task`，或 MCP 工具名称（例如 `mcp__context7__resolve-library-id`、`mcp__context7__query-docs`），当代理使用 MCP 时 |
| `model` | 复杂程度 | `haiku`（简单）、`sonnet`（编码）、`opus`（复杂） |

### 示例 Agent

| Agent | 用途 |
|-------|---------|
| `tdd-guide.md` | 测试驱动开发 |
| `code-reviewer.md` | 代码审查 |
| `security-reviewer.md` | 安全扫描 |
| `build-error-resolver.md` | 修复构建错误 |

---

## 贡献 Hook

Hook 是由 Claude Code 事件触发的自动行为。

### 文件位置

```
hooks/hooks.json
```

### Hook 类型

| 类型 | 触发时机 | 使用场景 |
|------|---------|----------|
| `PreToolUse` | 工具运行前 | 验证、警告、阻止 |
| `PostToolUse` | 工具运行后 | 格式化、检查、通知 |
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
            "command": "echo '[Hook] BLOCKED: Dangerous command' && exit 1"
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

### Hook 示例

```json
// 阻止在 tmux 之外启动开发服务器
{
  "matcher": "tool == \"Bash\" && tool_input.command matches \"npm run dev\"",
  "hooks": [{"type": "command", "command": "echo '请在 tmux 中运行开发服务器' && exit 1"}],
  "description": "确保开发服务器在 tmux 中运行"
}

// 编辑 TypeScript 后自动格式化
{
  "matcher": "tool == \"Edit\" && tool_input.file_path matches "\\.tsx?$\"",
  "hooks": [{"type": "command", "command": "npx prettier --write \"$file_path\""}],
  "description": "编辑后格式化 TypeScript 文件"
}

// git push 前发出警告
{
  "matcher": "tool == \"Bash\" && tool_input.command matches \"git push\"",
  "hooks": [{"type": "command", "command": "echo '[Hook] 推送前请审查变更'"}],
  "description": "推送前提醒审查"
}
```

### Hook 清单

- [ ] Matcher 具有针对性（不过于宽泛）
- [ ] 包含清晰的错误/信息提示
- [ ] 使用正确的退出码（`exit 1` 阻止，`exit 0` 允许）
- [ ] 经过充分测试
- [ ] 包含描述

---

## 贡献 Command

Command 是用户通过 `/command-name` 调用的操作。

### 文件位置

```
commands/your-command.md
```

### Command 模板

```markdown
---
description: 在 /help 中显示的简短描述
---

# Command 名称

## 用途

本命令的功能。

## 用法

\`\`\`
/your-command [args]
\`\`\`

## 工作流

1. 第一步
2. 第二步
3. 最后一步

## 输出

用户收到的内容。
```

### 示例 Command

| Command | 用途 |
|---------|---------|
| `commit.md` | 创建 git 提交 |
| `code-review.md` | 审查代码变更 |
| `tdd.md` | TDD 工作流 |
| `e2e.md` | E2E 测试 |

---

## MCP 与文档（例如 Context7）

Skill 和 Agent 可以使用 **MCP（模型上下文协议）** 工具来获取最新数据，而不仅依赖训练数据。这对文档尤其有用。

- **Context7** 是一个 MCP 服务器，提供 `resolve-library-id` 和 `query-docs` 功能。当用户询问关于库、框架或 API 的问题时使用它，以便答案反映最新的文档和代码示例。
- 在贡献依赖实时文档（例如安装配置、API 用法）的 **skill** 时，描述如何使用相关的 MCP 工具（例如解析库 ID，然后查询文档），并指向 `documentation-lookup` skill 或 Context7 作为模式。
- 在贡献回答文档/API 问题的 **agent** 时，在 agent 的 tools 中包含 Context7 MCP 工具名称（例如 `mcp__context7__resolve-library-id`、`mcp__context7__query-docs`），并记录解析到查询的工作流。
- **mcp-configs/mcp-servers.json** 包含一个 Context7 条目；用户在其平台（例如 Claude Code、Cursor）中启用它即可使用文档查找技能（位于 `skills/documentation-lookup/`）和 `/docs` 命令。

---

## 跨平台与翻译

### Skill 子集（Codex 和 Cursor）

ECC 为其他平台提供 skill 子集：

- **Codex：** `.agents/skills/` —— 在 `agents/openai.yaml` 中列出的技能会被 Codex 加载。
- **Cursor：** `.cursor/skills/` —— 为 Cursor 打包的部分技能子集。

当您 **添加一个新 skill**，且该技能应在 Codex 或 Cursor 上可用时：

1. 照常在 `skills/your-skill-name/` 下添加该技能。
2. 如果它应在 **Codex** 上可用，将其添加到 `.agents/skills/`（复制 skill 目录或添加引用），并在必要时确保它在 `agents/openai.yaml` 中被引用。
3. 如果它应在 **Cursor** 上可用，按照 Cursor 的布局将其添加到 `.cursor/skills/`。

查看这些目录中已有技能以了解预期结构。保持这些子集同步需要手动操作；如果您更新了它们，请在 PR 中说明。

### 翻译

翻译文件位于 `docs/` 目录下（例如 `docs/zh-CN`、`docs/zh-TW`、`docs/ja-JP`）。如果您更改了已有翻译版本的 agent、command 或 skill，请考虑更新相应的翻译文件或提交一个 issue，以便维护者或翻译人员对其进行更新。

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
## 摘要
您添加的内容及其原因。

## 类型
- [ ] Skill
- [ ] Agent
- [ ] Hook
- [ ] Command

## 测试
您如何测试此内容。

## 清单
- [ ] 遵循格式指南
- [ ] 已在 Claude Code 中测试
- [ ] 不包含敏感信息（API 密钥、路径）
- [ ] 清晰的描述
```

### 3. 审查流程

1. 维护者在 48 小时内进行审查
2. 如有反馈，予以响应
3. 批准后合并到主分支

---

## 指南

### 应做的
- 保持贡献聚焦且模块化
- 包含清晰的描述
- 提交前进行测试
- 遵循现有模式
- 记录依赖关系

### 不应做的
- 包含敏感数据（API 密钥、令牌、路径）
- 添加过于复杂或小众的配置
- 提交未经测试的贡献
- 创建已有功能的重复内容

---

## 文件命名

- 使用小写字母和连字符：`python-reviewer.md`
- 名称要有描述性：`tdd-workflow.md` 而非 `workflow.md`
- 名称与文件名匹配

---

## 有问题？

- **Issues：** [github.com/affaan-m/ECC/issues](https://github.com/affaan-m/ECC/issues)
- **X/Twitter：** [@affaanmustafa](https://x.com/affaanmustafa)

---

感谢您的贡献！让我们一起构建一个优秀的资源库。
