# 为 Everything Claude Code 做出贡献

感谢您对贡献的关注！本仓库是面向 Claude Code 用户的社区资源。

## 目录

- [我们寻找什么](#我们寻找什么)
- [快速开始](#快速开始)
- [贡献技能 (Skill)](#贡献技能-skill)
- [贡献代理 (Agent)](#贡献代理-agent)
- [贡献钩子 (Hook)](#贡献钩子-hook)
- [贡献命令 (Command)](#贡献命令-command)
- [Pull Request 流程](#pull-request-流程)

---

## 我们寻找什么

### 代理 (Agent)
能够出色处理特定任务的新的代理：
- 语言专项审查员 (Python, Go, Rust)
- 框架专家 (Django, Rails, Laravel, Spring)
- DevOps 专家 (Kubernetes, Terraform, CI/CD)
- 领域专家 (ML 流水线、数据工程、移动端)

### 技能 (Skill)
工作流定义与领域知识：
- 语言最佳实践
- 框架模式
- 测试策略
- 架构指南

### 钩子 (Hook)
有用的自动化：
- 代码检查/格式化钩子
- 安全检查
- 验证钩子
- 通知钩子

### 命令 (Command)
调用有用工作流的斜杠命令：
- 部署命令
- 测试命令
- 代码生成命令

---

## 快速开始

```bash
# 1. 复刻 (Fork) 并克隆
gh repo fork affaan-m/everything-claude-code --clone
cd everything-claude-code

# 2. 创建分支
git checkout -b feat/my-contribution

# 3. 添加贡献内容（请参考下方章节）

# 4. 本地测试
cp -r skills/my-skill ~/.claude/skills/  # 如果是技能
# 然后用 Claude Code 进行测试

# 5. 提交 PR
git add . && git commit -m "feat: add my-skill" && git push -u origin feat/my-contribution
```

---

## 贡献技能 (Skill)

技能是 Claude Code 根据上下文加载的知识模块。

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
description: 显示在技能列表中的简短描述
origin: ECC
---

# 技能标题

关于该技能所涵盖内容的简要概述。

## 核心概念

介绍主要模式和指南。

## 代码示例

```typescript
// 包含实用且经过测试的示例
function example() {
  // 注释清晰的代码
}
```

## 最佳实践

- 可执行的指南
- 应做与不应做
- 避免常见错误

## 使用时机

描述该技能适用的场景。
```

### 技能检查清单

- [ ] 专注于一个领域/技术
- [ ] 包含实用的代码示例
- [ ] 不超过 500 行
- [ ] 使用清晰的章节标题
- [ ] 已在 Claude Code 中完成测试

### 技能示例

| 技能 | 用途 |
|------|------|
| `coding-standards/` | TypeScript/JavaScript 模式 |
| `frontend-patterns/` | React 与 Next.js 最佳实践 |
| `backend-patterns/` | API 与数据库模式 |
| `security-review/` | 安全检查清单 |

---

## 贡献代理 (Agent)

代理是通过 Task 工具调用的专业助手。

### 文件位置

```
agents/your-agent-name.md
```

### 代理模板

```markdown
---
name: your-agent-name
description: 描述该代理的职责以及 Claude 何时调用它。请具体说明！
tools: ["Read", "Write", "Edit", "Bash", "Grep", "Glob"]
model: sonnet
---

您是 [角色] 专家。

## 角色

- 主要职责
- 次要职责
- 不做的事（边界）

## 工作流

### 第一步：理解
如何着手处理任务。

### 第二步：执行
如何完成任务。

### 第三步：验证
如何验证结果。

## 输出格式

向用户返回的内容。

## 示例

### 示例：[场景]
输入：[用户提供的内容]
行为：[执行的操作]
输出：[返回的内容]
```

### 代理字段

| 字段 | 说明 | 选项 |
|------|------|------|
| `name` | 小写，连字符连接 | `code-reviewer` |
| `description` | 用于决定何时调用 | 请具体说明！ |
| `tools` | 仅包含必要的工具 | `Read, Write, Edit, Bash, Grep, Glob, WebFetch, Task` |
| `model` | 复杂度级别 | `haiku`（简单）、`sonnet`（编码）、`opus`（复杂） |

### 代理示例

| 代理 | 用途 |
|----------|------|
| `tdd-guide.md` | 测试驱动开发 |
| `code-reviewer.md` | 代码审查 |
| `security-reviewer.md` | 安全审查 |
| `build-error-resolver.md` | 构建错误修复 |

---

## 贡献钩子 (Hook)

钩子是由 Claude Code 事件触发的自动行为。

### 文件位置

```
hooks/hooks.json
```

### 钩子类型

| 类型 | 触发时机 | 使用场景 |
|------|-----------|----------|
| `PreToolUse` | 工具执行前 | 验证、警告、拦截 |
| `PostToolUse` | 工具执行后 | 格式化、检查、通知 |
| `SessionStart` | 会话开始时 | 加载上下文 |
| `Stop` | 会话结束时 | 清理、审计 |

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
        "description": "阻止危险 rm 命令"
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

### 钩子示例

```json
// 阻止在 tmux 外启动开发服务器
{
  "matcher": "tool == \"Bash\" && tool_input.command matches \"npm run dev\"",
  "hooks": [{"type": "command", "command": "echo '请使用 tmux 运行开发服务器' && exit 1"}],
  "description": "强制在 tmux 中运行 dev 服务器"
}

// TypeScript 编辑后自动格式化
{
  "matcher": "tool == \"Edit\" && tool_input.file_path matches \"\\.tsx?$\"",
  "hooks": [{"type": "command", "command": "npx prettier --write \"$file_path\""}],
  "description": "编辑 TypeScript 文件后格式化"
}

// git push 前警告
{
  "matcher": "tool == \"Bash\" && tool_input.command matches \"git push\"",
  "hooks": [{"type": "command", "command": "echo '[Hook] 推送前请重新检查变更内容'"}],
  "description": "推送前提醒审查"
}
```

### 钩子检查清单

- [ ] Matcher 要具体（不要太宽泛）
- [ ] 包含清晰的错误/信息提示
- [ ] 使用正确的退出码（`exit 1` 为拦截，`exit 0` 为允许）
- [ ] 经过充分测试
- [ ] 包含说明

---

## 贡献命令 (Command)

命令是用户通过 `/command-name` 调用的操作。

### 文件位置

```
commands/your-command.md
```

### 命令模板

```markdown
---
description: 显示在 /help 中的简短描述
---

# 命令名称

## 目的

该命令执行的操作。

## 用法

```
/your-command [args]
```

## 工作流

1. 第一步
2. 第二步
3. 最后一步

## 输出

用户获得的结果。
```

### 命令示例

| 命令 | 用途 |
|--------|------|
| `commit.md` | 创建 Git 提交 |
| `code-review.md` | 审查代码变更 |
| `tdd.md` | TDD 工作流 |
| `e2e.md` | E2E 测试 |

---

## 跨平台与翻译

### 技能子集 (Codex 及 Cursor)

ECC 也为其他平台提供技能子集：

- **Codex:** `.agents/skills/` — 列在 `agents/openai.yaml` 中的技能会在 Codex 中加载。
- **Cursor:** `.cursor/skills/` — 为 Cursor 提供了单独的技能子集。

如果您添加了**新技能**且需要在 Codex 或 Cursor 中也提供：

1. 首先在 `skills/your-skill-name/` 下将其添加为常规的 ECC 技能。
2. 如果也要在 **Codex** 中提供，则将其反映到 `.agents/skills/` 中，如有必要也添加到 `agents/openai.yaml` 的引用中。
3. 如果也要在 **Cursor** 中提供，则按照 Cursor 的布局在 `.cursor/skills/` 下添加。

请先检查现有目录的结构，然后遵循相同的模式。此子集同步为手动操作，因此建议在 PR 说明中注明是否已同步。

### 翻译

翻译文档位于 `docs/` 下。例如：`docs/zh-CN`、`docs/zh-TW`、`docs/ja-JP`。

如果您修改了翻译后的代理、命令或技能：

- 请同步更新对应的翻译文件，或
- 创建 issue，以便维护者/翻译者后续跟进处理。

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

### 2. PR 说明

```markdown
## 摘要
添加了什么以及为什么需要。

## 类型
- [ ] 技能
- [ ] 代理
- [ ] 钩子
- [ ] 命令

## 测试
如何进行的测试。

## 检查清单
- [ ] 符合格式指南
- [ ] 已在 Claude Code 中完成测试
- [ ] 不含敏感信息（API 密钥、路径）
- [ ] 包含清晰的说明
```

### 3. 审查流程

1. 维护者在 48 小时内进行审查
2. 如有反馈则进行修改
3. 批准后合并到 main 分支

---

## 指南

### 应做事项
- 保持贡献专注且模块化
- 包含清晰的说明
- 提交前进行测试
- 遵循现有模式
- 记录依赖关系

### 不应做事项
- 包含敏感数据（API 密钥、令牌、路径）
- 添加过于复杂或特化的配置
- 提交未经测试的贡献
- 创建与现有功能重复的内容

---

## 文件命名规则

- 使用小写加连字符：`python-reviewer.md`
- 命名要有描述性：使用 `tdd-workflow.md` 而非 `workflow.md`
- 保持 name 与文件名一致

---

## 有疑问吗？

- **Issue:** [github.com/affaan-m/everything-claude-code/issues](https://github.com/affaan-m/everything-claude-code/issues)
- **X/Twitter:** [@affaanmustafa](https://x.com/affaanmustafa)

---

感谢您的贡献！让我们一起打造优秀的资源。
