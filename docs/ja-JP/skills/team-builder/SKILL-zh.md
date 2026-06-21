---
name: team-builder
description: 用于构建并行团队并派遣的交互式智能体选择工具
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 团队构建器 (Team Builder)

按需浏览和组建智能体 (Agent) 团队的交互式菜单。支持扁平结构或按领域子目录组织的智能体集合。

## 使用场景

* 有多个智能体角色（markdown 文件），希望为某个任务选择使用哪些智能体时
* 希望从不同领域（例如，安全 + SEO + 架构）组建临时团队时
* 希望在做出决定之前浏览可用的智能体时

## 前提条件

智能体文件必须是包含角色、提示词（身份、规则、工作流、交付物）的 markdown 文件。第一个 `# Heading` 用作智能体名称，第一个段落用作描述。

支持扁平布局和子目录布局两种结构：

**子目录布局** —— 领域从文件夹名称推断：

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

**扁平布局** —— 领域从共享的文件名前缀推断。当两个或更多文件共享相同前缀时，此前缀被视为领域。具有唯一前缀的文件归入「General」类别。注意：算法按第一个 `-` 进行分割，因此多词领域（例如 `product-management`）请使用子目录布局：

```
agents/
├── engineering-security-engineer.md
├── engineering-software-architect.md
├── marketing-seo-specialist.md
├── marketing-content-strategist.md
├── sales-discovery-coach.md
└── sales-outbound-strategist.md
```

## 配置

智能体目录按顺序搜索，结果会被合并：

1. `./agents/**/*.md` + `./agents/*.md` —— 项目本地智能体（两种深度）
2. `~/.claude/agents/**/*.md` + `~/.claude/agents/*.md` —— 全局智能体（两种深度）

所有位置的结果被合并，并按照智能体名称去重。同名情况下，项目本地智能体优先于全局智能体。如果用户指定了自定义路径，则使用该路径代替。

## 工作原理

### 步骤 1：发现可用智能体

使用上述搜索顺序，在智能体目录中执行全局搜索。排除 README 文件。对每个找到的文件：

* **子目录布局：** 从父文件夹名称提取领域
* **扁平布局：** 收集所有文件名前缀（第一个 `-` 之前的文本）。仅当前缀出现在两个或更多文件名中时，才将其认定为领域（例如 `engineering-security-engineer.md` 和 `engineering-software-architect.md` 都以 `engineering` 开头，构成 Engineering 领域）。具有唯一前缀的文件（例如 `code-reviewer.md`、`tdd-guide.md`）归入「General」类别
* 从第一个 `# Heading` 提取智能体名称。如果未找到标题，则从文件名推导名称（去除 `.md`，将连字符替换为空格，并转换为首字母大写格式）
* 从标题后的第一个段落提取一行摘要

搜索所有位置后仍未找到智能体文件，则通知用户：「未找到智能体文件。已检查：\[已搜索路径列表]。预期位置：这些目录中的 markdown 文件。」然后停止。

### 步骤 2：显示领域菜单

```
可用智能体领域：
1. 工程 — 软件架构师、安全工程师
2. 营销 — SEO 专家
3. 销售 — 发现教练、外呼策略师

请选择领域或指定特定智能体（例如：「1,3」或「security + seo」）：
```

* 跳过智能体数量为零的领域（空目录）
* 显示每个领域的智能体数量

### 步骤 3：处理选择

接受灵活的输入：

* 数字：「1,3」选择 Engineering 和 Sales 的所有智能体
* 名称：「security + seo」对已发现的智能体进行模糊匹配
* 「all from engineering」选择该领域的所有智能体

如果选择了 5 个以上智能体，按字母顺序列出并要求筛选：「您选择了 N 个智能体（最多 5 个）。请选择保留哪些，或输入 'first 5' 使用字母顺序的前 5 个。」

确认选择：

```
已选择：安全工程师 + SEO 专家
您计划处理什么任务？（请描述任务）
```

### 步骤 4：并行启动智能体

1. 读取每个已选智能体的 markdown 文件
2. 如果尚未提供，向用户询问任务描述
3. 使用 Agent 工具并行启动所有智能体：
   * `subagent_type: "general-purpose"`
   * `prompt: "{agent file content}\n\nTask: {task description}"`
   * 每个智能体独立运行——智能体之间无需通信
4. 如果某个智能体失败（错误、超时或输出为空），内联记录失败信息（例如：「Security Engineer: failed — [原因]」），并继续处理成功智能体的结果

### 步骤 5：整合结果

收集所有输出并呈现统一报告：

* 按智能体分组的结果
* 在整合部分中突出显示：
  * 各智能体之间的共识
  * 建议之间的冲突或矛盾
  * 推荐的下一步行动

如果仅选择了一个智能体，则跳过整合部分，直接呈现输出。

## 规则

* **仅动态发现。** 不要硬编码智能体列表。目录中的新文件会自动出现在菜单中。
* **每个团队最多 5 个智能体。** 超过 5 个会导致收益递减和令牌 (Token) 消耗过高。在选择时强制执行。
* **并行分发。** 所有智能体同时运行——使用 Agent 工具的并行调用模式。
* **并行 Agent 调用（非 TeamCreate）。** 本技能使用并行 Agent 工具调用来处理独立工作。仅在智能体需要相互讨论或回答时才需要使用 TeamCreate（用于多智能体对话的 Claude Code 工具）。

## 示例

```
用户: team builder

Claude:
可用智能体领域：
1. 工程 (2) — 软件架构师、安全工程师
2. 营销 (1) — SEO 专家
3. 销售 (4) — 发现教练、外呼策略师、提案策略师、销售工程师
4. 支持 (1) — 执行摘要

请选择领域或指定特定智能体：

用户: security + seo

Claude:
已选择：安全工程师 + SEO 专家
您计划处理什么任务？

用户: 请在我的 Next.js 电商网站发布前进行审查

[2 个智能体被并行启动，各自将专业知识应用于代码库]

Claude:
## 安全工程师发现
- [发现内容...]

## SEO 专家发现
- [发现内容...]

## 整合分析
双方智能体一致同意：[...]
冲突点：安全建议的 CSP 阻止了内联样式，而 SEO 需要内联的 schema 标记。解决方案：[...]
下一步：[...]
```
