---
name: database-migrations
description: PostgreSQL、MySQL 以及常见 ORM（Prisma、Drizzle、Kysely、Django、TypeORM、golang-migrate）的数据库迁移最佳实践，涵盖模式变更、数据迁移、回滚和零停机部署。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 数据库迁移模式 (Patrones de Migración de Base de Datos)

面向生产系统的安全、可回滚的数据库模式变更。

## 何时启用 (Cuando Activar)

- 创建或修改数据库表
- 添加/删除列或索引
- 执行数据迁移（回填、转换）
- 规划零停机模式变更
- 为新项目配置迁移工具

## 基本原则 (Principios Fundamentales)

1. **每次变更都是一次迁移** — 绝不手动修改生产数据库
2. **生产环境中迁移只能向前** — 回滚使用新的向前迁移
3. **模式迁移与数据迁移分离** — 绝不在一次迁移中混用 DDL 和 DML
4. **针对生产级数据量测试迁移** — 在 100 行上能正常工作的迁移可能在 1000 万行上阻塞
5. **迁移一旦部署即为不可变** — 绝不编辑已在生产环境中执行过的迁移

## 迁移安全检查清单

在应用任何迁移之前：

- [ ] 迁移同时包含 UP 和 DOWN（或明确标记为不可逆）
- [ ] 大表上无全表锁（使用并发操作）
- [ ] 新列具有默认值或可为 null（绝不添加无默认值的 NOT NULL）
- [ ] 索引以并发方式创建（对已有表不要内联在 CREATE TABLE 中）
- [ ] 数据回填是与模式变更分离的迁移
- [ ] 已针对生产数据副本进行测试
- [ ] 已记录回滚计划

## PostgreSQL 模式

### 安全添加列

```sql
-- 正确：可为 null 的列，无锁
ALTER TABLE users ADD COLUMN avatar_url TEXT;

-- 正确：带默认值的列（Postgres 11+ 即时生效，无需重写）
ALTER TABLE users ADD COLUMN is_active BOOLEAN NOT NULL DEFAULT true;

-- 错误：在已有表上添加 NOT NULL 且无默认值（需要完全重写）
ALTER TABLE users ADD COLUMN role TEXT NOT NULL;
-- 这会锁住表并重写每一行
```

### 无停机添加索引

```sql
-- 错误：在大表上阻塞写入
CREATE INDEX idx_users_email ON users (email);

-- 正确：非阻塞，允许并发写入
CREATE INDEX CONCURRENTLY idx_users_email ON users (email);

-- 注意：CONCURRENTLY 不能在事务块内执行
-- 大多数迁移工具需要特殊处理
```

### 重命名列（零停机）

绝不在生产环境中直接重命名。使用 expand-contract 模式：

```sql
-- 步骤 1：添加新列（迁移 001）
ALTER TABLE users ADD COLUMN display_name TEXT;

-- 步骤 2：数据回填（迁移 002，数据迁移）
UPDATE users SET display_name = username WHERE display_name IS NULL;

-- 步骤 3：更新应用代码以同时读写两列
-- 部署应用变更

-- 步骤 4：停止写入旧列，删除旧列（迁移 003）
ALTER TABLE users DROP COLUMN username;
```

### 安全删除列

```sql
-- 步骤 1：删除应用中对该列的所有引用
-- 步骤 2：部署不含该列引用的应用
-- 步骤 3：在下次迁移中删除该列
ALTER TABLE orders DROP COLUMN legacy_status;

-- 对于 Django：使用 SeparateDatabaseAndState 从模型中删除
-- 而不生成 DROP COLUMN（然后在下次迁移中删除）
```

### 大数据迁移

```sql
-- 错误：在一个事务中更新所有行（锁表）
UPDATE users SET normalized_email = LOWER(email);

-- 正确：批量更新，带进度控制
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
# 根据模式变更创建迁移
npx prisma migrate dev --name add_user_avatar

# 在生产环境应用待处理迁移
npx prisma migrate deploy

# 重置数据库（仅开发环境）
npx prisma migrate reset

# 模式变更后生成客户端
npx prisma generate
```

### 模式示例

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

对于 Prisma 无法表达的操作（并发索引、数据回填）：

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
# 根据模式变更生成迁移
npx drizzle-kit generate

# 应用迁移
npx drizzle-kit migrate

# 直接将模式推送到数据库（仅开发环境，无迁移文件）
npx drizzle-kit push
```

### 模式示例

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

## Kysely (TypeScript/Node.js)

### 工作流（kysely-ctl）

```bash
# 初始化配置文件（kysely.config.ts）
kysely init

# 创建新的迁移文件
kysely migrate make add_user_avatar

# 应用所有待处理迁移
kysely migrate latest

# 回滚最后一次迁移
kysely migrate down

# 显示迁移状态
kysely migrate list
```

### 迁移文件

```typescript
// migrations/2024_01_15_001_create_user_profile.ts
import { type Kysely, sql } from 'kysely'

// 重要提示：始终使用 Kysely<any>，不要使用你的类型化 DB 接口。
// 迁移在时间上是冻结的，不应依赖于当前的模式类型。
export async function up(db: Kysely<any>): Promise<void> {
  await db.schema
    .createTable('user_profile')
    .addColumn('id', 'serial', (col) => col.primaryKey())
    .addColumn('email', 'varchar(255)', (col) => col.notNull().unique())
    .addColumn('avatar_url', 'text')
    .addColumn('created_at', 'timestamp', (col) =>
      col.defaultTo(sql`now()`).notNull()
    )
    .execute()

  await db.schema
    .createIndex('idx_user_profile_avatar')
    .on('user_profile')
    .column('avatar_url')
    .execute()
}

export async function down(db: Kysely<any>): Promise<void> {
  await db.schema.dropTable('user_profile').execute()
}
```

### 编程式迁移器 (Migrador Programático)

```typescript
import { Migrator, FileMigrationProvider } from 'kysely'
import { promises as fs } from 'fs'
import * as path from 'path'
// 仅 ESM — CJS 可直接使用 __dirname
import { fileURLToPath } from 'url'
const migrationFolder = path.join(
  path.dirname(fileURLToPath(import.meta.url)),
  './migrations',
)

// `db` 是你的 Kysely<any> 数据库实例
const migrator = new Migrator({
  db,
  provider: new FileMigrationProvider({
    fs,
    path,
    migrationFolder,
  }),
  // 警告：仅在开发环境启用。禁用基于时间戳的排序验证，
  // 可能导致环境间的模式漂移。
  // allowUnorderedMigrations: true,
})

const { error, results } = await migrator.migrateToLatest()

results?.forEach((it) => {
  if (it.status === 'Success') {
    console.log(`migration "${it.migrationName}" executed successfully`)
  } else if (it.status === 'Error') {
    console.error(`failed to execute migration "${it.migrationName}"`)
  }
})

if (error) {
  console.error('migration failed', error)
  process.exit(1)
}
```

## Django (Python)

### 工作流

```bash
# 根据模型变更生成迁移
python manage.py makemigrations

# 应用迁移
python manage.py migrate

# 显示迁移状态
python manage.py showmigrations

# 为自定义 SQL 生成空迁移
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

### SeparateDatabaseAndState

从 Django 模型中删除列，但不立即从数据库中删除：

```python
class Migration(migrations.Migration):
    operations = [
        migrations.SeparateDatabaseAndState(
            state_operations=[
                migrations.RemoveField(model_name="user", name="legacy_field"),
            ],
            database_operations=[],  # 暂时不操作数据库
        ),
    ]
```

## golang-migrate (Go)

### 工作流

```bash
# 创建迁移文件对
migrate create -ext sql -dir migrations -seq add_user_avatar

# 应用所有待处理迁移
migrate -path migrations -database "$DATABASE_URL" up

# 回滚最后一次迁移
migrate -path migrations -database "$DATABASE_URL" down 1

# 强制版本（修复脏状态）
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

### 零停机迁移策略

对于关键的生产变更，遵循 expand-contract 模式：

```
阶段 1：EXPAND（扩展）
  - 添加新列/表（可为 null 或带默认值）
  - 部署：应用同时写入 OLD（旧列）和 NEW（新列）
  - 回填已有数据

阶段 2：MIGRATE（迁移）
  - 部署：应用从 NEW（新列）读取，写入 OLD 和 NEW
  - 验证数据一致性

阶段 3：CONTRACT（收缩）
  - 部署：应用仅使用 NEW（新列）
  - 在单独的迁移中删除旧列/表
```

### 时间线示例

```
第 1 天：迁移添加 new_status 列（可为 null）
第 1 天：部署应用 v2 — 写入 status 和 new_status
第 2 天：执行回填迁移，处理已有行
第 3 天：部署应用 v3 — 仅从 new_status 读取
第 7 天：迁移删除旧的 status 列
```

## 反模式 (Anti-Patrones)

| 反模式 | 为什么会失败 | 更好的方法 |
|--------|------------|----------|
| 在生产环境手动执行 SQL | 无审计历史，不可重复 | 始终使用迁移文件 |
| 编辑已部署的迁移 | 导致环境间漂移 | 改为创建新的迁移 |
| 无默认值的 NOT NULL | 锁表，重写所有行 | 添加可为 null，回填，再添加约束 |
| 在大表上内联创建索引 | 构建期间阻塞写入 | CREATE INDEX CONCURRENTLY |
| 模式和数据放在同一次迁移中 | 难以回滚，事务时间长 | 分别进行迁移 |
| 在删除代码之前删除列 | 列缺失导致应用错误 | 先删除代码，下次部署时再删除列 |
