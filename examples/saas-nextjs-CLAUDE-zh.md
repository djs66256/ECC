# SaaS 应用程序 — 项目 CLAUDE.md

> 面向 Next.js + Supabase + Stripe SaaS 应用的真实示例。
> 将其复制到你的项目根目录并根据你的技术栈进行定制。

## 项目概览 (Project Overview)

**技术栈：** Next.js 15 (App Router)、TypeScript、Supabase (认证 + 数据库)、Stripe (计费)、Tailwind CSS、Playwright (E2E)

**架构：** 默认使用服务端组件 (Server Components)。客户端组件 (Client Components) 仅用于交互。Webhooks 使用 API 路由，数据变更使用服务端操作 (Server Actions)。

## 关键规则 (Critical Rules)

### 数据库 (Database)

- 所有查询都使用启用了 RLS 的 Supabase 客户端 — 绝不绕过 RLS
- 迁移文件位于 `supabase/migrations/` — 绝不直接修改数据库
- 使用带显式列列表的 `select()`，而非 `select('*')`
- 所有面向用户的查询必须包含 `.limit()` 以防止无界结果

### 身份验证 (Authentication)

- 在服务端组件 (Server Components) 中使用 `@supabase/ssr` 的 `createServerClient()`
- 在客户端组件 (Client Components) 中使用 `@supabase/ssr` 的 `createBrowserClient()`
- 受保护路由检查 `getUser()` — 绝不单独信任 `getSession()` 进行身份验证
- `middleware.ts` 中的中间件在每个请求上刷新身份验证令牌

### 计费 (Billing)

- Stripe webhook 处理器位于 `app/api/webhooks/stripe/route.ts`
- 绝不信任客户端价格数据 — 始终从 Stripe 服务端获取
- 订阅状态通过 `subscription_status` 列检查，由 webhook 同步
- 免费版用户：3 个项目，每天 100 次 API 调用

### 代码风格 (Code Style)

- 代码和注释中不使用 emoji
- 仅使用不可变模式 — 使用展开运算符，绝不进行突变 (mutate)
- 服务端组件 (Server Components)：不包含 `'use client'` 指令，不使用 `useState`/`useEffect`
- 客户端组件 (Client Components)：顶部声明 `'use client'`，保持最小化 — 将逻辑提取到 hooks 中
- 优先使用 Zod schemas 进行所有输入验证（API 路由、表单、环境变量）

## 文件结构 (File Structure)

```
src/
  app/
    (auth)/          # Auth pages (login, signup, forgot-password)
    (dashboard)/     # Protected dashboard pages
    api/
      webhooks/      # Stripe, Supabase webhooks
    layout.tsx       # Root layout with providers
  components/
    ui/              # Shadcn/ui components
    forms/           # Form components with validation
    dashboard/       # Dashboard-specific components
  hooks/             # Custom React hooks
  lib/
    supabase/        # Supabase client factories
    stripe/          # Stripe client and helpers
    utils.ts         # General utilities
  types/             # Shared TypeScript types
supabase/
  migrations/        # Database migrations
  seed.sql           # Development seed data
```

## 关键模式 (Key Patterns)

### API 响应格式 (API Response Format)

```typescript
type ApiResponse<T> =
  | { success: true; data: T }
  | { success: false; error: string; code?: string }
```

### 服务端操作模式 (Server Action Pattern)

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

## 环境变量 (Environment Variables)

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=     # Server-only, never expose to client

# Stripe
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## 测试策略 (Testing Strategy)

```bash
/tdd                    # Unit + integration tests for new features
/e2e                    # Playwright tests for auth flow, billing, dashboard
/test-coverage          # Verify 80%+ coverage
```

### 关键 E2E 流程 (Critical E2E Flows)

1. 注册 → 邮箱验证 → 创建第一个项目
2. 登录 → 仪表盘 → CRUD 操作
3. 升级套餐 → Stripe 结账 → 订阅生效
4. Webhook：订阅取消 → 降级到免费版

## ECC 工作流 (ECC Workflow)

```bash
# Planning a feature
/plan "Add team invitations with email notifications"

# Developing with TDD
/tdd

# Before committing
/code-review
/security-scan

# Before release
/e2e
/test-coverage
```

## Git 工作流 (Git Workflow)

- `feat:` 新功能，`fix:` 缺陷修复，`refactor:` 代码重构
- 从 `main` 创建功能分支，需要 PR
- CI 运行：lint、类型检查、单元测试、E2E 测试
- 部署：PR 时 Vercel 预览，合并到 `main` 时生产部署
