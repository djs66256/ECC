---
name: postgres-patterns
description: PostgreSQL 数据库模式，用于查询优化、模式设计、索引和安全。基于 Supabase 最佳实践。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# PostgreSQL 模式 (Patrones PostgreSQL)

PostgreSQL 最佳实践快速参考。如需详细指导，请使用 `database-reviewer` agent。

## 何时使用 (Cuando Activar)

- 编写 SQL 查询或迁移脚本
- 设计数据库模式
- 诊断慢查询
- 实现行级安全（Row Level Security）
- 配置连接池（connection pooling）

## 快速参考 (Referencia Rapida)

### 索引表 (Tabla de Indices)

| 查询模式 (Patron de Consulta) | 索引类型 (Tipo de Indice) | 示例 (Ejemplo) |
|-------------------|----------------|---------|
| `WHERE col = value` | B-tree（默认） | `CREATE INDEX idx ON t (col)` |
| `WHERE col > value` | B-tree | `CREATE INDEX idx ON t (col)` |
| `WHERE a = x AND b > y` | 复合索引（Compuesto） | `CREATE INDEX idx ON t (a, b)` |
| `WHERE jsonb @> '{}'` | GIN | `CREATE INDEX idx ON t USING gin (col)` |
| `WHERE tsv @@ query` | GIN | `CREATE INDEX idx ON t USING gin (col)` |
| 时间序列范围（Rangos de series temporales） | BRIN | `CREATE INDEX idx ON t USING brin (col)` |

### 数据类型快速参考 (Referencia Rapida de Tipos de Datos)

| 使用场景 (Caso de Uso) | 正确类型 (Tipo Correcto) | 避免 (Evitar) |
|-------------|--------------|--------|
| 标识符（IDs） | `bigint` | `int`、随机 UUID |
| 字符串（Cadenas） | `text` | `varchar(255)` |
| 时间戳（Timestamps） | `timestamptz` | `timestamp` |
| 金额（Dinero） | `numeric(10,2)` | `float` |
| 标记（Flags） | `boolean` | `varchar`、`int` |

### 常见模式 (Patrones Comunes)

**复合索引列顺序:**
```sql
-- 相等条件列优先，范围条件列其次
CREATE INDEX idx ON orders (status, created_at);
-- 适用于：WHERE status = 'pending' AND created_at > '2024-01-01'
```

**覆盖索引 (Indice de Cobertura):**
```sql
CREATE INDEX idx ON users (email) INCLUDE (name, created_at);
-- 避免对 SELECT email, name, created_at 进行回表查询
```

**部分索引 (Indice Parcial):**
```sql
CREATE INDEX idx ON users (email) WHERE deleted_at IS NULL;
-- 索引更小，仅包含活跃用户
```

**RLS 策略（优化版）:**
```sql
CREATE POLICY policy ON orders
  USING ((SELECT auth.uid()) = user_id);  -- 务必用 SELECT 包裹！
```

**UPSERT:**
```sql
INSERT INTO settings (user_id, key, value)
VALUES (123, 'theme', 'dark')
ON CONFLICT (user_id, key)
DO UPDATE SET value = EXCLUDED.value;
```

**游标分页 (Paginacion por Cursor):**
```sql
SELECT * FROM products WHERE id > $last_id ORDER BY id LIMIT 20;
-- O(1) 复杂度 vs OFFSET 的 O(n) 复杂度
```

**队列处理 (Procesamiento de Cola):**
```sql
UPDATE jobs SET status = 'processing'
WHERE id = (
  SELECT id FROM jobs WHERE status = 'pending'
  ORDER BY created_at LIMIT 1
  FOR UPDATE SKIP LOCKED
) RETURNING *;
```

### 反模式检测 (Deteccion de Anti-Patrones)

```sql
-- 查找缺少索引的外键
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

-- 检查表膨胀（bloat）
SELECT relname, n_dead_tup, last_vacuum
FROM pg_stat_user_tables
WHERE n_dead_tup > 1000
ORDER BY n_dead_tup DESC;
```

### 配置模板 (Plantilla de Configuracion)

```sql
-- 连接限制（根据 RAM 调整）
ALTER SYSTEM SET max_connections = 100;
ALTER SYSTEM SET work_mem = '8MB';

-- 超时设置
ALTER SYSTEM SET idle_in_transaction_session_timeout = '30s';
ALTER SYSTEM SET statement_timeout = '30s';

-- 监控
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- 安全默认值
REVOKE ALL ON SCHEMA public FROM public;

SELECT pg_reload_conf();
```

## 相关 (Relacionado)

- Agent: `database-reviewer` — 完整的数据库审查工作流
- Skill: `clickhouse-io` — ClickHouse 分析模式
- Skill: `backend-patterns` — API 和后端模式

---

*基于 Supabase Agent Skills（致谢：Supabase 团队）（MIT 许可证）*
