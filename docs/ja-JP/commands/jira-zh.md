---
description: 获取 Jira 工单、分析需求、更新状态并添加评论。使用 jira-integration 技能与 MCP 或 REST API。
translated_from: jira.md
translated_at: 2026-06-21
---

# Jira 命令

从工作流中直接与 Jira 工单交互 — 获取工单、分析需求、添加评论以及变更状态。

## 使用方法

```
/jira get <TICKET-KEY>          # チケットを取得して分析
/jira comment <TICKET-KEY>      # 進捗コメントを追加
/jira transition <TICKET-KEY>   # チケットステータスを変更
/jira search <JQL>              # JQLでイシューを検索
```

## 此命令的功能

1. **获取与分析** — 获取 Jira 工单，提取需求、验收标准、测试场景和依赖项
2. **评论** — 向工单添加结构化的进度更新
3. **状态变更** — 在工作流状态之间移动工单（To Do → In Progress → Done）
4. **搜索** — 使用 JQL 查询搜索问题

## 工作方式

### `/jira get <TICKET-KEY>`

1. 从 Jira 获取工单（通过 MCP `jira_get_issue` 或 REST API）
2. 提取所有字段：摘要、描述、验收标准、优先级、标签、关联工单
3. 可选地获取评论以获取更多上下文
4. 输出结构化分析：

```
Ticket: PROJ-1234
Summary: [タイトル]
Status: [ステータス]
Priority: [優先度]
Type: [Story/Bug/Task]

Requirements:
1. [抽出された要件]
2. [抽出された要件]

Acceptance Criteria:
- [ ] [チケットからの基準]

Test Scenarios:
- Happy Path: [説明]
- Error Case: [説明]
- Edge Case: [説明]

Dependencies:
- [リンクされたイシュー、API、サービス]

Recommended Next Steps:
- /plan で実装計画を作成
- `tdd-workflow` スキルでテストファーストで実装
```

### `/jira comment <TICKET-KEY>`

1. 总结当前会话的进度（构建、测试、提交的内容）
2. 格式化为结构化评论
3. 发布到 Jira 工单

### `/jira transition <TICKET-KEY>`

1. 获取工单的可用状态变更
2. 向用户显示选项
3. 执行选定的状态变更

### `/jira search <JQL>`

1. 对 Jira 执行 JQL 查询
2. 返回匹配问题的摘要表格

## 前提条件

此命令需要 Jira 认证信息。选择以下之一：

**选项 A — MCP 服务器（推荐）：**
在 `mcpServers` 配置中添加 `jira`（模板请参阅 `mcp-configs/mcp-servers.json`）。

**选项 B — 环境变量：**
```bash
export JIRA_URL="https://yourorg.atlassian.net"
export JIRA_EMAIL="your.email@example.com"
export JIRA_API_TOKEN="your-api-token"
```

如果找不到认证信息，则停止运行并引导用户进行设置。

## 与其他命令的集成

工单分析后：
- 使用 `/plan` 从需求创建实施计划
- 使用 `tdd-workflow` 技能以测试驱动开发方式实施
- 实施后使用 `/code-review`
- 使用 `/jira comment` 将进度发布到工单
- 工作完成时使用 `/jira transition` 移动工单

## 相关

- **技能：** `skills/jira-integration/`
- **MCP 配置：** `mcp-configs/mcp-servers.json` → `jira`
