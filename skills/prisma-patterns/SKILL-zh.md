---
name: prisma-patterns
description: 面向 TypeScript 后端的 Prisma ORM 模式 — 包括 schema（模式）设计、query（查询）优化、transaction（事务）、pagination（分页），以及 updateMany 返回计数而非记录、$transaction 超时、migrate dev 重置数据库、@updatedAt 在批量写入时被跳过、serverless（无服务器）连接耗尽等关键陷阱。
metadata:
  origin: ECC
translated_from: en
translated_at: 2026-06-22
---

# Prisma 模式 (Prisma Patterns)

为 TypeScript 后端使用 Prisma ORM 提供生产级模式和非显而易见的陷阱。
已在 Prisma 5.x 和 6.x 上验证。部分行为与 Prisma 4 不同。

在应用版本特定模式之前，请先检查 Prisma 版本：

```bash
npx prisma --version
```

Prisma 5 引入了 `relationJoins`，可根据 query 策略和配置通过 JOIN 而非独立查询来加载关联关系。同时还增加了 `omit` 字段修饰符和 `prisma.$extends` Client Extensions API。注意：`relationJoins` 在大型 1:N 关联或深层嵌套的 `include` 上可能导致行爆炸 — 当关联可能为每个父行返回大量行时，请对两种方法进行基准测试。

## 何时激活 (When to Activate)

- 设计或修改 Prisma schema（模式）模型和关联关系
- 编写查询、事务或分页逻辑
- 使用 `updateMany`、`deleteMany` 或任何批量操作
- 运行或规划数据库 migration（迁移）
- 部署到 serverless（无服务器）环境（Vercel、Lambda、Cloudflare Workers）
- 实现软删除或多租户行过滤

## 核心概念 (Core Concepts)

### ID 策略 (ID Strategy)

| 策略 | 适用场景 | 避免场景 |
|---|---|---|
| `@default(cuid())` | 默认选择 — URL 安全、可排序、无冲突 | 外部系统需要顺序 ID |
| `@default(uuid())` | 需要与非 Prisma 系统互操作 | 高写入表（随机 UUID 会碎片化 B-tree 索引） |
| `@default(autoincrement())` | 内部关联表、审计日志 | 对外暴露的 ID（会暴露记录数） |

### Schema（模式）默认值

```prisma
model User {
  id        String    @id @default(cuid())
  email     String    @unique  // @unique 已自动创建索引 — 无需额外 @@index
  name      String
  role      Role      @default(USER)
  posts     Post[]
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
  deletedAt DateTime?

  @@index([createdAt])
  @@index([deletedAt, createdAt]) // 复合索引，用于软删除 + 排序查询
}
```

- 为每个外键以及用于 `WHERE` 或 `ORDER BY` 的列添加 `@@index`。
- 当软删除是可预见的需求时，提前声明 `deletedAt DateTime?` — 之后添加需要对生产表执行 migration（迁移）。
- `updatedAt @updatedAt` 仅在 `update` 和 `upsert` 时由 Prisma 自动设置（参见反模式中的批量更新陷阱）。

### `include` vs `select`

|  | `include` | `select` |
|---|---|---|
| 返回内容 | 所有标量字段 + 指定关联关系 | 仅指定字段 |
| 适用场景 | 需要大多数字段加上关联关系 | 热点路径、大表、避免过度获取 |
| 性能 | 宽表上可能过度获取 | 最小化数据载荷，大数据集上更快 |
| Prisma 5 说明 | 默认使用 JOIN（`relationJoins`） | 相同 |

```ts
// include — 所有列 + 关联关系
const user = await prisma.user.findUnique({
  where: { id },
  include: { posts: { select: { id: true, title: true } } },
});

// select — 显式白名单
const user = await prisma.user.findUnique({
  where: { id },
  select: { id: true, email: true, name: true },
});
```

永远不要从 API 响应中直接返回原始的 Prisma 实体 — 应映射到响应 DTO 以控制暴露的字段：

```ts
// 错误：泄露了 passwordHash、deletedAt 及内部字段
return await prisma.user.findUniqueOrThrow({ where: { id } });

// 正确：显式 DTO 映射
const user = await prisma.user.findUniqueOrThrow({ where: { id } });
return { id: user.id, name: user.name, email: user.email };
```

### 事务形式选择 (Transaction Form Selection)

| 场景 | 使用 |
|---|---|
| 独立操作，无相互依赖 | 数组形式 (Array form) |
| 后续步骤依赖于前一步的结果 | 交互形式 (Interactive form) |
| 涉及外部调用（邮件、HTTP）时 | 完全放在事务外部 |

```ts
// 数组形式 — 一次往返批量执行
const [user, post] = await prisma.$transaction([
  prisma.user.update({ where: { id }, data: { name } }),
  prisma.post.create({ data: { title, authorId: id } }),
]);

// 交互形式 — 仅使用 tx 客户端，绝不要使用外层的 prisma 客户端
const post = await prisma.$transaction(async (tx) => {
  const user = await tx.user.findUniqueOrThrow({ where: { id } });
  if (user.role !== 'ADMIN') throw new Error('Forbidden');
  return tx.post.create({ data: { title, authorId: user.id } });
});
```

### PrismaClient 单例 (PrismaClient Singleton)

每个 `PrismaClient` 实例都会打开自己的连接池。只实例化一次。

```ts
// lib/prisma.ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === 'development' ? ['query', 'error'] : ['error'],
  });

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;
```

`globalThis` 模式防止在热重载（Next.js、nodemon、ts-node-dev）期间创建重复实例。

### N+1 问题 (N+1 Problem)

在循环中加载关联关系会导致每行执行一次查询。

```ts
// 错误：N+1 — 每个用户多一次额外查询
const users = await prisma.user.findMany();
for (const user of users) {
  const posts = await prisma.post.findMany({ where: { authorId: user.id } });
}

// 正确：单次查询
const users = await prisma.user.findMany({ include: { posts: true } });
```

在 Prisma 5+ 的 `relationJoins` 下，`include` 形式使用单个 JOIN。在大型 1:N 集合上，这可能会增加结果集大小 — 如果关联关系可能为每个父行返回大量行，请对两种方法进行基准测试。

## 代码示例 (Code Examples)

### 游标分页 (Cursor Pagination) — 推荐用于信息流和大数据集

```ts
async function getPosts(cursor?: string, limit = 20) {
  const items = await prisma.post.findMany({
    where: { published: true },
    orderBy: [
      { createdAt: 'desc' },
      { id: 'desc' }, // 二级排序防止重复时间戳导致分页不稳定
    ],
    take: limit + 1,
    ...(cursor && { cursor: { id: cursor }, skip: 1 }),
  });

  const hasNextPage = items.length > limit;
  if (hasNextPage) items.pop();

  return { items, nextCursor: hasNextPage ? items[items.length - 1].id : null };
}
```

获取 `limit + 1` 条并弹出 — 这是无需额外 count 查询即可检测 `hasNextPage` 的标准做法。始终包含一个唯一字段（如 `id`）作为二级 `orderBy`，以防止多行共享相同时间戳时分页不稳定。仅在用户需要跳转到任意页面（如管理后台表格）时使用偏移分页。

### 软删除 (Soft Delete)

```ts
// 始终显式过滤 — 不要依赖 middleware（会隐藏行为，难以调试）
const activeUsers = await prisma.user.findMany({ where: { deletedAt: null } });

await prisma.user.update({ where: { id }, data: { deletedAt: new Date() } });
await prisma.user.update({ where: { id }, data: { deletedAt: null } }); // 恢复
```

### 错误处理 (Error Handling)

```ts
import { Prisma } from '@prisma/client';

try {
  await prisma.user.create({ data: { email } });
} catch (e) {
  if (e instanceof Prisma.PrismaClientKnownRequestError) {
    if (e.code === 'P2002') throw new ConflictError('Email already exists');
    if (e.code === 'P2025') throw new NotFoundError('Record not found');
    if (e.code === 'P2003') throw new BadRequestError('Referenced record does not exist');
  }
  throw e;
}
```

常见错误码：`P2002` 唯一约束冲突 · `P2025` 记录未找到 · `P2003` 外键约束冲突。

在服务层边界捕获并转换为领域错误。绝不要向 API 消费者暴露原始的 Prisma 错误信息。

### 连接池 — 无服务器环境 (Connection Pool — Serverless)

将连接参数直接嵌入 `DATABASE_URL` — 字符串拼接会在 URL 已有查询参数（如 `?schema=public`）时失效：

```bash
# .env — 推荐做法：将参数嵌入 URL
DATABASE_URL="postgresql://user:pass@host/db?connection_limit=1&pool_timeout=20"

# 使用外部连接池（PgBouncer、Supabase pooler）
DATABASE_URL="postgresql://user:pass@host/db?pgbouncer=true&connection_limit=1"
```

```ts
// Vercel、AWS Lambda 及类似的无服务器运行时：每个实例限制连接池为 1
// connection_limit 和 pool_timeout 通过 DATABASE_URL 控制
const prisma = new PrismaClient();
```

## 反模式 (Anti-Patterns)

### `updateMany` 返回计数而非记录

```ts
// 错误：结果是 { count: 2 } — users[0] 是 undefined
const users = await prisma.user.updateMany({ where: { role: 'GUEST' }, data: { role: 'USER' } });

// 正确：先获取 ID，然后更新，最后只获取受影响的行
const targets = await prisma.user.findMany({
  where: { role: 'GUEST' },
  select: { id: true },
});
const ids = targets.map((u) => u.id);
await prisma.user.updateMany({ where: { id: { in: ids } }, data: { role: 'USER' } });
const updated = await prisma.user.findMany({ where: { id: { in: ids } } });
```

`deleteMany` 同理 — 返回 `{ count: n }`，从不返回被删除的行。

### `$transaction` 交互形式在 5 秒后超时

```ts
// 错误：事务内的外部调用超过 5 秒默认超时 → "Transaction already closed"
await prisma.$transaction(async (tx) => {
  const user = await tx.user.findUniqueOrThrow({ where: { id } });
  await sendWelcomeEmail(user.email); // 外部调用
  await tx.user.update({ where: { id }, data: { emailSent: true } });
});

// 正确：外部调用放在事务之外
const user = await prisma.user.findUniqueOrThrow({ where: { id } });
await sendWelcomeEmail(user.email);
await prisma.user.update({ where: { id }, data: { emailSent: true } });

// 仅在批量处理确实需要时才提高超时时间
await prisma.$transaction(async (tx) => { ... }, { timeout: 30_000 });
```

### `migrate dev` 可能重置数据库

`migrate dev` 会检测 schema（模式）漂移并可能提示重置数据库，从而丢失所有数据。

```bash
# 绝不要在共享开发环境、预发布环境或生产环境上使用
npx prisma migrate dev --name add_column

# 除本地独立开发外，安全使用
npx prisma migrate deploy

# 检查漂移而不执行
npx prisma migrate diff \
  --from-migrations ./prisma/migrations \
  --to-schema-datamodel ./prisma/schema.prisma \
  --shadow-database-url "$SHADOW_DATABASE_URL"
```

### 手动编辑 migration（迁移）文件会破坏未来的部署

Prisma 会为每个 migration（迁移）文件生成校验和。在应用后编辑会导致已在原始文件上运行过的每个环境都出现 `P3006 checksum mismatch`。请创建新的 migration（迁移）替代。

### 破坏性 schema（模式）变更需要多步迁移

在单个 migration（迁移）中对现有列添加 `NOT NULL` 或重命名列将导致表锁定或数据丢失。请使用扩展-收缩策略：

```bash
# 第 1 步：本地创建 migration，然后部署
npx prisma migrate dev --name add_new_column   # 仅本地
npx prisma migrate deploy                       # 预发布 / 生产环境
```

```ts
// 第 2 步：回填数据（在脚本或 migration 作业中运行，不要在 shell 中执行）
await prisma.user.updateMany({ data: { newColumn: derivedValue } });
```

```bash
# 第 3 步：本地创建 NOT NULL 约束 migration，然后部署
npx prisma migrate dev --name make_new_column_required  # 仅本地
npx prisma migrate deploy                               # 预发布 / 生产环境
```

### `@updatedAt` 在 `updateMany` 上不会触发

`@updatedAt` 仅在 `update` 和 `upsert` 时自动设置。批量写入会使其保持过期状态。

```ts
// 错误：updatedAt 保持旧值
await prisma.post.updateMany({ where: { authorId }, data: { published: true } });

// 正确
await prisma.post.updateMany({
  where: { authorId },
  data: { published: true, updatedAt: new Date() },
});
```

### 软删除 + `findUniqueOrThrow` 会泄露已删除的记录

`findUniqueOrThrow` 仅在数据库行不存在时抛出 `P2025`。软删除的行仍然存在，会无错误地返回。

`findUniqueOrThrow` 要求 `where` 中提供唯一约束字段 — 在 `id` 旁添加 `deletedAt: null` 会破坏类型，因为 `{ id, deletedAt }` 不是复合唯一约束。请改用 `findFirstOrThrow`。

```ts
// 错误：返回已软删除的用户
const user = await prisma.user.findUniqueOrThrow({ where: { id } });

// 错误：Prisma 类型错误 — { id, deletedAt } 不是唯一约束
const user = await prisma.user.findUniqueOrThrow({ where: { id, deletedAt: null } });

// 正确：findFirstOrThrow 支持任意 where 条件
const user = await prisma.user.findFirstOrThrow({ where: { id, deletedAt: null } });
```

### `deleteMany` 不带 `where` 会删除所有行

```ts
// 错误：静默清空整个表
await prisma.post.deleteMany();

// 正确
await prisma.post.deleteMany({ where: { authorId: userId } });
```

## 最佳实践 (Best Practices)

| 规则 | 原因 |
|---|---|
| 在 CI/CD 中使用 `migrate deploy`，仅在本地使用 `migrate dev` | `migrate dev` 在 schema 漂移时可能重置数据库 |
| 将实体映射到响应 DTO | 防止泄露内部字段 |
| 在服务层边界捕获 `PrismaClientKnownRequestError` | 转换为领域错误 |
| 优先使用 `*OrThrow` 方法而非手动检查 null | 自动抛出 P2025；过滤非唯一字段时使用 `findFirstOrThrow` |
| 在 serverless 环境中使用 `connection_limit=1` + 外部连接池 | 防止连接耗尽 |
| 始终为 `deleteMany` 提供 `where` | 防止意外清空表 |
| 在 `updateMany` 中手动设置 `updatedAt: new Date()` | `@updatedAt` 跳过批量写入 |

## 相关技能 (Related Skills)

- `nestjs-patterns` — 集成 Prisma 的 NestJS 服务层
- `postgres-patterns` — PostgreSQL 级别的索引和连接调优
- `database-migrations` — 面向生产的多步迁移规划
- `backend-patterns` — 通用 API 和服务层设计
