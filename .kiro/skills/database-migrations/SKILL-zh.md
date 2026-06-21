---
name: database-migrations
description: >
  涵盖 PostgreSQL、MySQL 及常见 ORM（Prisma、Drizzle、Django、TypeORM、golang-migrate）
  中关于数据库模式变更、数据迁移、回滚和零停机部署的最佳实践。在规划或实施数据库
  模式变更时使用。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 数据库迁移模式 (Database Migration Patterns)

面向生产系统的安全、可逆的数据库模式变更。

## 何时激活 (When to Activate)

- 创建或修改数据库表
- 添加/删除列或索引
- 运行数据迁移（回填、转换）
- 规划零停机模式变更
- 为新项目设置迁移工具链

## 核心原则 (Core Principles)

1. **每次变更都是一次迁移** — 切勿手动修改生产数据库
2. **迁移在生产环境中仅向前推进** — 回滚通过新的正向迁移实现
3. **模式迁移与数据迁移分离** — 切勿在一次迁移中混合 DDL 和 DML
4. **使用生产级数据量测试迁移** — 在 100 行上能跑的迁移，可能在 1000 万行上锁表
5. **迁移一旦部署即不可变** — 切勿编辑已在生产环境运行过的迁移

## 迁移安全检查清单 (Migration Safety Checklist)

在应用任何迁移之前：

- [ ] 迁移同时包含 UP 和 DOWN（或明确标记为不可逆）
- [ ] 对大表不会造成全表锁（使用并发操作）
- [ ] 新列设有默认值或可为空（切勿在不带默认值的情况下添加 NOT NULL）
- [ ] 索引通过并发方式创建（对于已有表，不要内联在 CREATE TABLE 中）
- [ ] 数据回填与模式变更为独立的迁移
- [ ] 已针对生产数据副本进行测试
- [ ] 回滚方案已记录

## PostgreSQL 模式 (PostgreSQL Patterns)

### 安全添加列 (Adding a Column Safely)

```sql
-- GOOD: Nullable column, no lock
ALTER TABLE users ADD COLUMN avatar_url TEXT;

-- GOOD: Column with default (Postgres 11+ is instant, no rewrite)
ALTER TABLE users ADD COLUMN is_active BOOLEAN NOT NULL DEFAULT true;

-- BAD: NOT NULL without default on existing table (requires full rewrite)
ALTER TABLE users ADD COLUMN role TEXT NOT NULL;
-- This locks the table and rewrites every row
```

### 无停机添加索引 (Adding an Index Without Downtime)

```sql
-- BAD: Blocks writes on large tables
CREATE INDEX idx_users_email ON users (email);

-- GOOD: Non-blocking, allows concurrent writes
CREATE INDEX CONCURRENTLY idx_users_email ON users (email);

-- Note: CONCURRENTLY cannot run inside a transaction block
-- Most migration tools need special handling for this
```

### 重命名列（零停机）(Renaming a Column (Zero-Downtime))

切勿在生产环境中直接重命名。使用展开-收缩模式 (expand-contract pattern)：

```sql
-- Step 1: Add new column (migration 001)
ALTER TABLE users ADD COLUMN display_name TEXT;

-- Step 2: Backfill data (migration 002, data migration)
UPDATE users SET display_name = username WHERE display_name IS NULL;

-- Step 3: Update application code to read/write both columns
-- Deploy application changes

-- Step 4: Stop writing to old column, drop it (migration 003)
ALTER TABLE users DROP COLUMN username;
```

### 安全删除列 (Removing a Column Safely)

```sql
-- Step 1: Remove all application references to the column
-- Step 2: Deploy application without the column reference
-- Step 3: Drop column in next migration
ALTER TABLE orders DROP COLUMN legacy_status;

-- For Django: use SeparateDatabaseAndState to remove from model
-- without generating DROP COLUMN (then drop in next migration)
```

### 大型数据迁移 (Large Data Migrations)

```sql
-- BAD: Updates all rows in one transaction (locks table)
UPDATE users SET normalized_email = LOWER(email);

-- GOOD: Batch update with progress
DO $$
DECLARE
  batch_size INT := 10000;
  rows_updated INT;
BEGIN
  LOOP
    UPDATE users
    SET normalized_email = LOWER(email)
    WHERE id IN (
      SELECT id FROM users
      WHERE normalized_email IS NULL
      LIMIT batch_size
      FOR UPDATE SKIP LOCKED
    );
    GET DIAGNOSTICS rows_updated = ROW_COUNT;
    RAISE NOTICE 'Updated % rows', rows_updated;
    EXIT WHEN rows_updated = 0;
    COMMIT;
  END LOOP;
END $$;
```

## Prisma (TypeScript/Node.js)

### 工作流 (Workflow)

```bash
# Create migration from schema changes
npx prisma migrate dev --name add_user_avatar

# Apply pending migrations in production
npx prisma migrate deploy

# Reset database (dev only)
npx prisma migrate reset

# Generate client after schema changes
npx prisma generate
```

### 模式示例 (Schema Example)

```prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  avatarUrl String?  @map("avatar_url")
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")
  orders    Order[]

  @@map("users")
  @@index([email])
}
```

### 自定义 SQL 迁移 (Custom SQL Migration)

对于 Prisma 无法表达的操作（并发索引、数据回填）：

```bash
# Create empty migration, then edit the SQL manually
npx prisma migrate dev --create-only --name add_email_index
```

```sql
-- migrations/20240115_add_email_index/migration.sql
-- Prisma cannot generate CONCURRENTLY, so we write it manually
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_users_email ON users (email);
```

## Drizzle (TypeScript/Node.js)

### 工作流 (Workflow)

```bash
# Generate migration from schema changes
npx drizzle-kit generate

# Apply migrations
npx drizzle-kit migrate

# Push schema directly (dev only, no migration file)
npx drizzle-kit push
```

### 模式示例 (Schema Example)

```typescript
import { pgTable, text, timestamp, uuid, boolean } from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: uuid("id").primaryKey().defaultRandom(),
  email: text("email").notNull().unique(),
  name: text("name"),
  isActive: boolean("is_active").notNull().default(true),
  createdAt: timestamp("created_at").notNull().defaultNow(),
  updatedAt: timestamp("updated_at").notNull().defaultNow(),
});
```

## Django (Python)

### 工作流 (Workflow)

```bash
# Generate migration from model changes
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Show migration status
python manage.py showmigrations

# Generate empty migration for custom SQL
python manage.py makemigrations --empty app_name -n description
```

### 数据迁移 (Data Migration)

```python
from django.db import migrations

def backfill_display_names(apps, schema_editor):
    User = apps.get_model("accounts", "User")
    batch_size = 5000
    users = User.objects.filter(display_name="")
    while users.exists():
        batch = list(users[:batch_size])
        for user in batch:
            user.display_name = user.username
        User.objects.bulk_update(batch, ["display_name"], batch_size=batch_size)

def reverse_backfill(apps, schema_editor):
    pass  # Data migration, no reverse needed

class Migration(migrations.Migration):
    dependencies = [("accounts", "0015_add_display_name")]

    operations = [
        migrations.RunPython(backfill_display_names, reverse_backfill),
    ]
```

### SeparateDatabaseAndState

从 Django 模型中删除列，但暂不从数据库中实际删除该列：

```python
class Migration(migrations.Migration):
    operations = [
        migrations.SeparateDatabaseAndState(
            state_operations=[
                migrations.RemoveField(model_name="user", name="legacy_field"),
            ],
            database_operations=[],  # Don't touch the DB yet
        ),
    ]
```

## golang-migrate (Go)

### 工作流 (Workflow)

```bash
# Create migration pair
migrate create -ext sql -dir migrations -seq add_user_avatar

# Apply all pending migrations
migrate -path migrations -database "$DATABASE_URL" up

# Rollback last migration
migrate -path migrations -database "$DATABASE_URL" down 1

# Force version (fix dirty state)
migrate -path migrations -database "$DATABASE_URL" force VERSION
```

### 迁移文件 (Migration Files)

```sql
-- migrations/000003_add_user_avatar.up.sql
ALTER TABLE users ADD COLUMN avatar_url TEXT;
CREATE INDEX CONCURRENTLY idx_users_avatar ON users (avatar_url) WHERE avatar_url IS NOT NULL;

-- migrations/000003_add_user_avatar.down.sql
DROP INDEX IF EXISTS idx_users_avatar;
ALTER TABLE users DROP COLUMN IF EXISTS avatar_url;
```

## 零停机迁移策略 (Zero-Downtime Migration Strategy)

对于关键的生产环境变更，遵循展开-收缩模式 (expand-contract pattern)：

```
Phase 1: EXPAND
  - Add new column/table (nullable or with default)
  - Deploy: app writes to BOTH old and new
  - Backfill existing data

Phase 2: MIGRATE
  - Deploy: app reads from NEW, writes to BOTH
  - Verify data consistency

Phase 3: CONTRACT
  - Deploy: app only uses NEW
  - Drop old column/table in separate migration
```

### 时间线示例 (Timeline Example)

```
Day 1: Migration adds new_status column (nullable)
Day 1: Deploy app v2 — writes to both status and new_status
Day 2: Run backfill migration for existing rows
Day 3: Deploy app v3 — reads from new_status only
Day 7: Migration drops old status column
```

## 反模式 (Anti-Patterns)

| 反模式 (Anti-Pattern) | 失败原因 (Why It Fails) | 更好的做法 (Better Approach) |
|----------------------|------------------------|-----------------------------|
| 在生产环境手动执行 SQL | 无审计追踪，不可重复 | 始终使用迁移文件 |
| 编辑已部署的迁移 | 导致环境间漂移 | 创建新的迁移替代 |
| 无默认值的 NOT NULL | 锁表，重写所有行 | 先添加可空列、回填数据，再添加约束 |
| 在大表上内联创建索引 | 构建期间阻塞写入 | 使用 `CREATE INDEX CONCURRENTLY` |
| 模式与数据混在一次迁移中 | 难以回滚，事务过长 | 分开为独立迁移 |
| 先删列后删代码 | 应用因缺少列而报错 | 先移除代码，再在下次部署时删列 |

## 何时使用本技能 (When to Use This Skill)

- 规划数据库模式变更
- 实施零停机迁移
- 设置迁移工具链
- 排查迁移问题
- 审查迁移相关的拉取请求
