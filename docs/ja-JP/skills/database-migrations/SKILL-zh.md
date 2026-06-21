---
name: database-migrations
description: PostgreSQL、MySQL 以及常见 ORM（Prisma、Drizzle、Kysely、Django、TypeORM、golang-migrate）的数据库迁移最佳实践，涵盖模式变更、数据迁移、回滚和零停机部署。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 数据库迁移模式 (Database Migration Patterns)

为生产环境系统提供安全且可逆的数据库模式变更。

## 何时激活 (Activation Timing)

- 创建或修改数据库表
- 添加/删除列或索引
- 执行数据迁移（回填、转换）
- 规划零停机模式变更
- 为新项目配置迁移工具

## 核心原则 (Core Principles)

1. **所有变更都是迁移** — 不要手动修改生产环境数据库
2. **迁移在生产环境只进不退** — 回滚应使用新的正向迁移
3. **模式与数据迁移分离** — 不要在单个迁移中混用 DDL 和 DML
4. **针对生产环境规模的数据测试迁移** — 在 100 行上工作的迁移可能在 10M 行上被锁住
5. **迁移一经部署即不可变** — 不要编辑已在生产环境执行过的迁移

## 迁移安全清单 (Migration Safety Checklist)

在应用迁移之前：

- [ ] 迁移同时包含 UP 和 DOWN（或明确标记为不可逆）
- [ ] 大型表无全表锁定（使用并发操作）
- [ ] 新列具有默认值或可为 null（不要在无默认值的情况下添加 NOT NULL）
- [ ] 索引以并发方式创建（不要在 CREATE TABLE 中对现有表内联创建）
- [ ] 数据回填是独立于模式变更的迁移
- [ ] 针对生产环境数据的副本进行测试
- [ ] 记录回滚计划

## PostgreSQL 模式 (PostgreSQL Patterns)

### 安全添加列 (Adding Columns Safely)

```sql
-- 好做法：Nullable 列，无锁定
ALTER TABLE users ADD COLUMN avatar_url TEXT;

-- 好做法：带默认值的列（Postgres 11+ 即时生效，无需重写）
ALTER TABLE users ADD COLUMN is_active BOOLEAN NOT NULL DEFAULT true;

-- 坏做法：现有表无默认值的 NOT NULL（必须完全重写）
ALTER TABLE users ADD COLUMN is_active BOOLEAN NOT NULL;
```

详情请参考文档。
