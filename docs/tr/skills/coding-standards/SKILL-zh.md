---
name: coding-standards
description: TypeScript、JavaScript、React 和 Node.js 开发的通用编码标准、最佳实践和模式。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# 编码标准与最佳实践 (Coding Standards and Best Practices)

适用于所有项目的通用编码标准。

## 何时启用 (When to Activate)

- 启动新项目或新模块时
- 为代码质量和可维护性进行代码审查时
- 重构现有代码以符合规范时
- 强制命名、格式化或结构一致性时
- 配置 Linting、格式化或类型检查规则时
- 帮助新贡献者熟悉编码规则时

## 代码质量原则 (Code Quality Principles)

### 1. 可读性优先 (Readability First)
- 代码更多是被阅读而非编写
- 清晰的变量和函数命名
- 优先使用自文档化代码而非注释
- 一致的格式化风格

### 2. KISS（保持简单，傻瓜）(Keep It Simple, Stupid)
- 选择能够工作的最简单解决方案
- 避免过度工程化
- 不要过早优化
- 可理解的代码优于聪明的代码

### 3. DRY（不要重复自己）(Don't Repeat Yourself)
- 将公共逻辑提取到函数中
- 创建可复用的组件
- 在模块间共享辅助工具
- 避免复制粘贴式编程

### 4. YAGNI（你不需要它）(You Aren't Gonna Need It)
- 不要在需要之前就创建功能
- 避免投机性泛化
- 仅在必要时增加复杂度
- 从简单开始，必要时重构

## TypeScript/JavaScript 标准 (TypeScript/JavaScript Standards)

### 变量命名 (Variable Naming)

```typescript
// PASS: 好的：描述性命名
const marketSearchQuery = 'election'
const isUserAuthenticated = true
const totalRevenue = 1000

// FAIL: 差的：含糊不清的命名
const q = 'election'
const flag = true
const x = 1000
```

### 函数命名 (Function Naming)

```typescript
// PASS: 好的：动词-名词模式
async function fetchMarketData(marketId: string) { }
function calculateSimilarity(a: number[], b: number[]) { }
function isValidEmail(email: string): boolean { }

// FAIL: 差的：含糊不清或仅用名词
async function market(id: string) { }
function similarity(a, b) { }
function email(e) { }
```

### 不可变性模式（关键）(Immutability Pattern - CRITICAL)

```typescript
// PASS: 始终使用 spread 操作符
const updatedUser = {
  ...user,
  name: 'New Name'
}

const updatedArray = [...items, newItem]

// FAIL: 绝不要直接进行突变
user.name = 'New Name'  // 差 (BAD)
items.push(newItem)     // 差 (BAD)
```

### 错误处理 (Error Handling)

```typescript
// PASS: 好的：全面的错误处理
async function fetchData(url: string) {
  try {
    const response = await fetch(url)

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`)
    }

    return await response.json()
  } catch (error) {
    console.error('Fetch failed:', error)
    throw new Error('Failed to fetch data')
  }
}

// FAIL: 差的：没有错误处理
async function fetchData(url) {
  const response = await fetch(url)
  return response.json()
}
```

### Async/Await 最佳实践 (Async/Await Best Practices)

```typescript
// PASS: 好的：尽可能并行执行
const [users, markets, stats] = await Promise.all([
  fetchUsers(),
  fetchMarkets(),
  fetchStats()
])

// FAIL: 差的：不必要地串行执行
const users = await fetchUsers()
const markets = await fetchMarkets()
const stats = await fetchStats()
```

### 类型安全 (Type Safety)

```typescript
// PASS: 好的：正确的类型定义
interface Market {
  id: string
  name: string
  status: 'active' | 'resolved' | 'closed'
  created_at: Date
}

function getMarket(id: string): Promise<Market> {
  // Implementation
}

// FAIL: 差的：使用 'any'
function getMarket(id: any): Promise<any> {
  // Implementation
}
```

## React 最佳实践 (React Best Practices)

### 组件结构 (Component Structure)

```typescript
// PASS: 好的：带类型定义的函数式组件
interface ButtonProps {
  children: React.ReactNode
  onClick: () => void
  disabled?: boolean
  variant?: 'primary' | 'secondary'
}

export function Button({
  children,
  onClick,
  disabled = false,
  variant = 'primary'
}: ButtonProps) {
  return (
    <button
      onClick={onClick}
      disabled={disabled}
      className={`btn btn-${variant}`}
    >
      {children}
    </button>
  )
}

// FAIL: 差的：没有类型，结构不清晰
export function Button(props) {
  return <button onClick={props.onClick}>{props.children}</button>
}
```

### 自定义 Hook (Custom Hooks)

```typescript
// PASS: 好的：可复用的自定义 hook
export function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value)

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value)
    }, delay)

    return () => clearTimeout(handler)
  }, [value, delay])

  return debouncedValue
}

// 使用方式
const debouncedQuery = useDebounce(searchQuery, 500)
```

### 状态管理 (State Management)

```typescript
// PASS: 好的：正确的状态更新
const [count, setCount] = useState(0)

// 基于前一个状态的函数式更新
setCount(prev => prev + 1)

// FAIL: 差的：直接引用状态
setCount(count + 1)  // 在异步场景中可能过期
```

### 条件渲染 (Conditional Rendering)

```typescript
// PASS: 好的：清晰的条件渲染
{isLoading && <Spinner />}
{error && <ErrorMessage error={error} />}
{data && <DataDisplay data={data} />}

// FAIL: 差的：三元表达式地狱
{isLoading ? <Spinner /> : error ? <ErrorMessage error={error} /> : data ? <DataDisplay data={data} /> : null}
```

## API 设计标准 (API Design Standards)

### REST API 规则 (REST API Rules)

```
GET    /api/markets              # 列出所有市场 (List all markets)
GET    /api/markets/:id          # 获取特定市场 (Get specific market)
POST   /api/markets              # 创建新市场 (Create new market)
PUT    /api/markets/:id          # 更新市场 - 全量 (Update market - full)
PATCH  /api/markets/:id          # 更新市场 - 部分 (Update market - partial)
DELETE /api/markets/:id          # 删除市场 (Delete market)

# 过滤用的查询参数 (Query parameters for filtering)
GET /api/markets?status=active&limit=10&offset=0
```

### 响应格式 (Response Format)

```typescript
// PASS: 好的：一致的响应结构
interface ApiResponse<T> {
  success: boolean
  data?: T
  error?: string
  meta?: {
    total: number
    page: number
    limit: number
  }
}

// 成功响应
return NextResponse.json({
  success: true,
  data: markets,
  meta: { total: 100, page: 1, limit: 10 }
})

// 错误响应
return NextResponse.json({
  success: false,
  error: 'Invalid request'
}, { status: 400 })
```

### 输入验证 (Input Validation)

```typescript
import { z } from 'zod'

// PASS: 好的：Schema 验证
const CreateMarketSchema = z.object({
  name: z.string().min(1).max(200),
  description: z.string().min(1).max(2000),
  endDate: z.string().datetime(),
  categories: z.array(z.string()).min(1)
})

export async function POST(request: Request) {
  const body = await request.json()

  try {
    const validated = CreateMarketSchema.parse(body)
    // 使用验证过的数据继续处理
  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json({
        success: false,
        error: 'Validation failed',
        details: error.errors
      }, { status: 400 })
    }
  }
}
```

## 文件组织 (File Organization)

### 项目结构 (Project Structure)

```
src/
├── app/                    # Next.js App Router
│   ├── api/               # API 路由 (API routes)
│   ├── markets/           # 市场页面 (Market pages)
│   └── (auth)/           # 认证页面 - 路由组 (Auth pages - route groups)
├── components/            # React 组件 (React components)
│   ├── ui/               # 通用 UI 组件
│   ├── forms/            # 表单组件
│   └── layouts/          # 布局组件
├── hooks/                # 自定义 React hooks
├── lib/                  # 辅助工具和配置
│   ├── api/             # API 客户端
│   ├── utils/           # 工具函数
│   └── constants/       # 常量
├── types/                # TypeScript 类型定义
└── styles/              # 全局样式
```

### 文件命名 (File Naming)

```
components/Button.tsx          # 组件使用 PascalCase
hooks/useAuth.ts              # 以 'use' 前缀的 camelCase
lib/formatDate.ts             # 辅助工具使用 camelCase
types/market.types.ts         # 使用 .types 后缀的 camelCase
```

## 注释与文档 (Comments and Documentation)

### 何时添加注释 (When to Comment)

```typescript
// PASS: 好的：解释"为什么"，而非"什么"
// 为避免中断期间 API 过载，使用指数退避
const delay = Math.min(1000 * Math.pow(2, retryCount), 30000)

// 此处出于大数组性能考虑，有意使用了突变
items.push(newItem)

// FAIL: 差的：说明显而易见的事情
// 计数器加 1
count++

// 将名称设置为用户名
name = user.name
```

### 公共 API 的 JSDoc (JSDoc for Public APIs)

```typescript
/**
 * 使用语义相似度搜索市场。
 *
 * @param query - 自然语言搜索查询
 * @param limit - 最大结果数（默认：10）
 * @returns 按相似度评分排序的市场数组
 * @throws {Error} 如果 OpenAI API 失败或 Redis 不可用
 *
 * @example
 * ```typescript
 * const results = await searchMarkets('election', 5)
 * console.log(results[0].name) // "Trump vs Biden"
 * ```
 */
export async function searchMarkets(
  query: string,
  limit: number = 10
): Promise<Market[]> {
  // Implementation
}
```

## 性能最佳实践 (Performance Best Practices)

### 记忆化 (Memoization)

```typescript
import { useMemo, useCallback } from 'react'

// PASS: 好的：对昂贵计算进行 memoize
const sortedMarkets = useMemo(() => {
  return markets.sort((a, b) => b.volume - a.volume)
}, [markets])

// PASS: 好的：对回调进行 memoize
const handleSearch = useCallback((query: string) => {
  setSearchQuery(query)
}, [])
```

### 懒加载 (Lazy Loading)

```typescript
import { lazy, Suspense } from 'react'

// PASS: 好的：对重型组件进行懒加载
const HeavyChart = lazy(() => import('./HeavyChart'))

export function Dashboard() {
  return (
    <Suspense fallback={<Spinner />}>
      <HeavyChart />
    </Suspense>
  )
}
```

### 数据库查询 (Database Queries)

```typescript
// PASS: 好的：只选择需要的列
const { data } = await supabase
  .from('markets')
  .select('id, name, status')
  .limit(10)

// FAIL: 差的：选择所有内容
const { data } = await supabase
  .from('markets')
  .select('*')
```

## 测试标准 (Test Standards)

### 测试结构（AAA 模式）(Test Structure - AAA Pattern)

```typescript
test('正确计算相似度', () => {
  // Arrange（准备）
  const vector1 = [1, 0, 0]
  const vector2 = [0, 1, 0]

  // Act（执行）
  const similarity = calculateCosineSimilarity(vector1, vector2)

  // Assert（断言）
  expect(similarity).toBe(0)
})
```

### 测试命名 (Test Naming)

```typescript
// PASS: 好的：描述性测试名称
test('未找到匹配查询的市场时返回空数组', () => { })
test('OpenAI API 密钥缺失时抛出错误', () => { })
test('Redis 不可用时回退到子串搜索', () => { })

// FAIL: 差的：含糊不清的测试名称
test('能工作', () => { })
test('搜索测试', () => { })
```

## 代码异味检测 (Code Smell Detection)

注意以下反模式：

### 1. 长函数 (Long Functions)
```typescript
// FAIL: 差的：超过 50 行的函数
function processMarketData() {
  // 100 行代码
}

// PASS: 好的：拆分为小函数
function processMarketData() {
  const validated = validateData()
  const transformed = transformData(validated)
  return saveData(transformed)
}
```

### 2. 深度嵌套 (Deep Nesting)
```typescript
// FAIL: 差的：5 层以上嵌套
if (user) {
  if (user.isAdmin) {
    if (market) {
      if (market.isActive) {
        if (hasPermission) {
          // 执行某些操作
        }
      }
    }
  }
}

// PASS: 好的：提前返回
if (!user) return
if (!user.isAdmin) return
if (!market) return
if (!market.isActive) return
if (!hasPermission) return

// 执行某些操作
```

### 3. 魔法数字 (Magic Numbers)
```typescript
// FAIL: 差的：未解释的数字
if (retryCount > 3) { }
setTimeout(callback, 500)

// PASS: 好的：有命名的常量
const MAX_RETRIES = 3
const DEBOUNCE_DELAY_MS = 500

if (retryCount > MAX_RETRIES) { }
setTimeout(callback, DEBOUNCE_DELAY_MS)
```

**记住**：代码质量不容妥协。清晰、可维护的代码能确保快速开发和安全重构。
