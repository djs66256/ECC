---
name: security-review
description: 在添加身份验证（Authentication）、处理用户输入（User Input）、使用机密（Secret）、创建 API 端点（API Endpoint）或实现支付（Payment）/敏感功能时使用此技能。提供全面的安全检查清单和模式。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# 安全审查技能 (Security Review Skill)

此技能确保所有代码遵循安全最佳实践（Security Best Practices），并识别潜在的安全漏洞（Security Vulnerabilities）。

## 何时使用

- 在实现身份验证（Authentication）或授权（Authorization）时
- 在处理用户输入（User Input）或文件上传（File Upload）时
- 在创建新的 API 端点（API Endpoint）时
- 在使用机密（Secret）或凭据（Credential）时
- 在实现支付（Payment）功能时
- 在存储或传输敏感数据（Sensitive Data）时
- 在集成第三方 API（Third-party API）时

## 安全检查清单

### 1. 机密管理 (Secret Management)

#### 失败：绝对不要这样做
```typescript
const apiKey = "sk-proj-xxxxx"  // Hardcoded secret
const dbPassword = "password123" // Kaynak kodda
```

#### 通过：始终这样做
```typescript
const apiKey = process.env.OPENAI_API_KEY
const dbUrl = process.env.DATABASE_URL

// Secret'ların var olduğunu doğrula
if (!apiKey) {
  throw new Error('OPENAI_API_KEY not configured')
}
```

#### 验证步骤
- [ ] 没有硬编码的 API 密钥（API Key）、令牌（Token）或密码
- [ ] 所有机密（Secret）存储在环境变量（Environment Variable）中
- [ ] `.env.local` 在 `.gitignore` 中
- [ ] Git 历史（Git History）中没有机密
- [ ] 生产环境的机密存储在托管平台上（Vercel、Railway）

### 2. 输入验证 (Input Validation)

#### 始终验证用户输入
```typescript
import { z } from 'zod'

// Doğrulama şeması tanımla
const CreateUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(100),
  age: z.number().int().min(0).max(150)
})

// İşlemeden önce doğrula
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
  // Boyut kontrolü (5MB max)
  const maxSize = 5 * 1024 * 1024
  if (file.size > maxSize) {
    throw new Error('Dosya çok büyük (max 5MB)')
  }

  // Tip kontrolü
  const allowedTypes = ['image/jpeg', 'image/png', 'image/gif']
  if (!allowedTypes.includes(file.type)) {
    throw new Error('Geçersiz dosya tipi')
  }

  // Uzantı kontrolü
  const allowedExtensions = ['.jpg', '.jpeg', '.png', '.gif']
  const extension = file.name.toLowerCase().match(/\.[^.]+$/)?.[0]
  if (!extension || !allowedExtensions.includes(extension)) {
    throw new Error('Geçersiz dosya uzantısı')
  }

  return true
}
```

#### 验证步骤
- [ ] 所有用户输入已通过模式（Schema）验证
- [ ] 文件上传受到限制（大小、类型、扩展名）
- [ ] 用户输入未直接用于查询
- [ ] 使用白名单（Whitelist）验证（而非黑名单 Blacklist）
- [ ] 错误消息（Error Message）不泄露敏感信息

### 3. SQL 注入 (SQL Injection) 防御

#### 失败：绝对不要使用 SQL 字符串拼接
```typescript
// TEHLİKELİ - SQL Injection açığı
const query = `SELECT * FROM users WHERE email = '${userEmail}'`
await db.query(query)
```

#### 通过：始终使用参数化查询
```typescript
// Güvenli - parametreli sorgu
const { data } = await supabase
  .from('users')
  .select('*')
  .eq('email', userEmail)

// Veya raw SQL ile
await db.query(
  'SELECT * FROM users WHERE email = $1',
  [userEmail]
)
```

#### 验证步骤
- [ ] 所有数据库查询均为参数化查询（Parameterized Query）
- [ ] SQL 中没有字符串拼接
- [ ] ORM（对象关系映射）/查询构建器（Query Builder）使用正确
- [ ] Supabase 查询已正确清理（Sanitize）

### 4. 身份验证 (Authentication) 与授权 (Authorization)

#### JWT 令牌 (JWT Token) 处理
```typescript
// FAIL: YANLIŞ: localStorage (XSS'e karşı savunmasız)
localStorage.setItem('token', token)

// PASS: DOĞRU: httpOnly cookies
res.setHeader('Set-Cookie',
  `token=${token}; HttpOnly; Secure; SameSite=Strict; Max-Age=3600`)
```

#### 授权检查
```typescript
export async function deleteUser(userId: string, requesterId: string) {
  // HER ZAMAN önce yetkilendirmeyi doğrula
  const requester = await db.users.findUnique({
    where: { id: requesterId }
  })

  if (requester.role !== 'admin') {
    return NextResponse.json(
      { error: 'Unauthorized' },
      { status: 403 }
    )
  }

  // Silme işlemine devam et
  await db.users.delete({ where: { id: userId } })
}
```

#### 行级安全 (Row Level Security, Supabase)
```sql
-- Tüm tablolarda RLS'yi aktifleştir
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

-- Kullanıcılar sadece kendi verilerini görebilir
CREATE POLICY "Users view own data"
  ON users FOR SELECT
  USING (auth.uid() = id);

-- Kullanıcılar sadece kendi verilerini güncelleyebilir
CREATE POLICY "Users update own data"
  ON users FOR UPDATE
  USING (auth.uid() = id);
```

#### 验证步骤
- [ ] 令牌（Token）存储在 httpOnly cookie 中（而非 localStorage）
- [ ] 在敏感操作前执行授权检查
- [ ] Supabase 中已启用行级安全（Row Level Security, RLS）
- [ ] 已实施基于角色的访问控制（Role-Based Access Control, RBAC）
- [ ] 会话（Session）管理安全

### 5. XSS (跨站脚本攻击, Cross-Site Scripting) 防御

#### 清理 HTML
```typescript
import DOMPurify from 'isomorphic-dompurify'

// HER ZAMAN kullanıcı tarafından sağlanan HTML'i sanitize et
function renderUserContent(html: string) {
  const clean = DOMPurify.sanitize(html, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'p'],
    ALLOWED_ATTR: []
  })
  return <div dangerouslySetInnerHTML={{ __html: clean }} />
}
```

#### 内容安全策略 (Content Security Policy, CSP)
```typescript
// next.config.js
const securityHeaders = [
  {
    key: 'Content-Security-Policy',
    value: `
      default-src 'self';
      script-src 'self' 'unsafe-eval' 'unsafe-inline';
      style-src 'self' 'unsafe-inline';
      img-src 'self' data: https:;
      font-src 'self';
      connect-src 'self' https://api.example.com;
    `.replace(/\s{2,}/g, ' ').trim()
  }
]
```

#### 验证步骤
- [ ] 用户提供的 HTML 已清理（Sanitize）
- [ ] 已配置 CSP（内容安全策略）标头
- [ ] 没有未经验证的动态内容渲染
- [ ] 使用了 React 内置的 XSS 防护

### 6. CSRF (跨站请求伪造, Cross-Site Request Forgery) 防护

#### CSRF 令牌 (CSRF Token)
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

  // İsteği işle
}
```

#### SameSite Cookie
```typescript
res.setHeader('Set-Cookie',
  `session=${sessionId}; HttpOnly; Secure; SameSite=Strict`)
```

#### 验证步骤
- [ ] 状态变更操作使用 CSRF 令牌
- [ ] 所有 Cookie 使用 SameSite=Strict
- [ ] 已实施双重提交 Cookie 模式（Double-Submit Cookie Pattern）

### 7. 速率限制 (Rate Limiting)

#### API 速率限制
```typescript
import rateLimit from 'express-rate-limit'

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 dakika
  max: 100, // Pencere başına 100 istek
  message: 'Çok fazla istek'
})

// Route'lara uygula
app.use('/api/', limiter)
```

#### 高开销操作
```typescript
// Aramalar için agresif rate limiting
const searchLimiter = rateLimit({
  windowMs: 60 * 1000, // 1 dakika
  max: 10, // Dakikada 10 istek
  message: 'Çok fazla arama isteği'
})

app.use('/api/search', searchLimiter)
```

#### 验证步骤
- [ ] 所有 API 端点（API Endpoint）启用速率限制
- [ ] 高开销操作设置更严格的限制
- [ ] 基于 IP 的速率限制
- [ ] 基于用户的速率限制（已认证）

### 8. 敏感数据泄露 (Sensitive Data Exposure)

#### 日志记录 (Logging)
```typescript
// FAIL: YANLIŞ: Hassas veri loglama
console.log('User login:', { email, password })
console.log('Payment:', { cardNumber, cvv })

// PASS: DOĞRU: Hassas veriyi gizle
console.log('User login:', { email, userId })
console.log('Payment:', { last4: card.last4, userId })
```

#### 错误消息 (Error Message)
```typescript
// FAIL: YANLIŞ: İç detayları açığa çıkarma
catch (error) {
  return NextResponse.json(
    { error: error.message, stack: error.stack },
    { status: 500 }
  )
}

// PASS: DOĞRU: Genel hata mesajları
catch (error) {
  console.error('Internal error:', error)
  return NextResponse.json(
    { error: 'Bir hata oluştu. Lütfen tekrar deneyin.' },
    { status: 500 }
  )
}
```

#### 验证步骤
- [ ] 日志中没有密码、令牌（Token）或机密（Secret）
- [ ] 面向用户使用通用错误消息
- [ ] 详细错误仅保留在服务器日志中
- [ ] 不向用户展示堆栈跟踪（Stack Trace）

### 9. 区块链安全 (Blockchain Security) (Solana)

#### 钱包 (Wallet) 验证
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

#### 交易 (Transaction) 验证
```typescript
async function verifyTransaction(transaction: Transaction) {
  // Alıcıyı doğrula
  if (transaction.to !== expectedRecipient) {
    throw new Error('Geçersiz alıcı')
  }

  // Miktarı doğrula
  if (transaction.amount > maxAmount) {
    throw new Error('Miktar limiti aşıyor')
  }

  // Kullanıcının yeterli bakiyesi olduğunu doğrula
  const balance = await getBalance(transaction.from)
  if (balance < transaction.amount) {
    throw new Error('Yetersiz bakiye')
  }

  return true
}
```

#### 验证步骤
- [ ] 钱包签名（Wallet Signature）已验证
- [ ] 交易详情（Transaction Detail）已验证
- [ ] 交易前检查余额
- [ ] 没有盲目交易签名（Blind Transaction Signing）

### 10. 依赖安全 (Dependency Security)

#### 定期更新
```bash
# Güvenlik açıklarını kontrol et
npm audit

# Otomatik düzeltilebilir sorunları düzelt
npm audit fix

# Bağımlılıkları güncelle
npm update

# Eski paketleri kontrol et
npm outdated
```

#### 锁定文件 (Lock File)
```bash
# HER ZAMAN lock dosyalarını commit et
git add package-lock.json

# CI/CD'de tekrarlanabilir build'ler için kullan
npm ci  # npm install yerine
```

#### 验证步骤
- [ ] 依赖项（Dependency）保持最新
- [ ] 没有已知的安全漏洞（npm audit 通过）
- [ ] 锁定文件（Lock File）已提交
- [ ] GitHub 上启用了 Dependabot
- [ ] 定期进行安全更新

## 安全测试 (Security Testing)

### 自动化安全测试
```typescript
// Kimlik doğrulama testi
test('kimlik doğrulama gerektirir', async () => {
  const response = await fetch('/api/protected')
  expect(response.status).toBe(401)
})

// Yetkilendirme testi
test('admin rolü gerektirir', async () => {
  const response = await fetch('/api/admin', {
    headers: { Authorization: `Bearer ${userToken}` }
  })
  expect(response.status).toBe(403)
})

// Input doğrulama testi
test('geçersiz input'u reddeder', async () => {
  const response = await fetch('/api/users', {
    method: 'POST',
    body: JSON.stringify({ email: 'not-an-email' })
  })
  expect(response.status).toBe(400)
})

// Rate limiting testi
test('rate limit'leri zorlar', async () => {
  const requests = Array(101).fill(null).map(() =>
    fetch('/api/endpoint')
  )

  const responses = await Promise.all(requests)
  const tooManyRequests = responses.filter(r => r.status === 429)

  expect(tooManyRequests.length).toBeGreaterThan(0)
})
```

## 部署前安全检查清单

在任何生产环境（Production）部署之前：

- [ ] **机密（Secret）**：没有硬编码的机密，全部使用环境变量
- [ ] **输入验证（Input Validation）**：所有用户输入已验证
- [ ] **SQL 注入（SQL Injection）**：所有查询使用参数化查询
- [ ] **XSS（跨站脚本攻击）**：用户内容已清理
- [ ] **CSRF（跨站请求伪造）**：防护已启用
- [ ] **身份验证（Authentication）**：令牌处理正确
- [ ] **授权（Authorization）**：角色检查到位
- [ ] **速率限制（Rate Limiting）**：所有端点已启用
- [ ] **HTTPS**：生产环境强制使用
- [ ] **安全标头（Security Headers）**：已配置 CSP、X-Frame-Options
- [ ] **错误处理（Error Handling）**：错误中不包含敏感数据
- [ ] **日志记录（Logging）**：不记录敏感数据
- [ ] **依赖项（Dependency）**：保持最新，无安全漏洞
- [ ] **行级安全（Row Level Security, RLS）**：Supabase 中已启用
- [ ] **CORS（跨域资源共享）**：正确配置
- [ ] **文件上传（File Upload）**：已验证（大小、类型）
- [ ] **钱包签名（Wallet Signature）**：已验证（如果使用区块链）

## 资源

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Next.js Security](https://nextjs.org/docs/security)
- [Supabase Security](https://supabase.com/docs/guides/auth)
- [Web Security Academy](https://portswigger.net/web-security)

---

**请记住**：安全不是可选项。一个安全漏洞（Security Vulnerability）可能危及整个平台。如有疑问，请保持谨慎。
