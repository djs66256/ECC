---
name: postgres-patterns
description: 用于查询优化、模式设计、索引和安全的 PostgreSQL 数据库模式（Patterns）。基于 Supabase 最佳实践。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# PostgreSQL 模式 (Patterns)

PostgreSQL 最佳实践的快速参考。详细指南请使用 `database-reviewer` agent。

## 何时启用 (When to Activate)

- 编写 SQL 查询或迁移（migration）时
- 设计数据库模式（schema）时
- 排查慢查询时
- 实施行级安全（Row Level Security）时
- 设置连接池（Connection Pooling）时

## 快速参考 (Quick Reference)

### 索引速查表 (Index Cheat Sheet)

| 查询模式 (Query Pattern) | 索引类型 (Index Type) | 示例 (Example) |
|--------------|------------|---------|
| `WHERE col = value` | B-tree（默认） | `CREATE INDEX idx ON t (col)` |
| `WHERE col > value` | B-tree | `CREATE INDEX idx ON t (col)` |
| `WHERE a = x AND b > y` | 复合索引 (Composite) | `CREATE INDEX idx ON t (a, b)` |
| `WHERE jsonb @> '{}'` | GIN | `CREATE INDEX idx ON t USING gin (col)` |
| `WHERE tsv @@ query` | GIN | `CREATE INDEX idx ON t USING gin (col)` |
| 时间序列范围 | BRIN | `CREATE INDEX idx ON t USING brin (col)` |

### 数据类型快速参考 (Data Type Quick Reference)

| 使用场景 (Use Case) | 正确类型 (Correct Type) | 避免 (Avoid) |
|----------|-------------|-------|
| ID | `bigint` | `int`、随机 UUID |
| 字符串 (String) | `text` | `varchar(255)` |
| 时间戳 (Timestamp) | `timestamptz` | `timestamp` |
| 金额 | `numeric(10,2)` | `float` |
| 标志 (Flag) | `boolean` | `varchar`、`int` |

### 常见模式 (Common Patterns)

**复合索引顺序 (Composite Index Order):**
```sql
-- 先等值列，后范围列
CREATE INDEX idx ON orders (status, created_at);
-- 适用于：WHERE status = 'pending' AND created_at > '2024-01-01'
```

**覆盖索引 (Covering Index):**
```sql
CREATE INDEX idx ON users (email) INCLUDE (name, created_at);
-- 避免对 SELECT email, name, created_at 进行回表查询
```

**部分索引 (Partial Index):**
```sql
CREATE INDEX idx ON users (email) WHERE deleted_at IS NULL;
-- 更小的索引，仅包含活跃用户
```

**RLS 策略（优化后）:**
```sql
CREATE POLICY policy ON orders
  USING ((SELECT auth.uid()) = user_id);  -- 包装在 SELECT 中！
```

**UPSERT:**
```sql
INSERT INTO settings (user_id, key, value)
VALUES (123, 'theme', 'dark')
ON CONFLICT (user_id, key)
DO UPDATE SET value = EXCLUDED.value;
```

**游标分页 (Cursor Pagination):**
```sql
SELECT * FROM products WHERE id > $last_id ORDER BY id LIMIT 20;
-- O(1) 性能对比 OFFSET 的 O(n)
```

**队列处理 (Queue Processing):**
```sql
UPDATE jobs SET status = 'processing'
WHERE id = (
  SELECT id FROM jobs WHERE status = 'pending'
  ORDER BY created_at LIMIT 1
  FOR UPDATE SKIP LOCKED
) RETURNING *;
```

### 反模式检测 (Anti-Pattern Detection)

```sql
-- 查找未索引的外键 (foreign key)
SELECT conrelid::regclass, a.attname
FROM pg_constraint c
JOIN pg_attribute a ON a.attrelid = c.conrelid AND a.attnum = ANY(c.conkey)
WHERE c.contype = 'f'
  AND NOT EXISTS (
    SELECT 1 FROM pg_index i
    WHERE i.indrelid = c.conrelid AND a.attnum = ANY(i.indkey)
  );

-- 查找慢查询
SELECT query, mean_exec_time, calls
FROM pg_stat_statements
WHERE mean_exec_time > 100
ORDER BY mean_exec_time DESC;

-- 检查表膨胀 (table bloat)
SELECT relname, n_dead_tup, last_vacuum
FROM pg_stat_user_tables
WHERE n_dead_tup > 1000
ORDER BY n_dead_tup DESC;
```

### 配置模板 (Configuration Template)

```sql
-- 连接限制（根据 RAM 调整）
ALTER SYSTEM SET max_connections = 100;
ALTER SYSTEM SET work_mem = '8MB';

-- 超时设置
ALTER SYSTEM SET idle_in_transaction_session_timeout = '30s';
ALTER SYSTEM SET statement_timeout = '30s';

-- 监控
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- 安全默认设置
REVOKE ALL ON SCHEMA public FROM public;

SELECT pg_reload_conf();
```

## 相关 (Related)

- Agent: `database-reviewer` - 完整数据库审查工作流
- Skill: `clickhouse-io` - ClickHouse 分析模式 (Analytics Patterns)
- Skill: `backend-patterns` - API 和后端模式 (Backend Patterns)

---

*基于 Supabase Agent Skills（致谢：Supabase 团队）（MIT 许可证）*
