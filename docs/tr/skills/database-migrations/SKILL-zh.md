---
name: database-migrations
description: 数据库迁移最佳实践，涵盖 Schema 变更、数据迁移（migration）、回滚（rollback），并包括 PostgreSQL、MySQL 以及主流 ORM（Prisma、Drizzle、Django、TypeORM、golang-migrate）的零宕机部署。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# 数据库迁移模式 (Veritabani Migration Kaliplari)

面向生产系统的安全、可回滚的数据库 Schema 变更。

## 何时启用

- 创建或修改数据库表时
- 添加或移除列或索引时
- 执行数据迁移（data migration）时（backfill、转换）
- 规划零宕机（zero-downtime）Schema 变更时
- 为新项目搭建迁移工具时

## 基本原则

1. **每次变更都是一个迁移（migration）** — 永远不要手动修改生产数据库
2. **迁移在生产环境中只能前进** — 回滚使用新的 forward migration
3. **Schema 变更与数据迁移分离** — 永远不要在同一迁移中混用 DDL 和 DML
4. **迁移要在生产规模的数据上测试** — 在 100 行上能运行的迁移可能在 1000 万行上锁死
5. **迁移在生产环境运行后不可修改** — 永远不要编辑已在生产环境运行过的迁移

## 迁移安全检查清单

执行任何迁移之前：

- [ ] 迁移同时包含 UP 和 DOWN（或明确标记为不可回滚）
- [ ] 大表上无全表锁（使用 concurrent 操作）
- [ ] 新列包含默认值或可为空（永远不要无默认值添加 NOT NULL）
- [ ] 索引使用 concurrent 方式创建（对现有表不要使用 CREATE TABLE 内联创建）
- [ ] 数据 backfill 与 Schema 变更是分开的迁移
- [ ] 已在生产数据的副本上测试
- [ ] 回滚计划已文档化

## PostgreSQL 模式

### 安全添加列

```sql
-- 好：Nullable 列，无锁
ALTER TABLE users ADD COLUMN avatar_url TEXT;

-- 好：带默认值的列（Postgres 11+ 即时生效，无需重写）
ALTER TABLE users ADD COLUMN is_active BOOLEAN NOT NULL DEFAULT true;

-- 坏：无默认值的 NOT NULL 添加到现有表（需要全表重写）
ALTER TABLE users ADD COLUMN role TEXT NOT NULL;
-- 这会锁住该表并重写每一行
```

### 无宕机添加索引

```sql
-- 坏：在大表上会阻塞写入
CREATE INDEX idx_users_email ON users (email);

-- 好：不阻塞，允许并发写入
CREATE INDEX CONCURRENTLY idx_users_email ON users (email);

-- 注意：CONCURRENTLY 不能在事务块内执行
-- 大多数迁移工具需要特殊处理此情况
```

### 列重命名（零宕机）

在生产环境中绝不要直接重命名。使用 expand-contract 模式：

```sql
-- 步骤 1：添加新列（迁移 001）
ALTER TABLE users ADD COLUMN display_name TEXT;

-- 步骤 2：回填数据（迁移 002，数据迁移）
UPDATE users SET display_name = username WHERE display_name IS NULL;

-- 步骤 3：更新应用代码以读写两个列
-- 部署应用变更

-- 步骤 4：停止写入旧列，移除它（迁移 003）
ALTER TABLE users DROP COLUMN username;
```

### 安全删除列

```sql
-- 步骤 1：移除列的所有应用引用
-- 步骤 2：部署不引用该列的应用
-- 步骤 3：在后续迁移中删除该列
ALTER TABLE orders DROP COLUMN legacy_status;

-- 对于 Django：使用 SeparateDatabaseAndState 从模型中移除
-- 而不生成 DROP COLUMN（稍后在后续迁移中删除）
```

### 大数据迁移

```sql
-- 坏：在单个事务中更新所有行（锁表）
UPDATE users SET normalized_email = LOWER(email);

-- 好：带进度追踪的批量更新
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

### 工作流

```bash
# 从 Schema 变更创建迁移
npx prisma migrate dev --name add_user_avatar

# 在生产环境执行待处理的迁移
npx prisma migrate deploy

# 重置数据库（仅开发环境）
npx prisma migrate reset

# Schema 变更后重新生成客户端
npx prisma generate
```

### Schema 示例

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

### 自定义 SQL 迁移

对于 Prisma 无法表达的操（如 concurrent 索引、数据 backfill）：

```bash
# 创建空迁移，然后手动编辑 SQL
npx prisma migrate dev --create-only --name add_email_index
```

```sql
-- migrations/20240115_add_email_index/migration.sql
-- Prisma 无法生成 CONCURRENTLY，因此手动编写
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_users_email ON users (email);
```

## Drizzle (TypeScript/Node.js)

### 工作流

```bash
# 从 Schema 变更创建迁移
npx drizzle-kit generate

# 执行迁移
npx drizzle-kit migrate

# 直接推送 Schema（仅开发环境，无迁移文件）
npx drizzle-kit push
```

### Schema 示例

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

### 工作流

```bash
# 从模型变更创建迁移
python manage.py makemigrations

# 执行迁移
python manage.py migrate

# 显示迁移状态
python manage.py showmigrations

# 为自定义 SQL 创建空迁移
python manage.py makemigrations --empty app_name -n description
```

### 数据迁移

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
    pass  # 数据迁移，无需回滚

class Migration(migrations.Migration):
    dependencies = [("accounts", "0015_add_display_name")]

    operations = [
        migrations.RunPython(backfill_display_names, reverse_backfill),
    ]
```

## golang-migrate (Go)

### 工作流

```bash
# 创建迁移对
migrate create -ext sql -dir migrations -seq add_user_avatar

# 执行所有待处理的迁移
migrate -path migrations -database "$DATABASE_URL" up

# 回滚上一个迁移
migrate -path migrations -database "$DATABASE_URL" down 1

# 强制指定版本（修复 dirty 状态）
migrate -path migrations -database "$DATABASE_URL" force VERSION
```

### 迁移文件

```sql
-- migrations/000003_add_user_avatar.up.sql
ALTER TABLE users ADD COLUMN avatar_url TEXT;
CREATE INDEX CONCURRENTLY idx_users_avatar ON users (avatar_url) WHERE avatar_url IS NOT NULL;

-- migrations/000003_add_user_avatar.down.sql
DROP INDEX IF EXISTS idx_users_avatar;
ALTER TABLE users DROP COLUMN IF EXISTS avatar_url;
```

## 零宕机迁移策略

对于关键生产变更，遵循 expand-contract 模式：

```
阶段 1：EXPAND（扩展）
  - 添加新列或表（可为空或带默认值）
  - 部署：应用同时写入旧列（ESKI）和新列（YENI）
  - 回填现有数据

阶段 2：MIGRATE（迁移）
  - 部署：应用从新列（YENI）读取，同时写入两者（IKISINE）
  - 验证数据一致性

阶段 3：CONTRACT（收缩）
  - 部署：应用仅使用新列（YENI）
  - 在单独的迁移中删除旧列或表
```

### 时间线示例

```
第 1 天：迁移添加 new_status 列（可为空）
第 1 天：部署 App v2 — 同时写入 status 和 new_status
第 2 天：执行现有行的 backfill 迁移
第 3 天：部署 App v3 — 仅从 new_status 读取
第 7 天：迁移删除旧的 status 列
```

## 反模式

| 反模式 | 失败原因 | 更好的方法 |
|-------------|-------------|-----------------|
| 在生产环境手动执行 SQL | 无审计跟踪，不可重复 | 始终使用迁移文件 |
| 编辑已部署的迁移 | 造成环境间不一致 | 改为创建新的迁移 |
| 无默认值的 NOT NULL | 锁表，重写所有行 | 添加可为空列，回填数据，然后添加约束 |
| 在大表上内联创建索引 | 构建期间阻塞写入 | CREATE INDEX CONCURRENTLY |
| 在同一迁移中混合 Schema 和 Data | 回滚困难，长事务 | 使用独立的迁移 |
| 在移除代码之前删除列 | 缺少列导致应用错误 | 先移除代码，在后续部署中再删除列 |
