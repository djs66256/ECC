---
name: database-migrations
description: 数据库迁移（Database Migration）最佳实践，涵盖模式变更、数据迁移、回滚以及跨 PostgreSQL、MySQL 和常见 ORM（Prisma、Drizzle、Kysely、Django、TypeORM、golang-migrate）的零停机部署。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# 数据库迁移模式（Database Migration Patterns）

面向生产系统的安全、可逆数据库模式变更。

## 何时激活（When to Activate）

- 创建或修改数据库表
- 添加/删除列或索引
- 执行数据迁移（数据回填、数据转换）
- 规划零停机模式变更
- 为新项目搭建迁移工具链

## 核心原则（Core Principles）

1. **每次变更都是一次迁移** — 永远不要手动修改生产数据库
2. **生产中迁移只进不退** — 回滚通过新的正向迁移实现
3. **模式迁移与数据迁移分离** — 绝不在一个迁移中混用 DDL 和 DML
4. **使用生产级数据量测试迁移** — 在 100 行上运行正常的迁移，可能在 1000 万行上造成锁表
5. **迁移一旦部署即不可变** — 永远不要编辑已在生产环境中运行过的迁移

## 迁移安全检查清单（Migration Safety Checklist）

在应用任何迁移之前：

- [ ] 迁移同时包含 UP 和 DOWN（或明确标记为不可逆）
- [ ] 大表无全表锁（使用并发操作）
- [ ] 新列有默认值或可为空（绝不在无默认值的情况下添加 NOT NULL）
- [ ] 索引通过并发方式创建（对于已有表，不要与 CREATE TABLE 放在一起）
- [ ] 数据回填是与模式变更分离的独立迁移
- [ ] 已使用生产数据副本进行测试
- [ ] 回滚方案已记录

## PostgreSQL 模式

### 安全添加列

```sql
-- 正确：可空列，无锁
ALTER TABLE users ADD COLUMN avatar_url TEXT;

-- 正确：带默认值的列（Postgres 11+ 瞬时完成，无需重写）
ALTER TABLE users ADD COLUMN is_active BOOLEAN NOT NULL DEFAULT true;

-- 错误：在已有表上添加 NOT NULL 且无默认值（需要全表重写）
ALTER TABLE users ADD COLUMN role TEXT NOT NULL;
-- 这会导致表锁定并重写每一行
```

### 无停机添加索引

```sql
-- 错误：大表上阻塞写入
CREATE INDEX idx_users_email ON users (email);

-- 正确：非阻塞，允许并发写入
CREATE INDEX CONCURRENTLY idx_users_email ON users (email);

-- 注意：CONCURRENTLY 不能在事务块内运行
-- 大多数迁移工具需要特殊处理
```

### 重命名列（零停机）

切勿直接在生产环境中重命名。使用展开-收缩（expand-contract）模式：

```sql
-- 步骤 1：添加新列（迁移 001）
ALTER TABLE users ADD COLUMN display_name TEXT;

-- 步骤 2：回填数据（迁移 002，数据迁移）
UPDATE users SET display_name = username WHERE display_name IS NULL;

-- 步骤 3：更新应用代码同时读写两列
-- 部署应用变更

-- 步骤 4：停止写入旧列，删除它（迁移 003）
ALTER TABLE users DROP COLUMN username;
```

### 安全删除列

```sql
-- 步骤 1：移除所有对该列的应用引用
-- 步骤 2：部署无该列引用的应用
-- 步骤 3：在下次迁移中删除列
ALTER TABLE orders DROP COLUMN legacy_status;

-- 对于 Django：使用 SeparateDatabaseAndState 从模型中移除，
-- 但不生成 DROP COLUMN（然后在下次迁移中删除）
```

### 大数据迁移

```sql
-- 错误：在单个事务中更新所有行（锁定表）
UPDATE users SET normalized_email = LOWER(email);

-- 正确：批量更新并显示进度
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

### 工作流（Workflow）

```bash
# 根据模式变更创建迁移
npx prisma migrate dev --name add_user_avatar

# 在生产环境中应用待处理的迁移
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

适用于 Prisma 无法表达的操作（并发索引、数据回填）：

```bash
# 创建空迁移，然后手动编辑 SQL
npx prisma migrate dev --create-only --name add_email_index
```

```sql
-- migrations/20240115_add_email_index/migration.sql
-- Prisma 无法生成 CONCURRENTLY，因此我们手动编写
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_users_email ON users (email);
```

## Drizzle (TypeScript/Node.js)

### 工作流（Workflow）

```bash
# 从模式变更生成迁移
npx drizzle-kit generate

# 应用迁移
npx drizzle-kit migrate

# 直接推送模式（仅开发环境，不生成迁移文件）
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

### 工作流（Workflow, kysely-ctl）

```bash
# 初始化配置文件（kysely.config.ts）
kysely init

# 创建新的迁移文件
kysely migrate make add_user_avatar

# 应用所有待处理的迁移
kysely migrate latest

# 回滚上次迁移
kysely migrate down

# 显示迁移状态
kysely migrate list
```

### 迁移文件

```typescript
// migrations/2024_01_15_001_create_user_profile.ts
import { type Kysely, sql } from 'kysely'

// 重要说明：始终使用 Kysely<any>，而不是你定义的 DB 接口。
// 迁移是随时间冻结的，不得依赖当前的模式类型。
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

### 编程式迁移器（Programmatic Migrator）

```typescript
import { Migrator, FileMigrationProvider } from 'kysely'
import { promises as fs } from 'fs'
import * as path from 'path'
// 仅 ESM — CJS 可以直接使用 __dirname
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
  // 警告：仅在开发环境启用。禁用时间戳排序验证，
  // 可能导致不同环境之间的模式漂移。
  // allowUnorderedMigrations: true,
})

const { error, results } = await migrator.migrateToLatest()

results?.forEach((it) => {
  if (it.status === 'Success') {
    console.log(`迁移 "${it.migrationName}" 成功执行`)
  } else if (it.status === 'Error') {
    console.error(`执行迁移 "${it.migrationName}" 失败`)
  }
})

if (error) {
  console.error('迁移失败', error)
  process.exit(1)
}
```

## Django (Python)

### 工作流（Workflow）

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

### 数据迁移（Data Migration）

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
    pass  # 数据迁移，无需反向

class Migration(migrations.Migration):
    dependencies = [("accounts", "0015_add_display_name")]

    operations = [
        migrations.RunPython(backfill_display_names, reverse_backfill),
    ]
```

### SeparateDatabaseAndState

从 Django 模型中移除列，而无需立即从数据库中删除：

```python
class Migration(migrations.Migration):
    operations = [
        migrations.SeparateDatabaseAndState(
            state_operations=[
                migrations.RemoveField(model_name="user", name="legacy_field"),
            ],
            database_operations=[],  # 暂时不触碰数据库
        ),
    ]
```

## golang-migrate (Go)

### 工作流（Workflow）

```bash
# 创建迁移配对文件
migrate create -ext sql -dir migrations -seq add_user_avatar

# 应用所有待处理的迁移
migrate -path migrations -database "$DATABASE_URL" up

# 回滚上次迁移
migrate -path migrations -database "$DATABASE_URL" down 1

# 强制设置版本（修复脏状态）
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

## 零停机迁移策略（Zero-Downtime Migration Strategy）

对于关键的生产环境变更，遵循展开-收缩（expand-contract）模式：

```
第一阶段：展开（EXPAND）
  - 添加新列/新表（可空或带默认值）
  - 部署：应用同时写入旧列和新列
  - 回填现有数据

第二阶段：迁移（MIGRATE）
  - 部署：应用从新列读取，同时写入新旧两列
  - 验证数据一致性

第三阶段：收缩（CONTRACT）
  - 部署：应用仅使用新列
  - 在独立的迁移中删除旧列/旧表
```

### 时间线示例

```
第 1 天：迁移添加 new_status 列（可空）
第 1 天：部署应用 v2 — 同时写入 status 和 new_status
第 2 天：运行现有行的回填迁移
第 3 天：部署应用 v3 — 仅从 new_status 读取
第 7 天：迁移删除旧的 status 列
```

## 反模式（Anti-Patterns）

| 反模式 | 失败原因 | 更好的做法 |
|-------|---------|-----------|
| 在生产环境直接执行手工 SQL | 无审计追踪，不可重复 | 始终使用迁移文件 |
| 编辑已部署的迁移 | 导致环境间漂移 | 创建新的迁移来代替 |
| NOT NULL 无默认值 | 锁定表，重写所有行 | 先添加可空列，回填数据，再添加约束 |
| 大表上内联创建索引 | 构建期间阻塞写入 | 使用 CREATE INDEX CONCURRENTLY |
| 模式和数据混在一个迁移中 | 难以回滚，事务时间长 | 将迁移分离 |
| 在移除代码之前先删除列 | 应用在缺失列时报错 | 先移除代码，下次部署时再删除列 |
