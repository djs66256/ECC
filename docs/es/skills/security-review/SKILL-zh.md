---
name: security-review
description: 在添加身份验证、处理用户输入、使用密钥、创建 API 端点或实现支付/敏感功能时使用此 skill。提供完整的安全检查清单和模式。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 安全审查技能 (Security Review Skill)

本技能确保所有代码遵循安全最佳实践，并识别潜在漏洞。

## 何时使用

- 实现身份验证或授权
- 处理用户输入或文件上传
- 创建新的 API 端点
- 使用密钥或凭据
- 实现支付功能
- 存储或传输敏感数据
- 集成第三方 API

## 安全检查清单

### 1. 密钥管理 (Secret Management)

#### 失败案例：绝对不要这样做
```typescript
const apiKey = "sk-proj-xxxxx"  // 硬编码的密钥
const dbPassword = "password123" // 在源代码中
```

#### 通过案例：始终这样做
```typescript
const apiKey = process.env.OPENAI_API_KEY
const dbUrl = process.env.DATABASE_URL

// 验证密钥是否存在
if (!apiKey) {
  throw new Error('OPENAI_API_KEY not configured')
}
```

#### 验证步骤
- [ ] 没有硬编码的 API 密钥、令牌或密码
- [ ] 所有密钥存储在环境变量中
- [ ] `.env.local` 在 .gitignore 中
- [ ] git 历史中没有密钥
- [ ] 生产环境的密钥存储在托管平台（Vercel、Railway）

### 2. 输入验证 (Input Validation)

#### 始终验证用户输入
```typescript
import { z } from 'zod'

// 定义验证模式
const CreateUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(100),
  age: z.number().int().min(0).max(150)
})

// 在处理之前验证
export async function createUser(input: unknown) {
  try {
    const validated = CreateUserSchema.parse(input)
    return await db.users.create(validated)
  } catch (error) {
    if (error instanceof z.ZodError) {
      return { success: false, errors: error.errors }
    }
    throw error
  }
}
```

#### 文件上传验证
```typescript
function validateFileUpload(file: File) {
  // 检查大小（最大 5MB）
  const maxSize = 5 * 1024 * 1024
  if (file.size > maxSize) {
    throw new Error('File too large (max 5MB)')
  }

  // 检查类型
  const allowedTypes = ['image/jpeg', 'image/png', 'image/gif']
  if (!allowedTypes.includes(file.type)) {
    throw new Error('Invalid file type')
  }

  // 检查扩展名
  const allowedExtensions = ['.jpg', '.jpeg', '.png', '.gif']
  const extension = file.name.toLowerCase().match(/\.[^.]+$/)?.[0]
  if (!extension || !allowedExtensions.includes(extension)) {
    throw new Error('Invalid file extension')
  }

  return true
}
```

#### 验证步骤
- [ ] 所有用户输入通过模式进行验证
- [ ] 文件上传受限（大小、类型、扩展名）
- [ ] 不在查询中直接使用用户输入
- [ ] 使用白名单验证（而非黑名单）
- [ ] 错误信息不泄露敏感信息

### 3. SQL 注入防御 (SQL Injection Prevention)

#### 失败案例：绝对不要拼接 SQL
```typescript
// 危险 - SQL 注入漏洞
const query = `SELECT * FROM users WHERE email = '${userEmail}'`
await db.query(query)
```

#### 通过案例：始终使用参数化查询
```typescript
// 安全 - 参数化查询
const { data } = await supabase
  .from('users')
  .select('*')
  .eq('email', userEmail)

// 或使用纯 SQL
await db.query(
  'SELECT * FROM users WHERE email = $1',
  [userEmail]
)
```

#### 验证步骤
- [ ] 所有数据库查询使用参数化查询
- [ ] 不在 SQL 中拼接字符串
- [ ] 正确使用 ORM/查询构建器
- [ ] Supabase 查询已正确清理

### 4. 身份验证与授权 (Authentication and Authorization)

#### JWT 令牌处理
```typescript
// 失败案例：错误做法 - localStorage（易受 XSS 攻击）
localStorage.setItem('token', token)

// 通过案例：正确做法 - httpOnly cookies
res.setHeader('Set-Cookie',
  `token=${token}; HttpOnly; Secure; SameSite=Strict; Max-Age=3600`)
```

#### 授权检查
```typescript
export async function deleteUser(userId: string, requesterId: string) {
  // 始终先验证授权
  const requester = await db.users.findUnique({
    where: { id: requesterId }
  })

  if (requester.role !== 'admin') {
    return NextResponse.json(
      { error: 'Unauthorized' },
      { status: 403 }
    )
  }

  // 继续执行删除操作
  await db.users.delete({ where: { id: userId } })
}
```

#### 行级安全策略 (Row Level Security - Supabase)
```sql
-- 在所有表上启用 RLS
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

-- 用户只能查看自己的数据
CREATE POLICY "Users view own data"
  ON users FOR SELECT
  USING (auth.uid() = id);

-- 用户只能更新自己的数据
CREATE POLICY "Users update own data"
  ON users FOR UPDATE
  USING (auth.uid() = id);
```

#### 验证步骤
- [ ] 令牌存储在 httpOnly cookies 中（而非 localStorage）
- [ ] 在敏感操作前进行授权检查
- [ ] 在 Supabase 中启用行级安全策略 (RLS)
- [ ] 实现基于角色的访问控制 (RBAC)
- [ ] 安全的会话管理

### 5. XSS 防御 (XSS Prevention)

#### 清理 HTML
```typescript
import DOMPurify from 'isomorphic-dompurify'

// 始终清理用户提供的 HTML
function renderUserContent(html: string) {
  const clean = DOMPurify.sanitize(html, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'p'],
    ALLOWED_ATTR: []
  })
  return <div dangerouslySetInnerHTML={{ __html: clean }} />
}
```

#### 内容安全策略 (Content Security Policy)

从严格策略开始，仅在附带有记录的废弃计划时才放宽策略。
默认不使用 `'unsafe-inline'` 或 `'unsafe-eval'`；它们会抵消 CSP 的大部分保护，应视为临时兼容性债务。

```typescript
// next.config.js
const securityHeaders = [
  {
    key: 'Content-Security-Policy',
    value: `
      default-src 'self';
      base-uri 'self';
      object-src 'none';
      frame-ancestors 'none';
      script-src 'self';
      style-src 'self';
      img-src 'self' data: https:;
      font-src 'self';
      connect-src 'self' https://api.example.com;
    `.replace(/\s{2,}/g, ' ').trim()
  }
]
```

#### 验证步骤
- [ ] 用户提供的 HTML 已清理
- [ ] 配置了 CSP 头部
- [ ] 没有未经验证的动态内容渲染
- [ ] 使用 React 内置的 XSS 保护

### 6. CSRF 防御 (CSRF Protection)

#### CSRF 令牌
```typescript
import { csrf } from '@/lib/csrf'

export async function POST(request: Request) {
  const token = request.headers.get('X-CSRF-Token')

  if (!csrf.verify(token)) {
    return NextResponse.json(
      { error: 'Invalid CSRF token' },
      { status: 403 }
    )
  }

  // 处理请求
}
```

#### SameSite Cookies
```typescript
res.setHeader('Set-Cookie',
  `session=${sessionId}; HttpOnly; Secure; SameSite=Strict`)
```

#### 验证步骤
- [ ] 在改变状态的操作中使用 CSRF 令牌
- [ ] 所有 cookie 设置 SameSite=Strict
- [ ] 实现双层 cookie 提交模式

### 7. 速率限制 (Rate Limiting)

#### API 速率限制
```typescript
import rateLimit from 'express-rate-limit'

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 分钟
  max: 100, // 每个窗口 100 次请求
  message: 'Too many requests'
})

// 应用到路由
app.use('/api/', limiter)
```

#### 高成本操作
```typescript
// 搜索操作的严格限制
const searchLimiter = rateLimit({
  windowMs: 60 * 1000, // 1 分钟
  max: 10, // 每分钟 10 次请求
  message: 'Too many search requests'
})

app.use('/api/search', searchLimiter)
```

#### 验证步骤
- [ ] 所有 API 端点启用速率限制
- [ ] 高成本操作执行更严格的限制
- [ ] 基于 IP 的速率限制
- [ ] 基于用户（已认证）的速率限制

### 8. 敏感数据暴露 (Sensitive Data Exposure)

#### 日志记录
```typescript
// 失败案例：错误做法 - 记录敏感数据
console.log('User login:', { email, password })
console.log('Payment:', { cardNumber, cvv })

// 通过案例：正确做法 - 脱敏处理敏感数据
console.log('User login:', { email, userId })
console.log('Payment:', { last4: card.last4, userId })
```

#### 错误信息
```typescript
// 失败案例：错误做法 - 暴露内部详情
catch (error) {
  return NextResponse.json(
    { error: error.message, stack: error.stack },
    { status: 500 }
  )
}

// 通过案例：正确做法 - 通用错误信息
catch (error) {
  console.error('Internal error:', error)
  return NextResponse.json(
    { error: 'An error occurred. Please try again.' },
    { status: 500 }
  )
}
```

#### 验证步骤
- [ ] 日志中没有密码、令牌或密钥
- [ ] 对用户显示通用错误信息
- [ ] 详细错误仅记录在服务器日志中
- [ ] 不向用户暴露堆栈跟踪

### 9. 区块链安全 (Blockchain Security - Solana)

#### 钱包验证
```typescript
import { verify } from '@solana/web3.js'

async function verifyWalletOwnership(
  publicKey: string,
  signature: string,
  message: string
) {
  try {
    const isValid = verify(
      Buffer.from(message),
      Buffer.from(signature, 'base64'),
      Buffer.from(publicKey, 'base64')
    )
    return isValid
  } catch (error) {
    return false
  }
}
```

#### 交易验证
```typescript
async function verifyTransaction(transaction: Transaction) {
  // 验证收款人
  if (transaction.to !== expectedRecipient) {
    throw new Error('Invalid recipient')
  }

  // 验证金额
  if (transaction.amount > maxAmount) {
    throw new Error('Amount exceeds limit')
  }

  // 验证用户余额充足
  const balance = await getBalance(transaction.from)
  if (balance < transaction.amount) {
    throw new Error('Insufficient balance')
  }

  return true
}
```

#### 验证步骤
- [ ] 钱包签名已验证
- [ ] 交易详情已验证
- [ ] 交易前进行余额检查
- [ ] 不盲目签署交易

### 10. 依赖安全 (Dependency Security)

#### 定期更新
```bash
# 检查漏洞
npm audit

# 自动修复可修复的问题
npm audit fix

# 更新依赖
npm update

# 检查过期包
npm outdated
```

#### 锁定文件
```bash
# 始终提交锁定文件
git add package-lock.json

# 在 CI/CD 中使用以实现可重现构建
npm ci  # 替代 npm install
```

#### 验证步骤
- [ ] 依赖项已更新
- [ ] 没有已知漏洞（npm audit 结果干净）
- [ ] 锁定文件已提交
- [ ] 在 GitHub 上启用 Dependabot
- [ ] 定期进行安全更新

## 安全测试 (Security Testing)

### 自动化安全测试
```typescript
// 测试身份验证
test('requires authentication', async () => {
  const response = await fetch('/api/protected')
  expect(response.status).toBe(401)
})

// 测试授权
test('requires admin role', async () => {
  const response = await fetch('/api/admin', {
    headers: { Authorization: `Bearer ${userToken}` }
  })
  expect(response.status).toBe(403)
})

// 测试输入验证
test('rejects invalid input', async () => {
  const response = await fetch('/api/users', {
    method: 'POST',
    body: JSON.stringify({ email: 'not-an-email' })
  })
  expect(response.status).toBe(400)
})

// 测试速率限制
test('enforces rate limits', async () => {
  const requests = Array(101).fill(null).map(() =>
    fetch('/api/endpoint')
  )

  const responses = await Promise.all(requests)
  const tooManyRequests = responses.filter(r => r.status === 429)

  expect(tooManyRequests.length).toBeGreaterThan(0)
})
```

## 部署前检查清单 (Pre-Deployment Checklist)

在部署到生产环境之前：

- [ ] **密钥**：没有硬编码的密钥，全部使用环境变量
- [ ] **输入验证**：所有用户输入已验证
- [ ] **SQL 注入**：所有查询参数化
- [ ] **XSS**：用户内容已清理
- [ ] **CSRF**：防护已启用
- [ ] **身份验证**：令牌处理正确
- [ ] **授权**：角色检查到位
- [ ] **速率限制**：所有端点已启用
- [ ] **HTTPS**：在生产环境中强制执行
- [ ] **安全头部**：CSP、X-Frame-Options 已配置
- [ ] **错误处理**：错误中不包含敏感数据
- [ ] **日志记录**：不记录敏感数据
- [ ] **依赖项**：已更新，无漏洞
- [ ] **行级安全策略 (RLS)**：在 Supabase 中已启用
- [ ] **CORS**：正确配置
- [ ] **文件上传**：已验证（大小、类型）
- [ ] **钱包签名**：已验证（如果涉及区块链）

## 资源 (Resources)

- OWASP Top 10
- Next.js 安全文档
- Supabase 安全文档
- Web Security Academy (PortSwigger)

---

**请记住**：安全不是可选项。一个漏洞就可能危及整个平台。如有疑问，宁可谨慎。
