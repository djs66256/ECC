# Everything Claude Code 精简指南

![页眉：Anthropic 黑客马拉松获胜者 - Claude Code 技巧与窍门](../../assets/images/shortform/00-header.png)

---

**我是 Claude Code 自 2 月实验性发布以来的活跃用户，并与 [@DRodriguezFX](https://x.com/DRodriguezFX) 一起使用 Claude Code 构建了 [zenith.chat](https://zenith.chat)，赢得了 Anthropic x Forum Ventures 黑客马拉松。**

以下是我经过 10 个月日常使用后的完整配置：技能 (skills)、钩子 (hooks)、子代理 (subagents)、MCP、插件 (plugins) 以及真正有效的内容。

---

## 技能与命令 (Skills & Commands)

技能 (Skills) 是主要的工作流界面。它们充当具有定义范围的工作流包：可复用的提示词、结构、支持文件和代码映射 (codemap)，当你需要特定的执行模式时。

在使用 Opus 4.5 完成长时间的编码会话后，想要清理死代码和散落的 .md 文件？执行 `/refactor-clean`。需要测试？执行 `/tdd`、`/e2e`、`/test-coverage`。这些斜杠命令入口很方便，但真正持久的单元是底层的技能。技能还可以包含代码映射 (codemap)——一种让 Claude 快速浏览代码库而不消耗上下文进行探索的方式。

![终端显示链式命令](../../assets/images/shortform/02-chaining-commands.jpeg)
*链式组合命令*

ECC 仍然提供 `commands/` 层，但最好将其视为迁移过程中遗留的斜杠命令兼容层。持久的逻辑应该放在技能中。

- **技能 (Skills)**：`~/.claude/skills/` - 工作流的规范定义
- **命令 (Commands)**：`~/.claude/commands/` - 遗留斜杠命令的填充层（当你还需要它们时）

```bash
# 技能结构示例
~/.claude/skills/
  pmx-guidelines.md      # 项目特定模式
  coding-standards.md    # 各语言最佳实践
  tdd-workflow/          # 多文件技能，含 SKILL.md
  security-review/       # 基于检查清单的技能
```

---

## 钩子 (Hooks)

钩子 (Hooks) 是基于事件的自动化程序，在特定事件触发时执行。与技能不同，它们局限于工具调用和生命周期事件。

**钩子类型：**

1. **PreToolUse** - 工具执行前（验证、提醒）
2. **PostToolUse** - 工具执行后（格式化、反馈循环）
3. **UserPromptSubmit** - 当您提交消息时
4. **Stop** - 当 Claude 完成响应时
5. **PreCompact** - 上下文压缩前
6. **Notification** - 权限请求

**示例：长时间运行命令前的 tmux 提醒**

```json
{
  "PreToolUse": [
    {
      "matcher": "tool == \"Bash\" && tool_input.command matches \"(npm|pnpm|yarn|cargo|pytest)\"",
      "hooks": [
        {
          "type": "command",
          "command": "if [ -z \"$TMUX\" ]; then echo '[Hook] 考虑使用 tmux 保持会话持久化' >&2; fi"
        }
      ]
    }
  ]
}
```

![PostToolUse 钩子反馈](../../assets/images/shortform/03-posttooluse-hook.png)
*在 Claude Code 中执行 PostToolUse 钩子时收到的反馈示例*

**专业建议：** 使用 `hookify` 插件以对话方式创建钩子，而不是手动编写 JSON。执行 `/hookify` 并描述你的需求。

---

## 子代理 (Subagents)

子代理 (Subagents) 是可供你的编排器（主 Claude）委托任务的进程，具有限定的作用范围。它们可以在后台或前台运行，释放主代理的上下文。

子代理与技能配合良好——能够执行你技能子集的子代理可以接受委托任务并自主使用这些技能。它们还可以通过特定的工具权限进行隔离。

```bash
# 子代理结构示例
~/.claude/agents/
  planner.md           # 功能实现规划
  architect.md         # 系统设计决策
  tdd-guide.md         # 测试驱动开发
  code-reviewer.md     # 质量/安全审查
  security-reviewer.md # 漏洞分析
  build-error-resolver.md
  e2e-runner.md
  refactor-cleaner.md
```

配置每个子代理允许的工具、MCP 和权限，以实现适当的作用域控制。

---

## 规则与记忆 (Rules & Memory)

你的 `.rules` 文件夹包含 Claude **必须始终**遵循的最佳实践 `.md` 文件。两种方式：

1. **单一 CLAUDE.md** - 所有内容放在一个文件中（用户级或项目级）
2. **规则文件夹** - 按关注点分组的模块化 `.md` 文件

```bash
~/.claude/rules/
  security.md      # 无硬编码密钥，验证输入
  coding-style.md  # 不可变性，文件组织
  testing.md       # TDD 工作流，80% 覆盖率
  git-workflow.md  # 提交格式，PR 流程
  agents.md        # 何时委托给子代理
  performance.md   # 模型选择，上下文管理
```

**规则示例：**

- 代码库中不使用表情符号
- 前端避免紫色调
- 部署前始终测试代码
- 优先使用模块化代码而非巨型文件
- 绝不提交 console.log

---

## MCP（模型上下文协议）

MCP (Model Context Protocol) 将 Claude 直接连接到外部服务。它们不是 API 的替代品——而是围绕 API 的提示词导向封装层，提供更大的信息导航灵活性。

**示例：** Supabase MCP 允许 Claude 获取特定数据，直接在数据源上执行 SQL，无需复制粘贴。数据库、部署平台等同理。

![Supabase MCP 列出表](../../assets/images/shortform/04-supabase-mcp.jpeg)
*Supabase MCP 示例，列出公共 schema 中的表*

**Claude 中的 Chrome：** 这是一个内置的 MCP 插件，允许 Claude 自主控制你的浏览器——点击查看功能运作方式。

**关键：上下文窗口管理**

对 MCP 要有选择性。我将所有 MCP 保留在用户配置中，但**禁用所有不使用的**。导航到 `/plugins` 并向下滚动，或执行 `/mcp`。

![/plugins 界面](../../assets/images/shortform/05-plugins-interface.jpeg)
*使用 /plugins 导航到 MCP，查看当前已安装的 MCP 及其状态*

启用过多工具时，压缩前的 200k 上下文窗口可能只剩下 70k。性能会显著下降。

**经验法则：** 配置 20-30 个 MCP，但保持启用少于 10 个 / 少于 80 个活动工具。

```bash
# 查看已启用的 MCP
/mcp

# 在 ~/.claude/settings.json 或当前仓库的 .mcp.json 中禁用未使用的
```

---

## 插件 (Plugins)

插件 (Plugins) 将工具打包以便于安装，省去繁琐的手动配置。一个插件可以是技能 (skill) + MCP 的组合，也可以是打包在一起的钩子/工具。

**安装插件：**

```bash
# 添加一个市场
# 来自 @mixedbread-ai 的 mgrep 插件
claude plugin marketplace add https://github.com/mixedbread-ai/mgrep

# 打开 Claude，执行 /plugins，找到新的市场，从中安装
```

![市场标签页显示 mgrep](../../assets/images/shortform/06-marketplaces-mgrep.jpeg)
*显示新安装的 Mixedbread-Grep 市场*

**LSP 插件** 如果你经常在编辑器之外运行 Claude Code，特别有用。语言服务器协议 (Language Server Protocol, LSP) 赋予 Claude 实时类型检查、跳转到定义和智能补全功能，无需打开 IDE。

```bash
# 已启用插件示例
typescript-lsp@claude-plugins-official  # TypeScript 智能支持
pyright-lsp@claude-plugins-official     # Python 类型检查
hookify@claude-plugins-official         # 对话式创建钩子
mgrep@Mixedbread-Grep                   # 比 ripgrep 更优秀的搜索
```

与 MCP 相同的警告——密切关注你的上下文窗口。

---

## 技巧与窍门

### 键盘快捷键

- `Ctrl+U` - 删除整行（比一直按退格键更快）
- `!` - bash 命令快速前缀
- `@` - 搜索文件
- `/` - 启动斜杠命令
- `Shift+Enter` - 多行输入
- `Tab` - 切换思考过程显示
- `Esc Esc` - 中断 Claude / 恢复代码

### 并行工作流

- **Fork** (`/fork`) - 分支对话以并行执行不重叠的任务，而不是排队发送消息
- **Git Worktrees** - 用于并行运行多个 Claude 实例而无冲突。每个 worktree 是一个独立的检出

```bash
git worktree add ../feature-branch feature-branch
# 现在在每个 worktree 中运行独立的 Claude 实例
```

### tmux 用于长时间运行命令

流式查看 Claude 执行的 bash 日志/进程：

```bash
tmux new -s dev
# Claude 在此执行命令，你可以断开并重新连接
tmux attach -t dev
```

### mgrep > grep

`mgrep` 是 ripgrep/grep 的重大改进。通过插件市场安装，然后使用 `/mgrep` 技能。支持本地和网络搜索。

```bash
mgrep "function handleSubmit"  # 本地搜索
mgrep --web "Next.js 15 app router changes"  # 网络搜索
```

### 其他有用命令

- `/rewind` - 回到之前的状态
- `/statusline` - 自定义显示分支、上下文百分比、待办事项
- `/checkpoints` - 文件级撤销点
- `/compact` - 手动触发上下文压缩

### 使用 GitHub Actions 的 CI/CD

在 PR 中配置代码审查与 GitHub Actions。配置后，Claude 可以自动审查 PR。

![Claude 机器人批准 PR](../../assets/images/shortform/08-github-pr-review.jpeg)
*Claude 批准一个 Bug 修复 PR*

### 沙箱模式 (Sandboxing)

对高风险操作使用沙箱模式——Claude 在受限环境中运行，不会影响你的实际系统。

---

## 关于编辑器 (Editors)

你对编辑器的选择会显著影响 Claude Code 的工作流。虽然 Claude Code 可以在任何终端中运行，但与功能强大的编辑器配合使用可以解锁实时文件跟踪、快速导航和集成命令执行。

### Zed（我的首选）

我使用 [Zed](https://zed.dev)——基于 Rust 编写，因此速度飞快。瞬间打开，处理大型代码库毫无压力，几乎不占用系统资源。

**为什么 Zed + Claude Code 是绝佳组合：**

- **速度** - 基于 Rust 的性能意味着当 Claude 快速编辑文件时不会出现延迟。你的编辑器能跟上节奏
- **代理面板集成** - Zed 的 Claude 集成让你在 Claude 编辑文件时实时追踪文件变化。在 Claude 引用的文件之间跳转，无需离开编辑器
- **CMD+Shift+R 命令面板** - 快速访问所有自定义斜杠命令、调试器、构建脚本，带搜索的 UI 界面
- **资源占用极小** - 在重负载操作期间不会与 Claude 争夺 RAM/CPU。运行 Opus 时这一点很重要
- **Vim 模式** - 如果你喜欢的话，完整的 vim 按键绑定

![Zed 编辑器带自定义命令](../../assets/images/shortform/09-zed-editor.jpeg)
*Zed 编辑器使用 CMD+Shift+R 打开自定义命令下拉菜单。追踪模式显示为右下角的准星图标。*

**编辑器无关的建议：**

1. **分屏** - 一侧是 Claude Code 终端，另一侧是编辑器
2. **Ctrl + G** - 在 Zed 中快速打开 Claude 正在处理的文件
3. **自动保存** - 启用自动保存，确保 Claude 读取的文件始终是最新的
4. **git 集成** - 使用编辑器的 git 功能在提交前审查 Claude 的更改
5. **文件监听器** - 大多数编辑器会自动重新加载修改过的文件，确认已启用

### VSCode / Cursor

也是一个可行的选择，与 Claude Code 配合良好。你可以使用终端模式，通过 `\ide` 启用 LSP 功能（现在与插件有些重叠）自动与编辑器同步。或者你可以选择与编辑器更深度集成、具有匹配 UI 的扩展版本。

![VS Code 的 Claude Code 扩展](../../assets/images/shortform/10-vscode-extension.jpeg)
*VS Code 扩展为 Claude Code 提供了原生图形界面，直接集成在你的 IDE 中。*

---

## 我的配置

### 插件

**已安装：**（通常我一次只启用其中 4-5 个）

```markdown
ralph-wiggum@claude-code-plugins       # 循环自动化
frontend-patterns@claude-code-plugins  # UI/UX 模式
commit-commands@claude-code-plugins    # Git 工作流
security-guidance@claude-code-plugins  # 安全检查
pr-review-toolkit@claude-code-plugins  # PR 自动化
typescript-lsp@claude-plugins-official # TypeScript 智能支持
hookify@claude-plugins-official        # 钩子创建
code-simplifier@claude-plugins-official
feature-dev@claude-code-plugins
explanatory-output-style@claude-code-plugins
code-review@claude-code-plugins
context7@claude-plugins-official       # 实时文档
pyright-lsp@claude-plugins-official    # Python 类型
mgrep@Mixedbread-Grep                  # 更优秀的搜索
```

### MCP 服务器

**已配置（用户级别）：**

```json
{
  "github": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-github"] },
  "firecrawl": { "command": "npx", "args": ["-y", "firecrawl-mcp"] },
  "supabase": {
    "command": "npx",
    "args": ["-y", "@supabase/mcp-server-supabase@latest", "--project-ref=YOUR_REF"]
  },
  "memory": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-memory"] },
  "sequential-thinking": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
  },
  "vercel": { "type": "http", "url": "https://mcp.vercel.com" },
  "railway": { "command": "npx", "args": ["-y", "@railway/mcp-server"] },
  "cloudflare-docs": { "type": "http", "url": "https://docs.mcp.cloudflare.com/mcp" },
  "cloudflare-workers-bindings": {
    "type": "http",
    "url": "https://bindings.mcp.cloudflare.com/mcp"
  },
  "clickhouse": { "type": "http", "url": "https://mcp.clickhouse.cloud/mcp" },
  "AbletonMCP": { "command": "uvx", "args": ["ableton-mcp"] },
  "magic": { "command": "npx", "args": ["-y", "@magicuidesign/mcp@latest"] }
}
```

这是关键——我配置了 14 个 MCP，但每个项目只启用 ~5-6 个。保持上下文窗口健康。

### 关键钩子

```json
{
  "PreToolUse": [
    { "matcher": "npm|pnpm|yarn|cargo|pytest", "hooks": ["tmux 提醒"] },
    { "matcher": "Write && .md file", "hooks": ["除非是 README/CLAUDE 否则阻止"] },
    { "matcher": "git push", "hooks": ["打开编辑器进行审查"] }
  ],
  "PostToolUse": [
    { "matcher": "Edit && .ts/.tsx/.js/.jsx", "hooks": ["prettier --write"] },
    { "matcher": "Edit && .ts/.tsx", "hooks": ["tsc --noEmit"] },
    { "matcher": "Edit", "hooks": ["console.log 警告"] }
  ],
  "Stop": [
    { "matcher": "*", "hooks": ["检查已修改文件中是否有 console.log"] }
  ]
}
```

### 自定义状态行

显示用户、目录、带修改指示的 git 分支、剩余上下文百分比、模型、时间和待办事项计数：

![自定义状态行](../../assets/images/shortform/11-statusline.jpeg)
*在我的 Mac 根目录下的 statusline 示例*

```
affoon:~ ctx:65% Opus 4.5 19:52
▌▌ plan mode on (shift+tab to cycle)
```

### 规则结构

```
~/.claude/rules/
  security.md      # 强制性安全检查
  coding-style.md  # 不可变性，文件大小限制
  testing.md       # TDD，80% 覆盖率
  git-workflow.md  # 常规提交
  agents.md        # 子代理委托规则
  patterns.md      # API 响应格式
  performance.md   # 模型选择（Haiku vs Sonnet vs Opus）
  hooks.md         # 钩子文档
```

### 子代理

```
~/.claude/agents/
  planner.md           # 分解功能
  architect.md         # 系统设计
  tdd-guide.md         # 先写测试
  code-reviewer.md     # 质量审查
  security-reviewer.md # 漏洞分析
  build-error-resolver.md
  e2e-runner.md        # 使用 Playwright 进行测试
  refactor-cleaner.md  # 死代码清理
  doc-updater.md       # 保持文档同步
```

---

## 关键结论

1. **不要过度复杂化** - 把配置当作微调，而非架构设计
2. **上下文窗口很宝贵** - 禁用在未使用的 MCP 和插件
3. **并行执行** - 分支对话，使用 git worktrees
4. **自动化重复性工作** - 使用钩子进行格式化、代码检查、提醒
5. **限定子代理的作用域** - 有限的工具 = 专注的执行

---

## 参考资料

- [插件参考](https://code.claude.com/docs/en/plugins-reference)
- [钩子文档](https://code.claude.com/docs/en/hooks)
- [检查点](https://code.claude.com/docs/en/checkpointing)
- [交互模式](https://code.claude.com/docs/en/interactive-mode)
- [记忆系统](https://code.claude.com/docs/en/memory)
- [子代理](https://code.claude.com/docs/en/sub-agents)
- [MCP 概述](https://code.claude.com/docs/en/mcp-overview)

---

**注意：** 这只是细节的一个子集。请参阅 [完整指南](./the-longform-guide.md) 了解高级模式。

---

*我在纽约的 Anthropic x Forum Ventures 黑客马拉松中，使用 [@DRodriguezFX](https://x.com/DRodriguezFX) 构建 [zenith.chat](https://zenith.chat) 赢得了比赛。*
