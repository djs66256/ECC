---
name: jira-integration
description: 用于获取 Jira 工单、分析需求、更新工单状态、添加评论或进行问题转换。提供基于 MCP 或直接 REST 调用的 Jira API 模式。
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Jira 集成技能

从 AI 编码工作流中直接获取、分析和更新 Jira 工单。支持 **基于 MCP（推荐）** 和 **直接 REST API** 两种方式。

## 激活时机

- 获取 Jira 工单以理解需求
- 从工单中提取可测试的验收标准
- 向 Jira 问题添加进度评论
- 转换工单状态（To Do -> In Progress -> Done）
- 将合并请求或分支链接到 Jira 问题
- 使用 JQL 查询搜索问题

## 前提条件

### 选项 A：MCP 服务器（推荐）

安装 `mcp-atlassian` MCP 服务器。这将把 Jira 工具直接暴露给 AI 代理。

**要求：**
- Python 3.10 及以上
- `uvx`（来自 `uv`），通过包管理器或官方 `uv` 安装文档进行安装

**添加到 MCP 配置**（例如 `~/.claude.json` -> `mcpServers`）：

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

> **安全提示：** 请勿硬编码密钥。建议将 `JIRA_URL`、`JIRA_EMAIL`、`JIRA_API_TOKEN` 设置为系统环境变量或使用密钥管理器。MCP 的 `env` 块仅用于本地的未提交配置文件。

**如何获取 Jira API 令牌：**
1. 访问 <https://id.atlassian.com/manage-profile/security/api-tokens>
2. 点击**创建 API 令牌**
3. 复制令牌并保存到环境变量中（切勿保存到源代码中）

### 选项 B：直接 REST API

如果 MCP 不可用，可使用 `curl` 或辅助脚本直接调用 Jira REST API v3。

**所需环境变量：**

| 变量 | 说明 |
|------|------|
| `JIRA_URL` | Jira 实例的 URL（例如 `https://yourorg.atlassian.net`） |
| `JIRA_EMAIL` | Atlassian 账户的电子邮件地址 |
| `JIRA_API_TOKEN` | 来自 id.atlassian.com 的 API 令牌 |

请将其保存在 shell 环境变量、密钥管理器或不提交到仓库的本地环境文件中。

直接 `curl` 示例通过标准输入传递 Jira 用户配置，确保凭据不会出现在命令行参数中。

```bash
jira_curl() {
  printf 'user = "%s:%s"\n' "$JIRA_EMAIL" "$JIRA_API_TOKEN" |
    curl -s -K - "$@"
}
```

## MCP 工具参考

配置了 `mcp-atlassian` MCP 服务器后，可使用以下工具。

| 工具 | 用途 | 示例 |
|--------|------|-----|
| `jira_search` | JQL 查询 | `project = PROJ AND status = "In Progress"` |
| `jira_get_issue` | 按 Key 获取完整问题详情 | `PROJ-1234` |
| `jira_create_issue` | 创建问题（任务、缺陷、故事、史诗） | 新的缺陷报告 |
| `jira_update_issue` | 更新字段（摘要、描述、经办人） | 更改经办人 |
| `jira_transition_issue` | 更改状态 | 移动到 "In Review" |
| `jira_add_comment` | 添加评论 | 进度更新 |
| `jira_get_sprint_issues` | 列出冲刺内的问题 | 活跃冲刺回顾 |
| `jira_create_issue_link` | 链接问题（Blocks、Relates to） | 依赖关系追踪 |
| `jira_get_issue_development_info` | 查看链接的 PR、分支和提交 | 开发上下文 |

> **提示：** 在转换状态之前，务必先调用 `jira_get_transitions`。转换 ID 因项目工作流而异。

## 直接 REST API 参考

### 获取工单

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

### 获取评论

```bash
jira_curl \
  -H "Content-Type: application/json" \
  "$JIRA_URL/rest/api/3/issue/PROJ-1234?fields=comment" | jq '.fields.comment.comments[] | {
    author: .author.displayName,
    created: .created[:10],
    body: .body
  }'
```

### 添加评论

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

### 转换工单状态

```bash
# 1. 获取可用转换
jira_curl \
  "$JIRA_URL/rest/api/3/issue/PROJ-1234/transitions" | jq '.transitions[] | {id, name: .name}'

# 2. 执行转换（替换 TRANSITION_ID）
jira_curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"transition": {"id": "TRANSITION_ID"}}' \
  "$JIRA_URL/rest/api/3/issue/PROJ-1234/transitions"
```

### 使用 JQL 搜索

```bash
jira_curl -G \
  --data-urlencode "jql=project = PROJ AND status = 'In Progress'" \
  "$JIRA_URL/rest/api/3/search"
```

## 工单分析

在进行开发或测试自动化时获取工单，需提取以下内容：

### 1. 可测试的需求
- **功能需求** — 功能应执行的操作
- **验收标准** — 必须满足的条件
- **可测试行为** — 具体的操作和预期结果
- **用户角色** — 使用此功能的用户及其权限
- **数据需求** — 所需的数据
- **集成点** — 涉及的 API、服务或系统

### 2. 所需的测试类型
- **单元测试** — 独立的函数和工具
- **集成测试** — API 端点和服务交互
- **E2E 测试** — 面向用户的 UI 流程
- **API 测试** — 端点契约和错误处理

### 3. 边界情况和错误场景
- 无效输入（空值、过长、特殊字符）
- 未授权访问
- 网络故障或超时
- 并发用户或竞态条件
- 边界条件
- 数据缺失或空值
- 状态转换（返回导航、刷新等）

### 4. 结构化分析输出

```
Ticket: PROJ-1234
Summary: [工单标题]
Status: [当前状态]
Priority: [High/Medium/Low]
Test Types: Unit, Integration, E2E

Requirements:
1. [需求 1]
2. [需求 2]

Acceptance Criteria:
- [ ] [标准 1]
- [ ] [标准 2]

Test Scenarios:
- Happy Path: [说明]
- Error Case: [说明]
- Edge Case: [说明]

Test Data Needed:
- [数据项 1]
- [数据项 2]

Dependencies:
- [依赖项 1]
- [依赖项 2]
```

## 更新工单

### 更新时机

| 工作流步骤 | Jira 更新 |
|---|---|
| 开始工作 | 转换到 "In Progress" |
| 测试编写完成 | 评论测试覆盖摘要 |
| 创建分支 | 评论分支名称 |
| 创建 PR/MR | 附带链接的评论，链接问题 |
| 测试通过 | 评论结果摘要 |
| PR/MR 合并 | 转换到 "Done" 或 "In Review" |

### 评论模板

**开始工作：**
```
Starting implementation for this ticket.
Branch: feat/PROJ-1234-feature-name
```

**测试实现完成：**
```
Automated tests implemented:

Unit Tests:
- [测试文件 1] — [覆盖内容]
- [测试文件 2] — [覆盖内容]

Integration Tests:
- [测试文件] — [覆盖的端点/流程]

All tests passing locally. Coverage: XX%
```

**创建 PR：**
```
Pull request created:
[PR Title](https://github.com/org/repo/pull/XXX)

Ready for review.
```

**工作完成：**
```
Implementation complete.

PR merged: [link]
Test results: All passing (X/Y)
Coverage: XX%
```

## 安全指南

- **绝对不要**将 Jira API 令牌硬编码到源代码或技能文件中
- **务必**使用环境变量或密钥管理器
- 在所有项目中**将** `.env` **添加到** `.gitignore`
- 如果令牌在 git 历史中暴露，请**立即轮换**
- 使用**最小权限** API 令牌，仅限于所需项目
- 在 API 调用前**验证**凭据是否已设置 —— 尽早失败并给出明确消息

## 故障排除

| 错误 | 原因 | 处理方法 |
|---|---|---|
| `401 Unauthorized` | API 令牌无效或已过期 | 在 id.atlassian.com 重新生成 |
| `403 Forbidden` | 令牌没有项目权限 | 检查令牌的作用域和项目访问权限 |
| `404 Not Found` | 工单 Key 或基础 URL 错误 | 检查 `JIRA_URL` 和工单 Key |
| `spawn uvx ENOENT` | IDE 在 PATH 中找不到 `uvx` | 使用完整路径（例如 `~/.local/bin/uvx`）或在 `~/.zprofile` 中设置 PATH |
| 连接超时 | 网络/VPN 问题 | 检查 VPN 连接和防火墙规则 |

## 最佳实践

- 边工作边更新 Jira，不要等到最后统一更新
- 评论要简洁且信息量充足
- 使用链接而非复制 —— 添加 PR、测试报告、仪表盘的链接
- 需要他人意见时使用 @提及
- 开始工作前，检查已链接的问题以了解功能的整体范围
- 如果验收标准不明确，在编写代码前先要求澄清
