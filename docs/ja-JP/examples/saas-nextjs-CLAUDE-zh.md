# SaaS 应用程序 — 项目 CLAUDE.md

> Next.js + Supabase + Stripe SaaS 应用程序的实战示例。
> 将其复制到项目根目录，并根据您的技术栈自定义。

## 项目概述

**技术栈:** Next.js 15（App Router）, TypeScript, Supabase（认证 + 数据库）, Stripe（计费）, Tailwind CSS, Playwright（E2E）

**架构:** 默认使用服务端组件（Server Component）。客户端组件（Client Component）仅用于交互。Webhook 使用 API 路由，数据变更使用服务端操作（Server Action）。

## 重要规则

### 数据库

- 所有查询都使用启用了 RLS 的 Supabase 客户端 — 绝不绕过 RLS
- 数据库迁移写在 `supabase/migrations/` 中 — 不直接修改数据库
- 使用 `select()` 时指定显式的列列表，而不是 `select('*')`
- 所有面向用户的查询都包含 `.limit()` 以防止无限制的结果集

### 认证

- 服务端组件中使用 `@supabase/ssr` 的 `createServerClient()`
- 客户端组件中使用 `@supabase/ssr` 的 `createBrowserClient()`
- 受保护的路由需检查 `getUser()` — 不要仅依赖 `getSession()` 进行认证
- `middleware.ts` 中的中间件在每个请求时更新认证令牌

### 计费

- Stripe Webhook 处理器放在 `app/api/webhooks/stripe/route.ts`
- 不信任客户端的价格数据 — 始终从 Stripe 服务端获取
- 订阅状态通过由 Webhook 同步的 `subscription_status` 列确认
- 免费套餐用户限制：3 个项目、100 次 API 调用/天

### 代码风格

- 代码和注释中不使用 emoji
- 仅使用不可变模式（Immutable Pattern）— 使用展开运算符，不直接修改
- 服务端组件：不使用 `'use client'` 指令、不使用 `useState`/`useEffect`
- 客户端组件：开头使用 `'use client'`，保持最小化 — 逻辑提取到 Hook 中
- 所有 API 路由、表单和环境变量的输入验证优先使用 Zod 模式

## 文件结构

```
src/
  app/
    (auth)/          # 认证页面（登录、注册、忘记密码）
    (dashboard)/     # 受保护的仪表盘页面
    api/
      webhooks/      # Stripe、Supabase Webhook
    layout.tsx       # 带 Provider 的根布局
  components/
    ui/              # Shadcn/ui 组件
    forms/           # 带验证的表单组件
    dashboard/       # 仪表盘专用组件
  hooks/             # 自定义 React Hook
  lib/
    supabase/        # Supabase 客户端工厂
    stripe/          # Stripe 客户端与辅助函数
    utils.ts         # 通用工具函数
  types/             # 共享 TypeScript 类型
supabase/
  migrations/        # 数据库迁移
  seed.sql           # 开发用种子数据
```

## 主要模式

### API 响应格式

```typescript
type ApiResponse<T> =
  | { success: true; data: T }
  | { success: false; error: string; code?: string }
```

### 服务端操作模式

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
SUPABASE_SERVICE_ROLE_KEY=     # 仅服务端使用，不暴露给客户端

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
/e2e                    # 认证流程、计费、仪表盘的 Playwright 测试
/test-coverage          # 验证覆盖率超过 80%
```

### 重要 E2E 流程

1. 注册 → 邮箱验证 → 创建第一个项目
2. 登录 → 仪表盘 → CRUD 操作
3. 套餐升级 → Stripe 结账 → 订阅生效
4. Webhook：取消订阅 → 降级到免费套餐

## ECC 工作流

```bash
# 功能规划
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

- `feat:` 新功能、`fix:` 错误修复、`refactor:` 代码重构
- 从 `main` 创建功能分支，需要 PR
- CI 执行：代码检查、类型检查、单元测试、E2E 测试
- 部署：PR 的 Vercel 预览，合并到 `main` 时部署到生产环境
