# Claude Code 快速指南 (Shortform Guide)

![头部：Anthropic 黑客马拉松获奖者 - Claude Code 技巧与窍门](../assets/images/shortform/00-header.png)

---

**自二月份实验性上线以来，我一直是 Claude Code 的狂热用户，并与 [@DRodriguezFX](https://x.com/DRodriguezFX) 合作，完全使用 Claude Code 构建了 [zenith.chat](https://zenith.chat) 项目，赢得了 Anthropic x Forum Ventures 黑客马拉松。**

以下是我经过 10 个月日常使用后的完整配置：技能 (Skill)、钩子 (Hook)、子代理 (Subagent)、MCP（模型上下文协议, Model Context Protocol）、插件 (Plugin) 以及真正实用的功能。

---

## 技能 (Skill) 与命令 (Command)

技能 (Skill) 就像限定在特定范围和 workflow 中的规则一样工作。当你需要执行特定 workflow 时，它们充当 prompt 的快捷方式。

想在用 Opus 4.5 完成长时间编码后清理死代码和散落的 .md 文件？运行 `/refactor-clean`。需要测试？运行 `/tdd`、`/e2e`、`/test-coverage`。技能还可以包含代码地图 (codemap) —— 这是一种让 Claude 快速在代码库中导航而无需将上下文浪费在探索上的方法。

![显示链式命令的终端](../assets/images/shortform/02-chaining-commands.jpeg)
*命令链式调用 (Command Chaining)*

命令 (Command) 是通过斜杠命令 (slash command) 执行的技能。两者有重叠，但存储方式不同：

- **技能 (Skill)**：`~/.claude/skills/` —— 更广泛的 workflow 定义
- **命令 (Command)**：`~/.claude/commands/` —— 可快速执行的 prompt

```bash
# 技能结构示例
~/.claude/skills/
  pmx-guidelines.md      # 项目特定模式
  coding-standards.md    # 语言特定最佳实践
  tdd-workflow/          # 含 README.md 的多文件技能
  security-review/       # 基于检查清单的技能
```

---

## 钩子 (Hook)

钩子 (Hook) 是在特定事件时触发的自动化机制。与技能不同，它们局限于工具调用和生命周期事件。

**钩子类型：**

1. **PreToolUse** —— 在工具执行之前（验证、提醒）
2. **PostToolUse** —— 在工具完成后（格式化、反馈循环）
3. **UserPromptSubmit** —— 当您发送消息时
4. **Stop** —— 当 Claude 响应完毕时
5. **PreCompact** —— 在上下文压缩之前
6. **Notification** —— 权限请求

**示例：长时间运行的命令前显示 tmux 提醒**

```json
{
  "PreToolUse": [
    {
      "matcher": "tool == \"Bash\" && tool_input.command matches \"(npm|pnpm|yarn|cargo|pytest)\"",
      "hooks": [
        {
          "type": "command",
          "command": "if [ -z \"$TMUX\" ]; then echo '[Hook] Consider tmux for session persistence' >&2; fi"
        }
      ]
    }
  ]
}
```

![PostToolUse 钩子反馈](../assets/images/shortform/03-posttooluse-hook.png)
*PostToolUse 钩子运行时在 Claude Code 中收到的反馈示例*

**专业提示：** 与其手动编写 JSON，不如使用 `hookify` 插件通过对话创建钩子。运行 `/hookify` 并描述你的需求。

---

## 子代理 (Subagent)

子代理 (Subagent) 是主 Claude（编排器, orchestrator）可以在有限范围内委派任务的进程。它们可以在后台或前台运行，从而释放主代理的上下文。

子代理与技能配合得很好 —— 你可以将任务委派给一个能够执行技能子集并自主使用这些技能的子代理。它们还可以通过特定的工具权限进行沙箱化。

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

为每个子代理配置允许的工具、MCP 和权限，以确保适当的范围界定。

---

## 规则 (Rule) 与记忆 (Memory)

你的 `.rules` 文件夹存放的是 Claude 必须始终遵守的最佳实践 `.md` 文件。两种方式：

1. **单一 CLAUDE.md** —— 所有内容在一个文件中（用户或项目级别）
2. **规则文件夹 (Rules Folder)** —— 按关注点分组的模块化 `.md` 文件

```bash
~/.claude/rules/
  security.md      # 无硬编码密钥，验证输入
  coding-style.md  # 不可变性，文件组织
  testing.md       # TDD workflow，80% 覆盖率
  git-workflow.md  # 提交格式，PR 流程
  agents.md        # 何时委派给子代理
  performance.md   # 模型选择，上下文管理
```

**规则示例：**

- 代码库中不使用 emoji
- 前端避免紫色调
- 在部署代码前始终进行测试
- 优先使用模块化代码而非巨型文件
- 绝不提交带有 console.log 的代码

---

## MCP（模型上下文协议, Model Context Protocol）

MCP（模型上下文协议）将 Claude 直接连接到外部服务。它并非替代 API —— 而是围绕 API 的一个基于 prompt 的包装器，提供更灵活的信息导航方式。

**示例：** Supabase MCP 允许 Claude 直接拉取特定数据并执行 SQL，无需复制粘贴即可直接在上游运行。数据库、部署平台等同样适用。

![Supabase MCP 列出表](../assets/images/shortform/04-supabase-mcp.jpeg)
*Supabase MCP 在 public 模式下列出表的示例*

**Claude 中的 Chrome：** 一个内置的插件 MCP，允许 Claude 自主控制你的浏览器 —— 点击查看事物如何工作。

**关键：上下文窗口 (Context Window) 管理**

对 MCP 要有所选择。我将所有 MCP 保留在用户配置中，但 **禁用所有未使用的 MCP**。前往 `/plugins` 并向下滚动，或运行 `/mcp`。

![/plugins 界面](../assets/images/shortform/05-plugins-interface.jpeg)
*使用 /plugins 查看当前加载了哪些 MCP 及其状态*

如果你激活了太多工具，压缩前的 200k 上下文窗口可能只剩下 70k。性能会显著下降。

**经验法则：** 在配置中保留 20-30 个 MCP，但保持激活的少于 10 个 / 活跃工具少于 80 个。

```bash
# 检查激活的 MCP
/mcp

# 在 ~/.claude.json 中的 projects.disabledMcpServers 下禁用未使用的 MCP
```

---

## 插件 (Plugin)

插件 (Plugin) 将工具打包以便于安装，免去繁琐的手动设置。一个插件可以是一个技能 + MCP 的组合，或是打包在一起的钩子/工具。

**安装插件：**

```bash
# 添加一个 marketplace
# @mixedbread-ai 的 mgrep 插件
claude plugin marketplace add https://github.com/mixedbread-ai/mgrep

# 打开 Claude，运行 /plugins，找到新的 marketplace，从中安装
```

![Marketplaces 选项卡显示 mgrep](../assets/images/shortform/06-marketplaces-mgrep.jpeg)
*显示新安装的 Mixedbread-Grep marketplace*

**LSP（语言服务器协议, Language Server Protocol）插件** 在你经常在编辑器之外运行 Claude Code 时尤其有用。语言服务器协议 (LSP) 让 Claude 无需打开 IDE 即可获得实时的类型检查、跳转到定义和智能补全。

```bash
# 已激活的插件示例
typescript-lsp@claude-plugins-official  # TypeScript 智能
pyright-lsp@claude-plugins-official     # Python 类型检查
hookify@claude-plugins-official         # 通过对话创建钩子
mgrep@Mixedbread-Grep                   # 比 ripgrep 更好的搜索
```

与 MCP 同样的警告 —— 注意你的上下文窗口。

---

## 技巧与窍门 (Tips and Tricks)

### 键盘快捷键 (Keyboard Shortcuts)

- `Ctrl+U` —— 删除整行（比反复按退格键更快）
- `!` —— 快速 bash 命令前缀
- `@` —— 文件搜索
- `/` —— 启动斜杠命令
- `Shift+Enter` —— 多行输入
- `Tab` —— 切换思考视图
- `Esc Esc` —— 中断 Claude / 恢复代码

### 并行工作流 (Parallel Workflows)

- **分支 (Fork)** (`/fork`) —— 用 fork 对话代替排队发消息来并行处理不冲突的任务
- **Git 工作树 (Git Worktree)** —— 用于并行运行 Claude 的重叠工作，不会产生冲突。每个工作树 (worktree) 是一个独立的检出

```bash
git worktree add ../feature-branch feature-branch
# 现在在每个 worktree 中运行独立的 Claude 实例
```

### 长时间运行命令使用 tmux

流式传输并监控 Claude 运行的日志/bash 进程：

<https://github.com/user-attachments/assets/shortform/07-tmux-video.mp4>

```bash
tmux new -s dev
# Claude 在此运行命令，你可以断开并重新连接
tmux attach -t dev
```

### mgrep > grep

`mgrep` 是对 ripgrep/grep 的重大改进。通过插件 marketplace 安装，然后使用 `/mgrep` 技能。同时支持本地搜索和网络搜索。

```bash
mgrep "function handleSubmit"  # 本地搜索
mgrep --web "Next.js 15 app router changes"  # 网络搜索
```

### 其他实用命令

- `/rewind` —— 回到之前的状态
- `/statusline` —— 自定义显示分支、上下文百分比、待办事项等
- `/checkpoints` —— 文件级别的回滚点
- `/compact` —— 手动触发上下文压缩

### GitHub Actions CI/CD

在你的 PR 中使用 GitHub Actions 进行代码审查。Claude 配置好后可以自动审查 PR。

![Claude 机器人批准 PR](../assets/images/shortform/08-github-pr-review.jpeg)
*Claude 批准一个 bug 修复 PR*

### 沙箱 (Sandboxing)

对风险操作使用沙箱模式 —— Claude 在受限环境中运行，不会影响你的真实系统。

---

## 关于编辑器 (Editors)

编辑器的选择会显著影响 Claude Code 的工作流。Claude Code 可以在任何终端中运行，但配合一个强大的编辑器可以实现实时文件跟踪、快速导航和集成命令执行。

### Zed（我的选择）

我使用 [Zed](https://zed.dev) —— 用 Rust 编写，速度极快。即时启动，处理大型代码库毫不费力，几乎不消耗系统资源。

**为什么 Zed + Claude Code 是绝佳组合：**

- **速度** —— 基于 Rust 的性能意味着当 Claude 快速编辑文件时不会出现延迟。你的编辑器跟得上
- **代理面板集成 (Agent Panel Integration)** —— Zed 的 Claude 集成让你在 Claude 编辑时实时跟踪文件变化。在不离开编辑器的情况下切换 Claude 引用的文件
- **CMD+Shift+R 命令面板 (Command Palette)** —— 快速访问所有自定义斜杠命令、调试器和构建脚本，具有可搜索的 UI
- **极低的资源占用** —— 在重负载任务中不会与 Claude 争夺 RAM/CPU。运行 Opus 时尤为重要
- **Vim 模式** —— 如果这是你的风格，支持完整的 vim 键绑定

![Zed 编辑器自定义命令](../assets/images/shortform/09-zed-editor.jpeg)
*使用 CMD+Shift+R 显示自定义命令弹出菜单的 Zed 编辑器。跟随模式 (Following mode) 在右下角以目标图标显示。*

**编辑器无关的技巧：**

1. **分屏** —— 一边是 Claude Code 终端，另一边是编辑器
2. **Ctrl + G** —— 在 Zed 中快速打开 Claude 正在处理的文件
3. **自动保存** —— 启用自动保存，这样 Claude 读取的文件始终是最新的
4. **Git 集成** —— 在提交前使用编辑器的 git 功能审查 Claude 的更改
5. **文件监视器** —— 大多数编辑器会自动重新加载更改的文件，请确保此功能已启用

### VSCode / Cursor

这也是一个有效选择，与 Claude Code 配合良好。你可以在终端格式中使用 `\ide` 与编辑器自动同步，启用 LSP 功能（现在通过插件已有些多余）。或者你更喜欢与编辑器集成度更高的扩展，它提供了匹配的 UI。

![VS Code Claude Code 扩展](../assets/images/shortform/10-vscode-extension.jpeg)
*VS Code 扩展为 Claude Code 提供了原生图形界面，直接集成到你的 IDE 中。*

---

## 我的配置 (My Setup)

### 插件 (Plugins)

**已安装：**（通常同时只激活其中的 4-5 个）

```markdown
ralph-wiggum@claude-code-plugins       # 循环自动化
frontend-patterns@claude-code-plugins  # UI/UX 模式
commit-commands@claude-code-plugins    # Git workflow
security-guidance@claude-code-plugins  # 安全检查
pr-review-toolkit@claude-code-plugins  # PR 自动化
typescript-lsp@claude-plugins-official # TS 智能
hookify@claude-plugins-official        # 钩子创建
code-simplifier@claude-plugins-official
feature-dev@claude-code-plugins
explanatory-output-style@claude-code-plugins
code-review@claude-code-plugins
context7@claude-plugins-official       # 实时文档
pyright-lsp@claude-plugins-official    # Python 类型
mgrep@Mixedbread-Grep                  # 更好的搜索
```

### MCP 服务器 (MCP Servers)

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

这是关键所在 —— 配置了 14 个 MCP，但每个项目只激活约 5-6 个。保持上下文窗口健康。

### 主要钩子 (Main Hooks)

```json
{
  "PreToolUse": [
    { "matcher": "npm|pnpm|yarn|cargo|pytest", "hooks": ["tmux reminder"] },
    { "matcher": "Write && .md file", "hooks": ["block unless README/CLAUDE"] },
    { "matcher": "git push", "hooks": ["open editor for review"] }
  ],
  "PostToolUse": [
    { "matcher": "Edit && .ts/.tsx/.js/.jsx", "hooks": ["prettier --write"] },
    { "matcher": "Edit && .ts/.tsx", "hooks": ["tsc --noEmit"] },
    { "matcher": "Edit", "hooks": ["grep console.log warning"] }
  ],
  "Stop": [
    { "matcher": "*", "hooks": ["check modified files for console.log"] }
  ]
}
```

### 自定义状态栏 (Custom Status Line)

显示用户、目录、带脏标记的 git 分支、剩余上下文百分比、模型、时间和待办事项数量：

![自定义状态栏](../assets/images/shortform/11-statusline.jpeg)
*在我的 Mac 根目录下的状态栏示例*

```
affoon:~ ctx:65% Opus 4.5 19:52
▌▌ plan mode on (shift+tab to cycle)
```

### 规则结构 (Rules Structure)

```
~/.claude/rules/
  security.md      # 强制安全检查
  coding-style.md  # 不可变性，文件大小限制
  testing.md       # TDD，80% 覆盖率
  git-workflow.md  # 常规提交 (Conventional Commits)
  agents.md        # 子代理委派规则
  patterns.md      # API 响应格式
  performance.md   # 模型选择（Haiku vs Sonnet vs Opus）
  hooks.md         # 钩子文档
```

### 子代理 (Subagents)

```
~/.claude/agents/
  planner.md           # 将功能拆解为子任务
  architect.md         # 系统设计
  tdd-guide.md         # 先写测试
  code-reviewer.md     # 质量审查
  security-reviewer.md # 漏洞扫描
  build-error-resolver.md
  e2e-runner.md        # Playwright 测试
  refactor-cleaner.md  # 死代码清理
  doc-updater.md       # 保持文档同步
```

---

## 核心要点 (Key Takeaways)

1. **不要过度复杂化** —— 把配置当作微调而非架构设计
2. **上下文窗口很珍贵** —— 禁用未使用的 MCP 和插件
3. **并行执行** —— fork 对话，使用 git 工作树
4. **自动化重复任务** —— 使用钩子进行格式化、代码检查、提醒
5. **限定子代理范围** —— 有限的工具 = 专注的执行

---

## 参考资源 (References)

- [插件参考](https://code.claude.com/docs/en/plugins-reference)
- [钩子文档](https://code.claude.com/docs/en/hooks)
- [检查点 (Checkpointing)](https://code.claude.com/docs/en/checkpointing)
- [交互模式 (Interactive Mode)](https://code.claude.com/docs/en/interactive-mode)
- [记忆系统 (Memory System)](https://code.claude.com/docs/en/memory)
- [子代理](https://code.claude.com/docs/en/sub-agents)
- [MCP 概述](https://code.claude.com/docs/en/mcp-overview)

---

**注意：** 这只是详细内容的一个子集。高级模式请参阅 [长版指南 (Longform Guide)](./the-longform-guide.md)。

---

*在纽约与 [@DRodriguezFX](https://x.com/DRodriguezFX) 一起构建 [zenith.chat](https://zenith.chat) 赢得了 Anthropic x Forum Ventures 黑客马拉松*
