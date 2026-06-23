---
name: mysql-patterns
description: MySQL 和 MariaDB 用于生产后端的模式(schema)、查询、索引、事务、复制和连接池模式(patterns)。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# MySQL 模式(Patterns)

使用此技能(skill)时，适用于 MySQL 或 MariaDB 的模式(schema)设计、迁移(migration)、慢查询排查、队列式事务(transaction)、连接池(connection pool)或生产数据库配置。在应用特定功能的模式之前，建议先确认确切版本，因为 MySQL 和 MariaDB 在多个 SQL 细节上已经分化。

## 触发场景(Activation)

- 设计 MySQL 或 MariaDB 表、索引(index)和约束(constraint)
- 在大型生产表上执行迁移前进行审查
- 调试慢查询、锁等待(lock wait)、死锁(deadlock)或连接耗尽
- 添加键集分页(keyset pagination)、更新插入(upsert)、全文搜索(full-text search)、JSON 列或队列
- 配置应用连接池、只读副本、TLS 或慢查询日志

## 版本检查(Version Check)

首先确认引擎(engine)和版本：

```sql
SELECT VERSION();
SHOW VARIABLES LIKE 'version_comment';
```

当语法不同时，将 MySQL 和 MariaDB 的指引分开：

- MySQL 文档将行别名(row alias)作为 `ON DUPLICATE KEY UPDATE` 中 `VALUES(col)` 的替代方案；`VALUES(col)` 在该版本中已被弃用。
- MariaDB 文档将 `VALUES(col)` 作为在 `ON DUPLICATE KEY UPDATE` 中引用插入值的受支持方式；使用该语法可保持跨引擎兼容性。
- `SKIP LOCKED` 仅适用于队列类工作。它会跳过被锁定的行，可能返回不一致的数据视图，因此不要将其用于常规记账或对完整性敏感的读取操作。

## 模式(Schema)默认值

```sql
CREATE TABLE orders (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    account_id BIGINT UNSIGNED NOT NULL,
    status VARCHAR(32) NOT NULL,
    total DECIMAL(15, 2) NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at DATETIME NULL,
    PRIMARY KEY (id),
    KEY idx_orders_account_status_created (account_id, status, created_at),
    KEY idx_orders_active (account_id, deleted_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

默认选择：

| 使用场景 | 推荐 | 避免 |
| --- | --- | --- |
| 代理主键 | `BIGINT UNSIGNED AUTO_INCREMENT` | 对于可能超过 20 亿行的表使用 `INT` |
| UUID 查找键 | `BINARY(16)` 配合转换辅助函数 | 在热表上使用 `VARCHAR(36)` 主键 |
| 金额和精确数量 | `DECIMAL(p, s)` | `FLOAT` 或 `DOUBLE` |
| 面向用户的文本 | `utf8mb4` 表和索引 | MySQL 默认的 `utf8` / `utf8mb3` |
| 应用时间戳 | `DATETIME`，由应用管理 UTC | 假设 `DATETIME` 存储时区元数据 |
| 软删除 | `deleted_at DATETIME NULL` 加限定范围的索引 | 在没有索引的情况下过滤软删除的行 |
| 可扩展的状态值 | 查找表或受限的 `VARCHAR` | 当值频繁变化时使用 `ENUM` |

## 索引(Indexing)

复合索引(composite index)的顺序通常先放置等值谓词(equality predicate)，然后是范围或排序列：

```sql
CREATE INDEX idx_orders_account_status_created
    ON orders (account_id, status, created_at);

SELECT id, total
FROM orders
WHERE account_id = ?
  AND status = 'pending'
  AND created_at >= ?
ORDER BY created_at DESC
LIMIT 50;
```

在添加或更改索引之前使用 `EXPLAIN`：

```sql
EXPLAIN
SELECT id, total
FROM orders
WHERE account_id = 123 AND status = 'pending'
ORDER BY created_at DESC
LIMIT 50;
```

需要调查的信号：

| 字段 | 风险信号 |
| --- | --- |
| `type` | 在大型表上为 `ALL` |
| `key` | 存在选择性谓词时仍为 `NULL` |
| `rows` | 交互路径的行估算值非常高 |
| `Extra` | `Using temporary`、`Using filesort` 或宽泛的 `Using where` |

避免盲目添加索引。每个索引都会增加写入成本、迁移时间、备份大小和缓冲池(buffer pool)压力。

## 查询模式(Query Patterns)

### 更新插入(Upsert)

跨引擎兼容的形式：

```sql
INSERT INTO user_settings (user_id, setting_key, setting_value)
VALUES (?, ?, ?)
ON DUPLICATE KEY UPDATE
    setting_value = VALUES(setting_value),
    updated_at = CURRENT_TIMESTAMP;
```

MySQL 行别名(row alias)形式：

```sql
INSERT INTO user_settings (user_id, setting_key, setting_value)
VALUES (?, ?, ?) AS new
ON DUPLICATE KEY UPDATE
    setting_value = new.setting_value,
    updated_at = CURRENT_TIMESTAMP;
```

仅在确认目标为 MySQL 后使用行别名形式。对于 MariaDB 或 MySQL/MariaDB 混合集群，请使用 `VALUES(col)`。

### 键集分页(Keyset Pagination)

```sql
SELECT id, name, created_at
FROM products
WHERE (created_at, id) < (?, ?)
ORDER BY created_at DESC, id DESC
LIMIT 50;
```

使用与游标(cursor)匹配的索引来支持它：

```sql
CREATE INDEX idx_products_created_id ON products (created_at, id);
```

不要在大型表上使用深度 `OFFSET` 分页；这会导致服务器在返回页面之前扫描并丢弃大量行。

### JSON 字段(JSON Fields)

JSON 列用于扩展数据，而非需要大量关系过滤或约束的字段。

```sql
CREATE TABLE events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    payload JSON NOT NULL,
    event_type VARCHAR(64)
        GENERATED ALWAYS AS (JSON_UNQUOTE(JSON_EXTRACT(payload, '$.type'))) STORED,
    KEY idx_events_type (event_type)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

对于频繁查询的 JSON 路径，暴露一个生成列(generated column)并为其建立索引。将外键、所有权、租户和生命周期字段保持为关系型。

### 全文搜索(Full-Text Search)

```sql
ALTER TABLE articles ADD FULLTEXT KEY ft_articles_title_body (title, body);

SELECT id, title, MATCH(title, body) AGAINST (? IN NATURAL LANGUAGE MODE) AS score
FROM articles
WHERE MATCH(title, body) AGAINST (? IN NATURAL LANGUAGE MODE)
ORDER BY score DESC
LIMIT 20;
```

当需要容错拼写、复杂排序、跨表面板(facet)或内置全文搜索之外的语言特定分析时，使用外部搜索引擎。

## 事务(Transactions)

保持事务简短，并以一致的顺序锁定行：

```sql
START TRANSACTION;

SELECT id, balance
FROM accounts
WHERE id IN (?, ?)
ORDER BY id
FOR UPDATE;

UPDATE accounts SET balance = balance - ? WHERE id = ?;
UPDATE accounts SET balance = balance + ? WHERE id = ?;

COMMIT;
```

死锁(deadlock)和锁等待(lock wait)检查清单：

- 跨代码路径以确定性顺序锁定行。
- 在开启事务之前完成外部 API 调用，而非在事务内部进行。
- 为 `UPDATE`、`DELETE` 和锁定读取中使用的谓词添加索引。
- 遇到死锁时，回滚并用有限的预算重试整个事务。
- 在死锁发生后尽快捕获 `SHOW ENGINE INNODB STATUS\G`；后续事件会覆盖该信息。

队列式工作者抢占(worker claim)：

```sql
START TRANSACTION;

SELECT id
FROM jobs
WHERE status = 'pending'
ORDER BY created_at
LIMIT 1
FOR UPDATE SKIP LOCKED;

UPDATE jobs
SET status = 'processing', started_at = CURRENT_TIMESTAMP
WHERE id = ?;

COMMIT;
```

仅在队列类工作负载中使用 `SKIP LOCKED`，其中跳过锁定行是可以接受的。它不是常规事务一致性的替代方案。

## 连接池(Connection Pools)

SQLAlchemy 示例：

```python
from sqlalchemy import create_engine

engine = create_engine(
    "mysql+mysqlconnector://app:secret@db.internal/app",
    pool_size=10,
    max_overflow=5,
    pool_timeout=30,
    pool_recycle=240,
    pool_pre_ping=True,
    connect_args={"connect_timeout": 5},
)
```

Node.js `mysql2` 示例：

```javascript
import mysql from 'mysql2/promise';

const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0,
  enableKeepAlive: true,
  keepAliveInitialDelay: 30000,
});

const [rows] = await pool.execute(
  'SELECT id, total FROM orders WHERE account_id = ? LIMIT 50',
  [accountId],
);
```

保持应用连接池回收时间低于服务器的 `wait_timeout`。如果服务器使用 `wait_timeout = 300`，则 `pool_recycle` 设置为 240 秒左右是合理的；`pool_pre_ping` 仍有助于从网络和故障切换事件中恢复。

## 诊断(Diagnostics)

有用的一线排查命令：

```sql
SHOW FULL PROCESSLIST;
SHOW ENGINE INNODB STATUS\G;
SHOW VARIABLES LIKE 'slow_query_log';
SHOW VARIABLES LIKE 'long_query_time';
```

在受控环境中启用慢查询日志：

```sql
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;
SET GLOBAL log_queries_not_using_indexes = 'ON';
```

仅在安全执行查询时才使用 `EXPLAIN ANALYZE`。它会实际运行语句，在处理生产级数据时可能代价高昂。

## 复制(Replication)

只读副本可能发生延迟。不要在写入后立即将读己写(read-your-own-write)路径、结账流程、权限检查或幂等性键读取路由到副本。

```sql
-- MySQL 传统术语，在现有集群中仍常见
SHOW SLAVE STATUS\G;

-- 支持的新术语（如可用）
SHOW REPLICA STATUS\G;
```

在标准化使用某个命令前，先检查引擎/版本。监控副本 SQL 线程健康、IO 线程健康和延迟，而不仅仅是 TCP 连接是否存活。

## 安全(Security)

```sql
CREATE USER 'app'@'%' IDENTIFIED BY 'use-a-secret-manager';
GRANT SELECT, INSERT, UPDATE, DELETE ON appdb.* TO 'app'@'%';

ALTER USER 'app'@'%' REQUIRE SSL;

SELECT user, host
FROM mysql.user
WHERE user = '';

DROP USER IF EXISTS ''@'localhost';
DROP USER IF EXISTS ''@'%';
```

安全审查要点：

- 不要向应用用户授予 `ALL PRIVILEGES` 或 `*.*` 权限。
- 当应用用户流量跨越主机或网络时，要求使用 TLS。
- 将凭证存储在平台密钥管理器中，而非示例、脚本或仓库文件中。
- 将迁移/管理用户与运行时应用用户分离。
- 在调整性能之前，审计公网暴露情况并绑定地址。

## 配置(Configuration)

专用数据库主机的示例起点：

```ini
[mysqld]
innodb_buffer_pool_size = 4G
innodb_flush_log_at_trx_commit = 1
sync_binlog = 1

max_connections = 300
thread_cache_size = 50

wait_timeout = 300
interactive_timeout = 300
innodb_lock_wait_timeout = 10

slow_query_log = ON
long_query_time = 1
log_queries_not_using_indexes = ON

log_bin = mysql-bin
binlog_format = ROW
binlog_expire_logs_seconds = 604800
```

将配置值视为审查的起点，而非通用预设。根据工作负载、硬件、备份策略和恢复目标来确定内存、连接数、日志保留和持久性设置的大小。

## 反模式(Anti-Patterns)

| 反模式 | 风险 | 更好的模式 |
| --- | --- | --- |
| 热路径中使用 `SELECT *` | 过度获取且客户端脆弱 | 选择明确的列 |
| 深度 `OFFSET` 分页 | 线性扫描和慢速页面 | 键集分页(Keyset pagination) |
| 外键连接没有索引 | 慢速连接和锁密集型删除 | 有意为 FK 列建立索引 |
| 长事务 | 锁等待和大量撤销历史 | 提交小单位的工作 |
| 直接对 `mysql.user` 执行 DML | 授权表损坏风险 | 使用 `CREATE USER`、`ALTER USER`、`DROP USER` |
| 应用用户拥有管理员权限 | 高爆炸半径 | 最小权限的运行时用户 |
| 池回收时间超过 `wait_timeout` | 过时的池连接 | 在超时之前回收并预检 |
| 写入后读取副本 | 过时的用户界面状态 | 将读己写(read-after-write)流程固定到主库 |

## 输出预期(Output Expectations)

当此技能用于审查时，应返回：

1. 引擎/版本假设。
2. 最高风险的正确性、锁、安全和迁移问题。
3. 针对安全路径的确切 SQL 或代码更改。
4. 验证计划：`EXPLAIN`、迁移预演、锁/死锁检查以及回滚标准。
5. 任何影响建议的 MySQL/MariaDB 语法差异。

## 相关内容(Related)

- 技能(Skill): `postgres-patterns` — PostgreSQL 专用的模式和查询模式
- 技能(Skill): `database-migrations` — 迁移规划和上线安全
- 技能(Skill): `backend-patterns` — API 和服务层模式
- 技能(Skill): `security-review` — 密钥处理、认证和最小权限
- 代理(Agent): `database-reviewer` — 更广泛的数据库审查工作流
