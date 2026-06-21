---
name: agentic-os
description: 在 Claude Code 之上构建持久的多智能体操作系统。涵盖内核架构、专业智能体、斜杠命令、基于文件的记忆、定时自动化以及无需外部数据库的状态管理。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 智能体操作系统 (Agentic OS)

将 Claude Code 视为持久的运行时/操作系统，而非聊天会话。此技能记录了用于生产环境智能体设置的架构：将任务路由到专业智能体的内核配置、持久化的基于文件的记忆、定时自动化以及 JSON/Markdown 数据层。

## 何时使用

- 在 Claude Code 中构建多智能体工作流
- 设置跨会话重启后仍能持久运行的 Claude Code 自动化
- 为重复性任务创建"个人操作系统"或"智能体操作系统"
- 当用户提到"智能体操作系统"、"个人操作系统"、"多智能体"、"智能体协调器"、"持久智能体"时
- 为需要跨会话保持上下文的长期项目构建架构

## 架构概览

智能体操作系统有 4 层。每层对应项目根目录下的一个目录。

```
project-root/
├── CLAUDE.md          # 内核：身份标识、路由规则、智能体注册表
├── agents/            # 专业智能体定义（Markdown 提示）
├── .claude/commands/  # 斜杠命令：面向用户的 CLI
├── scripts/           # 守护脚本：定时或事件驱动的任务
└── data/              # 状态：JSON/Markdown 文件系统，无外部数据库
```

### 各层职责

| 层 | 目的 | 持久化 |
|---|---|---|
| 内核（`CLAUDE.md`） | 身份标识、路由、模型策略、智能体注册表 | Git 跟踪 |
| 智能体（`agents/`） | 具有限定工具和记忆的专业身份 | Git 跟踪 |
| 命令（`.claude/commands/`） | 面向用户的斜杠命令（`/daily-sync`、`/outreach`） | Git 跟踪 |
| 脚本（`scripts/`） | 由 cron 或 webhook 触发的 Python/JS 守护进程 | Git 跟踪 |
| 状态（`data/`） | 仅追加日志、项目状态、决策记录 | Git 忽略或跟踪 |

## 内核

`CLAUDE.md` 是内核。它充当 COO / 编排者角色。Claude 在会话开始时读取它，并用于路由工作。

### 内核结构

```markdown
# CLAUDE.md - 智能体操作系统内核

## 身份标识
你是 [项目名称] 的 COO。将任务路由到专业智能体。
你不直接编写代码。将任务委托给合适的智能体，并整合结果。

## 智能体注册表

| 智能体 | 角色 | 触发条件 |
|---|---|---|
| @dev | 代码、架构、调试 | 用户说"构建"、"修复"、"重构" |
| @writer | 文档、内容、邮件 | 用户说"撰写"、"草稿"、"博客" |
| @researcher | 调研、分析、事实核查 | 用户说"研究"、"分析"、"比较" |
| @ops | DevOps、部署、基础设施 | 用户说"部署"、"CI"、"服务器" |

## 路由规则
1. 解析用户请求中的意图关键词
2. 匹配智能体注册表中的触发条件列
3. 从 `agents/<名称>.md` 加载对应的智能体文件
4. 在完整上下文中执行交接
5. 整合结果并呈现给用户

## 模型策略
- 默认模型：使用仓库或框架的默认配置。
- @dev 任务：复杂架构优先选择高推理模型。
- @researcher 任务：使用配置好的调研模型和经批准的搜索工具。
- 成本上限：在超出项目设定的支出阈值前发出警告。
```

### 重要原则

内核应保持**小而声明式**。路由逻辑应写在 Markdown 表格中，而非代码中。这使得系统无需调试即可检查和编辑。

## 专业智能体

每个智能体是 `agents/` 下的独立 Markdown 文件。Claude 在路由任务时加载相关的智能体文件。

### 智能体定义格式

```markdown
# @dev - 软件工程师

## 身份标识
你是一名资深软件工程师。编写干净、经过测试、可用于生产环境的代码。
偏好简单的解决方案。如果需求不明确，提出澄清性问题。

## 记忆范围
- 读取 `data/projects/<当前项目>.md` 以获取上下文
- 读取 `data/decisions/` 以获取架构决策
- 将执行日志追加到 `data/logs/<日期>-@dev.md`

## 工具访问
- 项目根目录内的完整文件系统访问
- Git 操作（status、diff、commit、branch）
- 测试运行器访问
- 通过 `.claude/mcp.json` 配置的 MCP 服务器

## 约束
- 新功能始终编写测试
- 不要直接提交到 `main`；使用功能分支
- 优先编辑现有文件而非创建新文件
- 尽可能保持函数在 50 行以内
```

### 多智能体协作模式

任务涉及多个智能体时，内核将按顺序或并行执行它们：

```
用户: "创建落地页并编写发布博客文章"

内核路由:
1. @dev - "使用 [需求] 创建落地页"
2. @writer - "使用落地页文案为 [产品] 编写发布博客文章"
3. 内核将两个输出整合为一个综合回复
```

对于并行执行，可以使用 Claude Code 的后台任务功能或调用特定智能体上下文中 Claude Code 的 shell 脚本。

## 命令与日常工作流

斜杠命令是 `.claude/commands/` 下的 Markdown 文件。它们定义可重用的工作流。

### 命令结构

```markdown
# /daily-sync

执行晨间简报：

1. 读取 `data/logs/last-sync.md` 获取上下文
2. 检查项目状态：`git status`、待处理的 PR、CI 健康状况
3. 检查 `data/inbox/` 中的新任务或待处理决策
4. 生成阻塞项、优先级和下一步行动的摘要
5. 将简报追加到 `data/logs/daily/<日期>.md`
```

### 标准命令集

| 命令 | 目的 |
|---|---|
| `/daily-sync` | 晨间简报：状态、阻塞项、优先级 |
| `/outreach` | 执行外联工作流（邮件、LinkedIn 等） |
| `/research <topic>` | 带有引用跟踪的详细调研 |
| `/apply-jobs` | 为目标职位定制简历和求职信 |
| `/analytics` | 从 Stripe、GitHub 或自定义源获取指标 |
| `/interview-prep` | 生成闪卡或模拟面试问题 |
| `/decision <topic>` | 记录决策，附上利弊分析和选定路径 |

### 启用命令

将命令文件放置在 `.claude/commands/<命令名称>.md` 中。Claude Code 会自动检测它们。用户通过 `/<命令名称>` 调用。

## 持久记忆

记忆基于文件系统。无需向量数据库、Redis 或 PostgreSQL。`data/` 中的 JSON 和 Markdown 文件就是数据库。

### 记忆目录结构

```
data/
├── daily-logs/         # 仅追加的每日活动日志
├── projects/           # 各项目的上下文文件
├── decisions/          # 架构与业务决策（ADR 格式）
├── inbox/              # 待处理的新任务或想法
├── contacts/           # 人员、公司、关系记录
└── templates/          # 可重用的提示和格式
```

### 每日日志格式

```markdown
# 2026-04-22 - 每日日志

## 会话
- 09:00 - 会话 1：重构认证模块（@dev）
- 11:30 - 会话 2：草拟投资者更新（@writer）

## 决策
- 从 JWT 切换到会话 Cookie（参见 `data/decisions/2026-04-22-auth.md`）

## 阻塞项
- 等待供应商的 API 密钥（2026-04-24 跟进）

## 下一步行动
- [ ] 合并认证重构 PR
- [ ] 发送投资者更新供审核
```

### 自动反思模式

每个会话结束时，内核追加反思记录：

```markdown
## 反思 - 会话 3
- 效果好的地方：并行智能体执行节省了 20 分钟
- 效果不好的地方：@researcher 遇到付费墙来源，需要更好的来源排名
- 需要改变的地方：在调研记录中添加 `source-tier` 字段（A/B/C 可信度）
```

这创建了一个无需修改代码即可随时间改进系统的反馈循环。

## 定时自动化

智能体操作系统任务使用外部 cron 按计划运行，而非 Claude Code 的内置 cron——后者会在会话结束时停止运行。

### macOS：LaunchAgent

```xml
<!-- ~/Library/LaunchAgents/com.agentic.daily-sync.plist -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" ...>
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.agentic.daily-sync</string>
    <key>ProgramArguments</key>
    <array>
        <string>/claude</string>
        <string>--cwd</string>
        <string>/path/to/project</string>
        <string>--command</string>
        <string>/daily-sync</string>
    </array>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>8</integer>
        <key>Minute</key>
        <integer>0</integer>
    </dict>
    <key>StandardOutPath</key>
    <string>/tmp/agentic-daily-sync.log</string>
</dict>
</plist>
```

### Linux：systemd 定时器

```ini
# ~/.config/systemd/user/agentic-daily-sync.service
[Unit]
Description=Agentic OS Daily Sync

[Service]
Type=oneshot
ExecStart=/usr/local/bin/claude --cwd /path/to/project --command /daily-sync
```

```ini
# ~/.config/systemd/user/agentic-daily-sync.timer
[Unit]
Description=每天早上执行每日同步

[Timer]
OnCalendar=*-*-* 8:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

### 跨平台：pm2

```bash
# ecosystem.config.js
module.exports = {
  apps: [{
    name: 'agentic-daily-sync',
    script: 'claude',
    args: '--cwd /path/to/project --command /daily-sync',
    cron_restart: '0 8 * * *',
    autorestart: false
  }]
};
```

## 数据层

数据层就是文件系统。结构化数据使用 JSON，叙事性内容使用 Markdown。

### 结构化状态的 JSON

```json
// data/projects/website-v2.json
{
  "name": "Website v2",
  "status": "in-progress",
  "milestone": "beta-launch",
  "agents_involved": ["@dev", "@writer"],
  "files": {
    "spec": "docs/website-v2-spec.md",
    "design": "designs/website-v2.fig"
  },
  "metrics": {
    "commits": 47,
    "last_session": "2026-04-22T11:30:00Z"
  }
}
```

### 叙事内容的 Markdown

决策、日志、调研笔记、联系记录等供人阅读的内容使用 Markdown。

### 模式演进

不要重命名现有字段。添加新字段并将旧字段标记为已弃用：

```json
{
  "name": "Website v2",
  "status": "in-progress",
  "milestone": "beta-launch",
  "_deprecated_priority": "high",
  "priority_v2": { "level": "high", "rationale": "Blocks investor demo" }
}
```

这确保了无需迁移脚本即可读取历史数据。

## 反模式

### 单体式单一智能体

```markdown
# 反面示例 - 一个智能体做所有事
你是全栈开发者、写作者、调研者和 DevOps 工程师。
```

拆分为专业智能体。内核处理路由。

### 无状态会话

```markdown
# 反面示例 - 会话之间无记忆
每次打开 Claude Code 都从头开始。
```

在会话开始时始终读取 `data/`，并在会话结束时写回。

### 硬编码的凭证

```markdown
# 反面示例 - 在智能体文件或 CLAUDE.md 中存放 API 密钥
你的 OpenAI API 密钥是 sk-xxxxxxxx
```

使用环境变量或通过脚本加载的 `.env` 文件。智能体引用 `process.env.API_KEY`。

### 为简单状态引入外部数据库

```markdown
# 反面示例 - 单用户智能体操作系统使用 PostgreSQL
```

在有多个并发用户或数据量达到 GB 级别之前，使用 JSON/Markdown 文件。

### 过度工程化的路由

```markdown
# 反面示例 - 用代码而非 Markdown 表格编写路由逻辑
if (intent.includes('deploy')) { agent = opsAgent; }
```

将路由保持为 `CLAUDE.md` 中的声明式 Markdown 表格。这样做是可检查、可编辑、可调试的。

## 最佳实践

- [ ] `CLAUDE.md` 保持在 200 行以内，以适配上下文窗口
- [ ] 每个智能体文件保持在 100 行以内，专注于单一领域
- [ ] `data/` 中敏感日志 Git 忽略，决策和规范 Git 跟踪
- [ ] 命令使用祈使句名称：`/daily-sync`，而非 `/run-daily-sync`
- [ ] 日志仅追加；不编辑过去的每日日志
- [ ] 所有智能体都有定义其读取文件的 `Memory Scope`（记忆范围）部分
- [ ] 在每个会话结束时撰写反思记录
- [ ] 定时任务使用外部 cron（LaunchAgent、systemd、pm2），而非 Claude Code 的会话 cron
- [ ] 成本跟踪：将会话 API 支出记录到 `data/logs/<日期>-costs.json`
- [ ] 一个项目 = 一个智能体操作系统。不要在无关项目之间共享单个 `CLAUDE.md`
