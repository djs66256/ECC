# SaaS 应用程序 — 项目 CLAUDE.md

> 这是 Next.js + Supabase + Stripe SaaS 应用程序的实际使用示例。
> 复制到项目根目录后，根据技术栈进行自定义调整。

## 项目概述

**技术栈:** Next.js 15 (App Router), TypeScript, Supabase (认证 + 数据库), Stripe (支付), Tailwind CSS, Playwright (E2E)

**架构:** 默认使用 Server Components。仅在需要交互时使用 Client Components。API route 用于 webhook，Server Action 用于数据变更操作。

## 核心规则

### 数据库

- 所有查询使用启用了 RLS（行级安全策略，Row-Level Security）的 Supabase client -- 绝不绕过 RLS
- 迁移文件保存在 `supabase/migrations/` -- 不直接修改数据库
- 使用包含显式列列表的 `select()` 而非 `select('*')`
- 所有面向用户的查询必须包含 `.limit()` 以防止返回无限制的结果

### 认证

- Server Components 中使用 `@supabase/ssr` 的 `createServerClient()`
- Client Components 中使用 `@supabase/ssr` 的 `createBrowserClient()`
- 受保护的路由通过 `getUser()` 验证 -- 不单独依赖 `getSession()` 进行认证
- `middleware.ts` 中的 Middleware 在每个请求时刷新认证令牌

### 支付

- Stripe webhook 处理程序位于 `app/api/webhooks/stripe/route.ts`
- 绝不信任客户端的价格数据 -- 始终从服务端向 Stripe 查询
- 订阅状态通过 `subscription_status` 列确认，由 webhook 同步更新
- 免费套餐用户：3 个项目，每日 100 次 API 调用

### 代码风格

- 代码或注释中禁止使用 emoji
- 仅使用不可变模式 -- 使用 spread 运算符，禁止直接修改
- Server Components：不加 `'use client'` 指令，不使用 `useState`/`useEffect`
- Client Components：文件顶部写上 `'use client'`，保持最小化 -- 逻辑提取到 hooks 中
- 所有输入验证优先使用 Zod 模式 (API route、表单、环境变量)

## 文件结构

```
src/
  app/
    (auth)/          # 认证页面 (登录、注册、找回密码)
    (dashboard)/     # 受保护的控制台页面
    api/
      webhooks/      # Stripe、Supabase webhooks
    layout.tsx       # 包含 Provider 的根布局
  components/
    ui/              # Shadcn/ui 组件
    forms/           # 包含验证的表单组件
    dashboard/       # 控制台专用组件
  hooks/             # 自定义 React hooks
  lib/
    supabase/        # Supabase client 工厂
    stripe/          # Stripe client 及辅助函数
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
SUPABASE_SERVICE_ROLE_KEY=     # 服务端专用，绝不暴露给客户端

# Stripe
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=

# 应用
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## 测试策略

```bash
/tdd                    # 新功能的单元 + 集成测试
/e2e                    # 针对认证流程、支付、控制台的 Playwright 测试
/test-coverage          # 确认覆盖率在 80% 以上
```

### 核心 E2E 流程

1. 注册 → 邮箱验证 → 创建第一个项目
2. 登录 → 控制台 → CRUD 操作
3. 升级套餐 → Stripe checkout → 订阅激活
4. Webhook: 取消订阅 → 降级到免费套餐

## ECC 工作流

```bash
# 制定功能计划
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

- `feat:` 新功能, `fix:` 错误修复, `refactor:` 代码重构
- 从 `main` 创建功能分支，必须通过 PR
- CI 运行项: lint、类型检查、单元测试、E2E 测试
- 部署: PR 时生成 Vercel 预览，合并到 `main` 时部署到生产环境
