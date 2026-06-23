---
name: jira-integration
description: 在检索 Jira 工单 (ticket)、分析需求、更新工单状态、添加评论或转换问题 (issue) 时使用此技能。提供通过 MCP (Model Context Protocol) 或直接 REST 调用的 Jira API 模式。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# Jira 集成技能 (Jira Integration Skill)

直接从你的 AI 编码工作流中检索、分析和更新 Jira 工单 (ticket)。支持**基于 MCP (Model Context Protocol)**（推荐）和**直接 REST API** 两种方式。

## 何时激活 (When to Activate)

- 获取 Jira 工单以理解需求
- 从工单中提取可测试的验收标准
- 向 Jira 问题 (issue) 添加进度评论
- 转换工单状态（待办 To Do → 进行中 In Progress → 已完成 Done）
- 将合并请求 (Merge Request) 或分支链接到 Jira 问题
- 通过 JQL (Jira Query Language) 查询搜索问题

## 前置条件 (Prerequisites)

### 方式 A：MCP 服务器 (MCP Server)（推荐）

安装 `mcp-atlassian` MCP 服务器。它将 Jira 工具直接暴露给你的 AI 代理 (agent)。

**要求：**
- Python 3.10+
- `uvx`（来自 `uv`），通过你的包管理器或官方 `uv` 安装文档进行安装

**添加到你的 MCP 配置**（例如 `~/.claude.json` → `mcpServers`）：

```json
{
  "jira": {
    "command": "uvx",
    "args": ["mcp-atlassian==0.21.0"],
    "env": {
      "JIRA_URL": "https://YOUR_ORG.atlassian.net",
      "JIRA_EMAIL": "your.email@example.com",
      "JIRA_API_TOKEN": "your-api-token"
    },
    "description": "Jira issue tracking — search, create, update, comment, transition"
  }
}
```

> **安全说明 (Security)：** 切勿硬编码机密信息。建议在系统环境（或机密管理器）中设置 `JIRA_URL`、`JIRA_EMAIL` 和 `JIRA_API_TOKEN`。仅在对本地未提交的配置文件使用 MCP `env` 块。

**获取 Jira API 令牌 (API Token)：**
1. 访问 <https://id.atlassian.com/manage-profile/security/api-tokens>
2. 点击**创建 API 令牌 (Create API token)**
3. 复制令牌 — 将其存储在环境变量中，切勿存储在源代码中

### 方式 B：直接 REST API

如果 MCP 不可用，可通过 `curl` 或辅助脚本直接使用 Jira REST API v3。

**所需的环境变量：**

| 变量 (Variable) | 描述 (Description) |
|----------|-------------|
| `JIRA_URL` | 你的 Jira 实例 URL（例如 `https://yourorg.atlassian.net`） |
| `JIRA_EMAIL` | 你的 Atlassian 账户邮箱 |
| `JIRA_API_TOKEN` | 来自 id.atlassian.com 的 API 令牌 |

将这些信息存储在 shell 环境、机密管理器或未被追踪的本地环境变量文件中。不要将其提交到仓库。

对于直接 `curl` 示例，通过将 Jira 用户配置传递到标准输入 (stdin) 来避免在命令行参数中包含凭据：

```bash
jira_curl() {
  printf 'user = "%s:%s"\n' "$JIRA_EMAIL" "$JIRA_API_TOKEN" |
    curl -s -K - "$@"
}
```

## MCP 工具参考 (MCP Tools Reference)

当配置了 `mcp-atlassian` MCP 服务器后，以下工具可用：

| 工具 (Tool) | 用途 (Purpose) | 示例 (Example) |
|------|---------|---------|
| `jira_search` | JQL 查询 | `project = PROJ AND status = "In Progress"` |
| `jira_get_issue` | 根据键 (key) 获取完整问题详情 | `PROJ-1234` |
| `jira_create_issue` | 创建问题（任务 Task、缺陷 Bug、故事 Story、史诗 Epic） | 新建缺陷报告 |
| `jira_update_issue` | 更新字段（摘要、描述、经办人） | 变更经办人 |
| `jira_transition_issue` | 变更状态 | 移至"审查中 (In Review)" |
| `jira_add_comment` | 添加评论 | 进度更新 |
| `jira_get_sprint_issues` | 列出冲刺中的问题 | 活跃冲刺审查 |
| `jira_create_issue_link` | 链接问题（阻塞、关联） | 依赖跟踪 |
| `jira_get_issue_development_info` | 查看关联的 PR、分支、提交 | 开发上下文 |

> **提示 (Tip)：** 在执行转换前，始终先调用 `jira_get_transitions` — 转换 ID 因项目工作流而异。

## 直接 REST API 参考 (Direct REST API Reference)

### 获取工单 (Fetch a Ticket)

```bash
jira_curl \
  -H "Content-Type: application/json" \
  "$JIRA_URL/rest/api/3/issue/PROJ-1234" | jq '{
    key: .key,
    summary: .fields.summary,
    status: .fields.status.name,
    priority: .fields.priority.name,
    type: .fields.issuetype.name,
    assignee: .fields.assignee.displayName,
    labels: .fields.labels,
    description: .fields.description
  }'
```

### 获取评论 (Fetch Comments)

```bash
jira_curl \
  -H "Content-Type: application/json" \
  "$JIRA_URL/rest/api/3/issue/PROJ-1234?fields=comment" | jq '.fields.comment.comments[] | {
    author: .author.displayName,
    created: .created[:10],
    body: .body
  }'
```

### 添加评论 (Add a Comment)

```bash
jira_curl -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "body": {
      "version": 1,
      "type": "doc",
      "content": [{
        "type": "paragraph",
        "content": [{"type": "text", "text": "Your comment here"}]
      }]
    }
  }' \
  "$JIRA_URL/rest/api/3/issue/PROJ-1234/comment"
```

### 转换工单 (Transition a Ticket)

```bash
# 1. 获取可用转换
jira_curl \
  "$JIRA_URL/rest/api/3/issue/PROJ-1234/transitions" | jq '.transitions[] | {id, name: .name}'

# 2. 执行转换 (替换 TRANSITION_ID)
jira_curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"transition": {"id": "TRANSITION_ID"}}' \
  "$JIRA_URL/rest/api/3/issue/PROJ-1234/transitions"
```

### 使用 JQL 搜索 (Search with JQL)

```bash
jira_curl -G \
  --data-urlencode "jql=project = PROJ AND status = 'In Progress'" \
  "$JIRA_URL/rest/api/3/search"
```

## 分析工单 (Analyzing a Ticket)

在获取工单用于开发或测试自动化时，提取以下内容：

### 1. 可测试的需求 (Testable Requirements)
- **功能需求 (Functional requirements)** — 该功能做什么
- **验收标准 (Acceptance criteria)** — 必须满足的条件
- **可测试行为 (Testable behaviors)** — 具体操作和预期结果
- **用户角色 (User roles)** — 谁使用此功能及其权限
- **数据需求 (Data requirements)** — 需要哪些数据
- **集成点 (Integration points)** — 涉及的 API、服务或系统

### 2. 所需的测试类型 (Test Types Needed)
- **单元测试 (Unit tests)** — 单个函数和工具
- **集成测试 (Integration tests)** — API 端点和服务交互
- **端到端测试 (E2E tests)** — 面向用户的 UI 流程
- **API 测试 (API tests)** — 端点契约和错误处理

### 3. 边界情况与错误场景 (Edge Cases & Error Scenarios)
- 无效输入（为空、过长、特殊字符）
- 未授权访问
- 网络故障或超时
- 并发用户或竞态条件
- 边界条件
- 缺少或空数据
- 状态转换（返回导航、刷新等）

### 4. 结构化分析输出 (Structured Analysis Output)

```
Ticket: PROJ-1234
Summary: [ticket title]
Status: [current status]
Priority: [High/Medium/Low]
Test Types: Unit, Integration, E2E

Requirements:
1. [requirement 1]
2. [requirement 2]

Acceptance Criteria:
- [ ] [criterion 1]
- [ ] [criterion 2]

Test Scenarios:
- Happy Path: [description]
- Error Case: [description]
- Edge Case: [description]

Test Data Needed:
- [data item 1]
- [data item 2]

Dependencies:
- [dependency 1]
- [dependency 2]
```

## 更新工单 (Updating Tickets)

### 何时更新 (When to Update)

| 工作流步骤 (Workflow Step) | Jira 更新 (Jira Update) |
|---|---|
| 开始工作 | 转换为"进行中 (In Progress)" |
| 测试已编写 | 添加评论，附上测试覆盖率摘要 |
| 分支已创建 | 添加评论，注明分支名称 |
| PR/MR 已创建 | 添加评论，附上链接，关联问题 |
| 测试通过 | 添加评论，附上结果摘要 |
| PR/MR 已合并 | 转换为"已完成 (Done)"或"审查中 (In Review)" |

### 评论模板 (Comment Templates)

**开始工作 (Starting Work)：**
```
Starting implementation for this ticket.
Branch: feat/PROJ-1234-feature-name
```

**测试已实现 (Tests Implemented)：**
```
Automated tests implemented:

Unit Tests:
- [test file 1] — [what it covers]
- [test file 2] — [what it covers]

Integration Tests:
- [test file] — [endpoints/flows covered]

All tests passing locally. Coverage: XX%
```

**PR 已创建 (PR Created)：**
```
Pull request created:
[PR Title](https://github.com/org/repo/pull/XXX)

Ready for review.
```

**工作已完成 (Work Complete)：**
```
Implementation complete.

PR merged: [link]
Test results: All passing (X/Y)
Coverage: XX%
```

## 安全指南 (Security Guidelines)

- **切勿硬编码** Jira API 令牌到源代码或技能文件中
- **始终使用** 环境变量或机密管理器
- **在每个项目中**将 `.env` 添加到 `.gitignore`
- **如果令牌暴露在 git 历史中**，立即轮换 (rotate)
- **使用最小权限** API 令牌，仅限所需项目范围
- **验证**凭据是否已设置后再进行 API 调用 — 快速失败并给出明确信息

## 故障排除 (Troubleshooting)

| 错误 (Error) | 原因 (Cause) | 修复 (Fix) |
|---|---|---|
| `401 Unauthorized` | API 令牌无效或已过期 | 在 id.atlassian.com 重新生成 |
| `403 Forbidden` | 令牌缺少项目权限 | 检查令牌范围 (scopes) 和项目访问权限 |
| `404 Not Found` | 工单键 (key) 或基础 URL 错误 | 验证 `JIRA_URL` 和工单键 |
| `spawn uvx ENOENT` | IDE 在 PATH 中找不到 `uvx` | 使用完整路径（如 `~/.local/bin/uvx`）或在 `~/.zprofile` 中设置 PATH |
| 连接超时 | 网络/VPN 问题 | 检查 VPN 连接和防火墙规则 |

## 最佳实践 (Best Practices)

- 随时更新 Jira，而非最后一次性更新
- 保持评论简洁但有信息量
- 链接而非复制 — 指向 PR、测试报告和仪表盘
- 如需他人输入可使用 @提及 (@mentions)
- 在开始前检查关联问题，以全面了解功能范围
- 如果验收标准不明确，在编写代码前先请求澄清
