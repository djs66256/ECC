---
description: 从成本跟踪器SQLite数据库生成本地Claude Code成本报告。
argument-hint: [csv]
translated_from: cost-report.md
translated_at: 2026-06-21
---

# 成本报告

对本地成本跟踪数据库执行查询，按日、项目、工具、会话显示支出报告。此命令假设成本跟踪钩子或插件已在`~/.claude-cost-tracker/usage.db`中写入使用记录。

## 此命令的工作方式

1. 检查`sqlite3`是否可用。
2. 检查`~/.claude-cost-tracker/usage.db`是否存在。
3. 对`usage`表执行聚合查询。
4. 显示紧凑报告，或如果参数为`csv`则将最近记录导出为CSV。

## 前提条件

数据库必须由本地成本跟踪器填充。如果文件不存在，告知用户跟踪器未设置，建议先安装或启用可靠的Claude Code成本跟踪钩子/插件。

```bash
test -f ~/.claude-cost-tracker/usage.db && echo "Database found" || echo "Database not found"
```

## 汇总查询

```bash
sqlite3 -header -column ~/.claude-cost-tracker/usage.db "
  SELECT
    ROUND(COALESCE(SUM(CASE WHEN date(timestamp) = date('now') THEN cost_usd END), 0), 4) AS today_cost,
    ROUND(COALESCE(SUM(CASE WHEN date(timestamp) = date('now', '-1 day') THEN cost_usd END), 0), 4) AS yesterday_cost,
    ROUND(COALESCE(SUM(cost_usd), 0), 4) AS total_cost,
    COUNT(*) AS total_calls,
    COUNT(DISTINCT session_id) AS sessions
  FROM usage;
"
```

## 按项目细分

```bash
sqlite3 -header -column ~/.claude-cost-tracker/usage.db "
  SELECT project, ROUND(SUM(cost_usd), 4) AS cost, COUNT(*) AS calls
  FROM usage
  GROUP BY project
  ORDER BY cost DESC;
"
```

## 按工具细分

```bash
sqlite3 -header -column ~/.claude-cost-tracker/usage.db "
  SELECT tool_name, ROUND(SUM(cost_usd), 4) AS cost, COUNT(*) AS calls
  FROM usage
  GROUP BY tool_name
  ORDER BY cost DESC;
"
```

## 最近7天

```bash
sqlite3 -header -column ~/.claude-cost-tracker/usage.db "
  SELECT date(timestamp) AS date, ROUND(SUM(cost_usd), 4) AS cost, COUNT(*) AS calls
  FROM usage
  GROUP BY date(timestamp)
  ORDER BY date DESC
  LIMIT 7;
"
```

## CSV导出

当用户请求`/cost-report csv`时，使用明确的列列表导出最新的使用记录：

```bash
sqlite3 -csv -header ~/.claude-cost-tracker/usage.db "
  SELECT timestamp, project, tool_name, input_tokens, output_tokens, cost_usd, session_id, model
  FROM usage
  ORDER BY timestamp DESC
  LIMIT 100;
"
```

## 报告格式

按以下格式格式化响应：

1. 汇总：今日、昨日、合计、调用次数、会话数。
2. 按项目：按总成本排序的项目排名。
3. 按工具：按总成本排序的工具排名。
4. 最近7天：日期、成本、调用次数。

金额低于1美元时使用小数点后4位。此命令不根据原始token估算费用，而是依赖于跟踪器写入的预先计算的`cost_usd`值。

## 来源

从`MayurBhavsar`的旧社区PR #1304中恢复。
