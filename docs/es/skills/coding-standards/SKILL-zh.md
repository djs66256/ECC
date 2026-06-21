---
name: coding-standards
description: 跨项目基础编码规范，涵盖命名约定、可读性、不可变性和代码质量审查。对于特定框架模式，请使用前端或后端技能。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 编码规范与最佳实践 (Estándares de Codificación y Buenas Prácticas)

适用于所有项目的基础编码规范。

本技能是共享基线，而非框架的详细手册。

- 对于 React、状态管理、表单、渲染和 UI 架构，请使用 `frontend-patterns`。
- 对于仓库/服务层、端点设计、验证和服务器特定方面，请使用 `backend-patterns` 或 `api-design`。
- 当你需要最简短的可复用规则层级而非完整的技能讲解时，请使用 `rules/common/coding-style.md`。

## 何时启用 (Cuando Activar)

- 启动新项目或新模块时
- 审查代码质量和可维护性时
- 重构现有代码以符合规范时
- 强制执行命名、格式或结构一致性时
- 配置 linting、格式化或类型检查规则时
- 让新成员熟悉编码规范时

## 范围限制 (Limites de Alcance)

启用本技能以处理：
- 描述性命名
- 不可变性默认值
- 可读性、KISS、DRY 和 YAGNI 原则
- 错误处理期望和代码异味审查

不以本技能为主要来源处理：
- React 组合、hooks 或渲染模式
- 后端架构、API 设计或数据库层
- 当已有更具体的 ECC 技能时的特定框架指导

## 代码质量原则 (Principios de Calidad de Código)

### 1. 可读性优先 (Legibilidad Primero)
- 代码被阅读的次数远多于编写的次数
- 变量和函数使用清晰的命名
- 自文档化代码优于注释
- 一致的格式

### 2. KISS (Keep It Simple, Stupid)
- 选择能用的最简单方案
- 避免过度设计
- 不要过早优化
- 易于理解 > 巧妙的代码

### 3. DRY (Don't Repeat Yourself)
- 将通用逻辑提取为函数
- 创建可复用的组件
- 在模块间共享工具方法
- 避免复制粘贴式编程

### 4. YAGNI (You Aren't Gonna Need It)
- 不要在需要之前就构建功能
- 避免推测性的通用化
- 仅在需要时增加复杂性
- 从简单开始，需要时再重构

## TypeScript/JavaScript 标准 (Estandares TypeScript/JavaScript)

### 变量命名 (Nomenclatura de Variables)

```typescript
// PASS: 通过: 描述性命名
const marketSearchQuery = 'election'
const isUserAuthenticated = true
const totalRevenue = 1000

// FAIL: 失败: 不清晰的命名
const q = 'election'
const flag = true
const x = 1000
```

### 函数命名 (Nomenclatura de Funciones)

```typescript
// PASS: 通过: 动词-名词模式
async function fetchMarketData(marketId: string) { }
function calculateSimilarity(a: number[], b: number[]) { }
function isValidEmail(email: string): boolean { }

// FAIL: 失败: 不清晰或仅为名词
async function market(id: string) { }
function similarity(a, b) { }
function email(e) { }
```

### 不可变性模式 (Patron de Inmutabilidad) — 关键

```typescript
// PASS: 通过: 始终使用展开运算符
const updatedUser = {
  ...user,
  name: 'New Name'
}

const updatedArray = [...items, newItem]

// FAIL: 失败: 绝不直接修改
user.name = 'New Name'  // 错误
items.push(newItem)     // 错误
```

### 错误处理 (Manejo de Errores)

```typescript
// PASS: 通过: 全面的错误处理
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

// FAIL: 失败: 没有错误处理
async function fetchData(url) {
  const response = await fetch(url)
  return response.json()
}
```

### Async/Await 最佳实践 (Buenas Practicas de Async/Await)

```typescript
// PASS: 通过: 尽可能并行执行
const [users, markets, stats] = await Promise.all([
  fetchUsers(),
  fetchMarkets(),
  fetchStats()
])

// FAIL: 失败: 不必要时顺序执行
const users = await fetchUsers()
const markets = await fetchMarkets()
const stats = await fetchStats()
```

### 类型安全 (Seguridad de Tipos)

```typescript
// PASS: 通过: 合适的类型
interface Market {
  id: string
  name: string
  status: 'active' | 'resolved' | 'closed'
  created_at: Date
}

function getMarket(id: string): Promise<Market> {
  // 实现
}

// FAIL: 失败: 使用 'any'
function getMarket(id: any): Promise<any> {
  // 实现
}
```

## React 最佳实践 (Buenas Practicas de React)

### 组件结构 (Estructura de Componentes)

```typescript
// PASS: 通过: 带类型的函数式组件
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

// FAIL: 失败: 无类型，结构不清晰
export function Button(props) {
  return <button onClick={props.onClick}>{props.children}</button>
}
```

### 自定义 Hooks (Custom Hooks)

```typescript
// PASS: 通过: 可复用的自定义 hook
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

// 使用
const debouncedQuery = useDebounce(searchQuery, 500)
```

### 状态管理 (Gestion de Estado)

```typescript
// PASS: 通过: 正确的状态更新
const [count, setCount] = useState(0)

// 基于前一个状态的功能性更新
setCount(prev => prev + 1)

// FAIL: 失败: 直接引用状态
setCount(count + 1)  // 在异步场景下可能过时
```

### 条件渲染 (Renderizado Condicional)

```typescript
// PASS: 通过: 清晰的条件渲染
{isLoading && <Spinner />}
{error && <ErrorMessage error={error} />}
{data && <DataDisplay data={data} />}

// FAIL: 失败: 三元表达式嵌套地狱
{isLoading ? <Spinner /> : error ? <ErrorMessage error={error} /> : data ? <DataDisplay data={data} /> : null}
```

## API 设计标准 (Estandares de Diseno de API)

### REST API 约定 (Convenciones de API REST)

```
GET    /api/markets              # 列出所有 markets
GET    /api/markets/:id          # 获取指定 market
POST   /api/markets              # 创建新 market
PUT    /api/markets/:id          # 更新 market（全量）
PATCH  /api/markets/:id          # 更新 market（部分）
DELETE /api/markets/:id          # 删除 market

# 用于过滤的查询参数
GET /api/markets?status=active&limit=10&offset=0
```

### 响应格式 (Formato de Respuesta)

```typescript
// PASS: 通过: 一致的响应结构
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

### 输入验证 (Validacion de Entrada)

```typescript
import { z } from 'zod'

// PASS: 通过: 使用 schema 进行验证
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
    // 使用验证后的数据继续处理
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

## 文件组织 (Organizacion de Archivos)

### 项目结构 (Estructura del Proyecto)

```
src/
├── app/                    # Next.js App Router
│   ├── api/               # API 路由
│   ├── markets/           # Markets 页面
│   └── (auth)/           # Auth 页面（路由组）
├── components/            # React 组件
│   ├── ui/               # 通用 UI 组件
│   ├── forms/            # 表单组件
│   └── layouts/          # 布局组件
├── hooks/                # 自定义 React hooks
├── lib/                  # 工具和配置
│   ├── api/             # API 客户端
│   ├── utils/           # 辅助函数
│   └── constants/       # 常量
├── types/                # TypeScript 类型
└── styles/              # 全局样式
```

### 文件命名 (Nomenclatura de Archivos)

```
components/Button.tsx          # 组件使用 PascalCase
hooks/useAuth.ts              # 工具函数使用 camelCase，带 'use' 前缀
lib/formatDate.ts             # 工具函数使用 camelCase
types/market.types.ts         # camelCase 加 .types 后缀
```

## 注释与文档 (Comentarios y Documentacion)

### 何时添加注释 (Cuando Comentar)

```typescript
// PASS: 通过: 解释原因，而非内容
// 使用指数退避避免在中断期间过载 API
const delay = Math.min(1000 * Math.pow(2, retryCount), 30000)

// 此处为性能考虑故意使用可变操作（大数组场景）
items.push(newItem)

// FAIL: 失败: 陈述显而易见的内容
// 计数器加 1
count++

// 将名称设置为用户名称
name = user.name
```

### 公共 API 的 JSDoc

```typescript
/**
 * 使用语义相似度搜索 markets。
 *
 * @param query - 自然语言搜索查询
 * @param limit - 最大返回结果数（默认：10）
 * @returns 按相似度评分排序的 markets 数组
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
  // 实现
}
```

## 性能最佳实践 (Buenas Practicas de Rendimiento)

### 记忆化 (Memoizacion)

```typescript
import { useMemo, useCallback } from 'react'

// PASS: 通过: 记忆化昂贵计算
const sortedMarkets = useMemo(() => {
  return markets.sort((a, b) => b.volume - a.volume)
}, [markets])

// PASS: 通过: 记忆化回调
const handleSearch = useCallback((query: string) => {
  setSearchQuery(query)
}, [])
```

### 懒加载 (Carga Diferida)

```typescript
import { lazy, Suspense } from 'react'

// PASS: 通过: 懒加载重型组件
const HeavyChart = lazy(() => import('./HeavyChart'))

export function Dashboard() {
  return (
    <Suspense fallback={<Spinner />}>
      <HeavyChart />
    </Suspense>
  )
}
```

### 数据库查询 (Consultas de Base de Datos)

```typescript
// PASS: 通过: 只选择需要的列
const { data } = await supabase
  .from('markets')
  .select('id, name, status')
  .limit(10)

// FAIL: 失败: 选择所有列
const { data } = await supabase
  .from('markets')
  .select('*')
```

## 测试标准 (Estandares de Pruebas)

### 测试结构（AAA 模式）(Patron AAA)

```typescript
test('calculates similarity correctly', () => {
  // Arrange（准备）
  const vector1 = [1, 0, 0]
  const vector2 = [0, 1, 0]

  // Act（执行）
  const similarity = calculateCosineSimilarity(vector1, vector2)

  // Assert（断言）
  expect(similarity).toBe(0)
})
```

### 测试命名 (Nomenclatura de Pruebas)

```typescript
// PASS: 通过: 描述性测试名称
test('returns empty array when no markets match query', () => { })
test('throws error when OpenAI API key is missing', () => { })
test('falls back to substring search when Redis unavailable', () => { })

// FAIL: 失败: 模糊的测试名称
test('works', () => { })
test('test search', () => { })
```

## 代码异味检测 (Deteccion de Code Smells)

注意以下反模式：

### 1. 过长函数 (Funciones Largas)
```typescript
// FAIL: 失败: 函数超过 50 行
function processMarketData() {
  // 100 行代码
}

// PASS: 通过: 拆分为更小的函数
function processMarketData() {
  const validated = validateData()
  const transformed = transformData(validated)
  return saveData(transformed)
}
```

### 2. 深度嵌套 (Anidamiento Profundo)
```typescript
// FAIL: 失败: 5 层以上嵌套
if (user) {
  if (user.isAdmin) {
    if (market) {
      if (market.isActive) {
        if (hasPermission) {
          // 执行操作
        }
      }
    }
  }
}

// PASS: 通过: 提前返回
if (!user) return
if (!user.isAdmin) return
if (!market) return
if (!market.isActive) return
if (!hasPermission) return

// 执行操作
```

### 3. 魔数 (Numeros Magicos)
```typescript
// FAIL: 失败: 无解释的数字
if (retryCount > 3) { }
setTimeout(callback, 500)

// PASS: 通过: 命名常量
const MAX_RETRIES = 3
const DEBOUNCE_DELAY_MS = 500

if (retryCount > MAX_RETRIES) { }
setTimeout(callback, DEBOUNCE_DELAY_MS)
```

**记住**：代码质量不可妥协。清晰、可维护的代码能实现快速开发和有信心的重构。
