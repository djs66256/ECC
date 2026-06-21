# SaaS 应用 — 项目 CLAUDE.md

> Next.js + Supabase + Stripe SaaS 应用的真实示例。
> 复制到项目根目录并根据你的技术栈进行定制。

## 项目概述

**技术栈：** Next.js 15（App Router）、TypeScript、Supabase（认证 + 数据库）、Stripe（计费）、Tailwind CSS、Playwright（E2E）

**架构：** 默认使用 Server Components。仅交互部分使用 Client Components。API routes 用于 webhooks，server actions 用于数据变更。

## 关键规则

### 数据库

- 所有查询使用启用了 RLS（Row Level Security）的 Supabase 客户端——绝不绕过 RLS
- 迁移文件位于 `supabase/migrations/`——绝不直接修改数据库
- 使用 `select()` 并显式列出列名，不要使用 `select('*')`
- 所有面向用户的查询必须包含 `.limit()` 以避免无限制的结果集

### 认证

- 在 Server Components 中使用 `@supabase/ssr` 的 `createServerClient()`
- 在 Client Components 中使用 `@supabase/ssr` 的 `createBrowserClient()`
- 受保护路由检查 `getUser()`——绝不只依赖 `getSession()` 进行认证
- `middleware.ts` 中的中间件在每次请求时刷新认证令牌

### 计费

- Stripe webhook 处理器位于 `app/api/webhooks/stripe/route.ts`
- 绝不信任客户端提供的价格——始终从 Stripe 服务端获取
- 订阅状态通过 `subscription_status` 列检查，由 webhook 同步
- 免费用户限制：3 个项目，每天 100 次 API 调用

### 代码风格

- 代码或注释中不使用表情符号
- 仅使用不可变模式——spread operator（扩展运算符），绝不直接修改
- Server Components：不使用 `'use client'` 指令，不使用 `useState`/`useEffect`
- Client Components：顶部加 `'use client'`，尽量减少——将逻辑提取到 hooks 中
- 所有输入验证优先使用 Zod schemas（API routes、表单、环境变量）

## 文件结构

```
src/
  app/
    (auth)/          # 认证页面（登录、注册、忘记密码）
    (dashboard)/     # 受保护的控制台页面
    api/
      webhooks/      # Stripe、Supabase webhooks
    layout.tsx       # 根布局（含 providers）
  components/
    ui/              # Shadcn/ui 组件
    forms/           # 表单组件（含验证）
    dashboard/       # 控制台专用组件
  hooks/             # 自定义 React hooks
  lib/
    supabase/        # Supabase 客户端工厂
    stripe/          # Stripe 客户端与辅助函数
    utils.ts         # 通用工具函数
  types/             # 共享 TypeScript 类型
supabase/
  migrations/        # 数据库迁移文件
  seed.sql           # 开发环境种子数据
```

## 关键模式

### API 响应格式

```typescript
type ApiResponse<T> =
  | { success: true; data: T }
  | { success: false; error: string; code?: string }
```

### Server Action 模式

```typescript
'use server'

import { z } from 'zod'
import { createServerClient } from '@/lib/supabase/server'

const schema = z.object({
  name: z.string().min(1).max(100),
})

export async function createProject(formData: FormData) {
  const parsed = schema.safeParse({ name: formData.get('name') })
  if (!parsed.success) {
    return { success: false, error: parsed.error.flatten() }
  }

  const supabase = await createServerClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return { success: false, error: 'Unauthorized' }

  const { data, error } = await supabase
    .from('projects')
    .insert({ name: parsed.data.name, user_id: user.id })
    .select('id, name, created_at')
    .single()

  if (error) return { success: false, error: 'Failed to create project' }
  return { success: true, data }
}
```

## 环境变量

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=     # 仅服务端使用，绝不暴露给客户端

# Stripe
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=

# 应用
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## 测试策略

```bash
/tdd                    # 新功能的单元测试 + 集成测试
/e2e                    # 认证流程、计费、控制台的 Playwright 测试
/test-coverage          # 验证 80% 以上的覆盖率
```

### 关键 E2E 流程

1. 注册 → 邮箱验证 → 创建第一个项目
2. 登录 → 控制台 → CRUD 操作
3. 升级套餐 → Stripe checkout → 激活订阅
4. Webhook：订阅取消 → 降级至免费版

## ECC 工作流

```bash
# 规划功能
/plan "Add team invitations with email notifications"

# 使用 TDD 开发
/tdd

# 提交前
/code-review
/security-scan

# 发布前
/e2e
/test-coverage
```

## Git 工作流

- `feat:` 新功能，`fix:` 错误修复，`refactor:` 代码重构
- 功能分支从 `main` 创建，必须提交 PR
- CI 运行：lint、type-check、单元测试、E2E 测试
- 部署：PR 使用 Vercel preview 环境，合并到 `main` 后部署到生产环境
