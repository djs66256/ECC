---
name: cost-tracking
description: 从本地成本跟踪数据库中追踪和报告 Claude Code 的令牌使用量、支出和预算。当询问成本、支出、使用量、令牌、预算，或按项目、工具、会话、日期查询成本明细时使用。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 成本追踪

使用此技能从本地 SQLite 数据库中分析 Claude Code 的成本和使用历史。此技能面向已安装成本跟踪钩子或插件（会将使用记录写入 `~/.claude-cost-tracker/usage.db`）的用户。

来源：从 `MayurBhavsar` 的社区 PR #1304 中提取。

## 使用时机

- 用户询问"我花了多少钱？""这个会话的成本是多少？""令牌使用量是多少？"
- 用户提到预算、支出限制、超支或成本管理
- 用户要求按项目、工具、会话、模型或日期查看成本明细
- 用户想要对比今天和昨天，或查看近期趋势
- 用户要求导出近期使用记录的 CSV

## 工作原理

首先检查前提条件：

```bash
command -v sqlite3 >/dev/null && echo "sqlite3 available" || echo "sqlite3 missing"
test -f ~/.claude-cost-tracker/usage.db && echo "Database found" || echo "Database not found"
```

如果未找到数据库，则不生成使用数据。告知用户尚未配置成本跟踪，并建议安装或启用可靠的本地成本跟踪钩子/插件。

预期的 `usage` 表通常每行对应一次工具调用或模型交互。列名因跟踪器而异，但以下示例假定如下结构：

| 列 | 含义 |
| --- | --- |
| `timestamp` | 使用事件的 ISO 时间戳 |
| `project` | 项目或仓库名称 |
| `tool_name` | 工具或事件名称 |
| `input_tokens` | 输入令牌数（如有记录） |
| `output_tokens` | 输出令牌数（如有记录） |
| `cost_usd` | 以 USD 预计算的成本 |
| `session_id` | Claude Code 会话标识符 |
| `model` | 事件使用的模型 |

优先使用 `cost_usd`，而非手动价格计算。模型价格和缓存价格随时间变化，跟踪器应为每一行的定价提供可靠来源。

## 示例

### 快速摘要

```bash
sqlite3 ~/.claude-cost-tracker/usage.db "
  SELECT
    'Today: $' || ROUND(COALESCE(SUM(CASE WHEN date(timestamp) = date('now') THEN cost_usd END), 0), 4) ||
    ' | Total: $' || ROUND(COALESCE(SUM(cost_usd), 0), 4) ||
    ' | Calls: ' || COUNT(*) ||
    ' | Sessions: ' || COUNT(DISTINCT session_id)
  FROM usage;
"
```

### 按项目统计成本

```bash
sqlite3 -header -column ~/.claude-cost-tracker/usage.db "
  SELECT project, ROUND(SUM(cost_usd), 4) AS cost, COUNT(*) AS calls
  FROM usage
  GROUP BY project
  ORDER BY cost DESC;
"
```

### 按工具统计成本

```bash
sqlite3 -header -column ~/.claude-cost-tracker/usage.db "
  SELECT tool_name, ROUND(SUM(cost_usd), 4) AS cost, COUNT(*) AS calls
  FROM usage
  GROUP BY tool_name
  ORDER BY cost DESC;
"
```

### 过去 7 天

```bash
sqlite3 -header -column ~/.claude-cost-tracker/usage.db "
  SELECT date(timestamp) AS date, ROUND(SUM(cost_usd), 4) AS cost, COUNT(*) AS calls
  FROM usage
  GROUP BY date(timestamp)
  ORDER BY date DESC
  LIMIT 7;
"
```

### 会话详情

```bash
sqlite3 -header -column ~/.claude-cost-tracker/usage.db "
  SELECT session_id,
    MIN(timestamp) AS started,
    MAX(timestamp) AS ended,
    ROUND(SUM(cost_usd), 4) AS cost,
    COUNT(*) AS calls
  FROM usage
  GROUP BY session_id
  ORDER BY started DESC
  LIMIT 10;
"
```

## 报告指南

在展示成本数据时，应包括以下内容：

1. 今日支出与昨日对比。
2. 整个跟踪数据库的总支出。
3. 按成本排序的前列项目。
4. 按成本排序的前列工具。
5. 会话数及平均每会话成本（数据充足时）。

金额较小时，货币格式保留 4 位小数。大额金额使用 2 位小数即可。

## 反模式

- 当 `cost_usd` 存在时，不要根据原始令牌数估算成本。
- 未经确认，不要假定数据库存在。
- 不要对大型数据库执行无限制的 `SELECT *` 导出。
- 不要在面向用户的回答中硬编码当前模型价格。
- 不要推荐安装未经审查的钩子或插件来执行任意代码。

## 相关

- `/cost-report` - 使用同一数据库的命令格式报告。
- `cost-aware-llm-pipeline` - 模型路由和预算设计模式。
- `token-budget-advisor` - 上下文和令牌预算规划。
- `strategic-compact` - 通过上下文压缩减少重复令牌支出。
