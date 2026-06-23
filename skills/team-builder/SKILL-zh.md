---
name: team-builder
description: 交互式智能体选择器，用于组建和调度并行团队
metadata:
  origin: community
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# 团队构建器 (Team Builder)

交互式菜单，用于按需浏览和组建智能体 (agent) 团队。支持扁平或领域子目录的智能体集合。

## 何时使用 (When to Use)

- 你有多个智能体角色（Markdown 文件），并希望挑选哪些智能体用于某个任务
- 你想从不同领域 (domain) 组建临时团队（例如安全 + SEO + 架构）
- 你想在决定之前浏览可用的智能体

## 前置条件 (Prerequisites)

智能体文件必须是包含角色提示（身份、规则、工作流、交付物）的 Markdown 文件。第一个 `# 标题` 被用作智能体名称，第一个段落被用作描述。

同时支持扁平布局 (flat layout) 和子目录布局 (subdirectory layout)：

**子目录布局** — 从文件夹名称推断领域：

```
agents/
├── engineering/
│   ├── security-engineer.md
│   └── software-architect.md
├── marketing/
│   └── seo-specialist.md
└── sales/
    └── discovery-coach.md
```

**扁平布局** — 从共享的文件名前缀 (prefix) 推断领域。当 2 个或更多文件共享相同前缀时，该前缀算作一个领域。具有唯一前缀的文件归入"通用 (General)"。注意：算法在第一个 `-` 处拆分，因此多词领域（例如 `product-management`）应改用子目录布局：

```
agents/
├── engineering-security-engineer.md
├── engineering-software-architect.md
├── marketing-seo-specialist.md
├── marketing-content-strategist.md
├── sales-discovery-coach.md
└── sales-outbound-strategist.md
```

## 配置 (Configuration)

智能体通过两种方法发现，按智能体名称合并并去重：

1. **`claude agents` 命令**（主要方式）— 运行 `claude agents` 获取 CLI（命令行界面）已知的所有智能体，包括用户智能体、插件智能体 (plugin agent)（例如 `everything-claude-code:architect`）和内置智能体。这自动涵盖 ECC 市场安装，无需任何路径配置。
2. **文件 glob**（备选方式，用于读取智能体内容）— 从以下位置读取智能体 Markdown 文件：
   - `./agents/**/*.md` + `./agents/*.md` — 项目本地智能体
   - `~/.claude/agents/**/*.md` + `~/.claude/agents/*.md` — 全局用户智能体

名称冲突时，较早的来源优先：用户智能体 > 插件智能体 > 内置智能体。如果用户指定了自定义路径，则可使用自定义路径代替。

## 工作原理 (How It Works)

### 步骤 1：发现可用智能体 (Discover Available Agents)

运行 `claude agents` 获取完整的智能体列表。解析每一行：
- **插件智能体** 以 `插件名:` 为前缀（例如 `everything-claude-code:security-reviewer`）。使用 `:` 之后的部分作为智能体名称，插件名称作为领域。
- **用户智能体** 没有前缀。从 `~/.claude/agents/` 或 `./agents/` 中读取对应的 Markdown 文件，提取名称和描述。
- **内置智能体**（例如 `Explore`、`Plan`）会被跳过，除非用户明确要求包含它们。

对于从 Markdown 文件加载的用户智能体：
- **子目录布局：** 从父文件夹名称提取领域
- **扁平布局：** 收集所有文件名前缀（第一个 `-` 之前的文本）。一个前缀仅在 2 个或更多文件名中出现时才被认定为领域（例如 `engineering-security-engineer.md` 和 `engineering-software-architect.md` 都以 `engineering` 开头 → 工程领域）。具有唯一前缀的文件（例如 `code-reviewer.md`、`tdd-guide.md`）归入"通用"组
- 从第一个 `# 标题` 提取智能体名称。如果没有找到标题，则从文件名派生名称（去掉 `.md`，用空格替换连字符，首字母大写）
- 从标题后的第一个段落提取一行摘要

如果在运行 `claude agents` 并探测文件位置后仍未找到任何智能体，则告知用户："未找到智能体。请运行 `claude agents` 验证你的设置。"然后停止。

### 步骤 2：呈现领域菜单 (Present Domain Menu)

```
Available agent domains:
1. Engineering — Software Architect, Security Engineer
2. Marketing — SEO Specialist
3. Sales — Discovery Coach, Outbound Strategist

Pick domains or name specific agents (e.g., "1,3" or "security + seo"):
```

- 跳过没有智能体的领域（空目录）
- 显示每个领域的智能体数量

### 步骤 3：处理选择 (Handle Selection)

接受灵活输入：
- 数字："1,3" 选择工程和销售领域的所有智能体
- 名称："security + seo" 对已发现的智能体进行模糊匹配 (fuzzy-matches)
- "all from engineering" 选择该领域中的每个智能体

如果选择了超过 5 个智能体，按字母顺序列出并要求用户缩减："你选择了 N 个智能体（最多 5 个）。请选择保留哪些，或说 'first 5' 来使用按字母顺序排列的前五个。"

确认选择：
```
Selected: Security Engineer + SEO Specialist
What should they work on? (describe the task):
```

### 步骤 4：并行启动智能体 (Spawn Agents in Parallel)

1. 读取每个选中的智能体 Markdown 文件
2. 如果尚未提供，则提示输入任务描述
3. 使用 Agent 工具并行启动所有智能体：
   - `subagent_type: "general-purpose"`
   - `prompt: "{agent file content}\n\nTask: {task description}"`
   - 每个智能体独立运行 — 无需智能体间通信
4. 如果某个智能体失败（错误、超时或输出为空），内联记录失败信息（例如"Security Engineer: failed — [reason]"）并继续处理成功智能体的结果

### 步骤 5：综合结果 (Synthesize Results)

收集所有输出并呈现统一报告：
- 按智能体分组的结果
- 综合部分，突出显示：
  - 各智能体之间的一致意见
  - 建议之间的冲突或分歧
  - 推荐的后续步骤

如果只选择了 1 个智能体，跳过综合部分，直接呈现输出。

## 规则 (Rules)

- **仅动态发现。** 切勿硬编码智能体列表。目录中的新文件会自动出现在菜单中。
- **每个团队最多 5 个智能体。** 超过 5 个会产生收益递减和过多的令牌消耗。在选择时强制执行。
- **并行调度。** 所有智能体同时运行 — 使用 Agent 工具的并行调用模式。
- **并行 Agent 调用，而非 TeamCreate。** 本技能使用并行 Agent 工具调用来处理独立工作。TeamCreate（一个用于多智能体对话的 Claude Code 工具）仅在智能体需要辩论或相互回应时才需要。

## 示例 (Examples)

```
User: team builder

Claude:
Available agent domains:
1. Engineering (2) — Software Architect, Security Engineer
2. Marketing (1) — SEO Specialist
3. Sales (4) — Discovery Coach, Outbound Strategist, Proposal Strategist, Sales Engineer
4. Support (1) — Executive Summary

Pick domains or name specific agents:

User: security + seo

Claude:
Selected: Security Engineer + SEO Specialist
What should they work on?

User: Review my Next.js e-commerce site before launch

[Both agents spawn in parallel, each applying their specialty to the codebase]

Claude:
## Security Engineer Findings
- [findings...]

## SEO Specialist Findings
- [findings...]

## Synthesis
Both agents agree on: [...]
Tension: Security recommends CSP that blocks inline styles, SEO needs inline schema markup. Resolution: [...]
Next steps: [...]
```
