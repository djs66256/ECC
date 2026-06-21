---
name: tdd-workflow
description: 在编写新功能、修复错误或重构代码时使用此技能。应用测试驱动开发，包含单元测试、集成测试和 E2E 测试，覆盖率达 80% 以上。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 测试驱动开发工作流

此技能确保所有代码开发遵循 TDD 原则，并具有完整的测试覆盖。

## 何时使用

- 编写新功能
- 修复错误或问题
- 重构现有代码
- 添加 API 端点
- 创建新组件

## 基本原则

### 1. 测试先于代码
始终先编写测试，然后实现代码使其通过。

### 2. 覆盖率要求
- 最低 80% 的覆盖率（单元 + 集成 + E2E）
- 覆盖所有边界情况
- 测试过的错误场景
- 验证过的边界条件

### 3. 测试类型

#### 单元测试
- 单个函数和工具函数
- 组件逻辑
- 纯函数
- 辅助函数和工具

#### 集成测试
- API 端点
- 数据库操作
- 服务间交互
- 外部 API 调用

#### E2E 测试（Playwright）
- 关键用户流程
- 完整工作流
- 浏览器自动化
- UI 交互

### 4. Git 检查点
- 如果仓库使用 Git，在每个 TDD 阶段之后创建一个检查点提交
- 在完成工作流之前，不要压缩或重写这些检查点提交
- 每个检查点提交消息必须描述阶段和捕获的确切证据
- 仅计入在当前活跃分支上为当前任务创建的提交
- 不要将其他分支的提交、无关的先前工作或遥远的分支历史视为有效的检查点证据
- 在将检查点视为已完成之前，验证提交从当前活跃分支的 `HEAD` 可达，并且属于当前任务序列
- 推荐的紧凑工作流是：
  - 一个提交用于添加失败测试并验证 RED
  - 一个提交用于应用最小修复并验证 GREEN
  - 一个可选的完整重构提交
- 如果测试提交明显对应 RED，修复提交明显对应 GREEN，则不需要单独的仅证据提交

## TDD 工作流步骤

### 步骤 1：编写用户旅程
```
作为 [角色]，我想要 [行为]，以便 [收益]

示例：
作为用户，我想要语义化搜索市场，
以便即使没有精确关键词也能找到相关的市场。
```

### 步骤 2：生成测试用例
为每个用户旅程创建完整的测试用例：

```typescript
describe('Semantic Search', () => {
  it('returns relevant markets for query', async () => {
    // 测试实现
  })

  it('handles empty query gracefully', async () => {
    // 测试边界情况
  })

  it('falls back to substring search when Redis unavailable', async () => {
    // 测试回退行为
  })

  it('sorts results by similarity score', async () => {
    // 测试排序逻辑
  })
})
```

### 步骤 3：运行测试（应失败）
```bash
npm test
# 测试应失败 — 我们尚未实现
```

此步骤是强制性的，是所有生产环境变更的 RED 关卡。

在修改业务逻辑或其他生产代码之前，必须通过以下方式之一验证有效的 RED 状态：
- 运行时 RED：
  - 相关测试目标编译成功
  - 新的或修改的测试确实被执行
  - 结果为 RED
- 编译时 RED：
  - 新测试实例化、引用或练习了有错误的代码路径
  - 编译失败本身就是预期的 RED 信号
- 在任何情况下，失败是由预期的业务逻辑错误、未定义行为或缺失实现引起的
- 失败不仅仅由不相关的语法错误、测试配置损坏、缺失的依赖或不相关的回归引起

仅编写但未编译和运行的测试不算作 RED。

在确认此 RED 状态之前，不要编辑生产代码。

如果仓库使用 Git，在此阶段验证后立即创建一个检查点提交。
推荐的提交消息格式：
- `test: add reproducer for <feature or bug>`
- 如果重现器已编译、运行并因预期原因失败，此提交也可作为 RED 验证检查点
- 在继续之前，验证此检查点提交位于当前活跃分支上

### 步骤 4：实现代码
编写最小代码以使测试通过：

```typescript
// 由测试驱动的实现
export async function searchMarkets(query: string) {
  // 此处为实现
}
```

如果仓库使用 Git，现在准备最小修复，但将检查点提交推迟到步骤 5 中 GREEN 验证之后。

### 步骤 5：再次运行测试
```bash
npm test
# 测试现在应通过
```

在修复后重新运行相同的相关测试目标，并确认之前失败的测试现在为 GREEN。

仅在获得有效的 GREEN 结果后才能进行重构。

如果仓库使用 Git，在验证 GREEN 后立即创建一个检查点提交。
推荐的提交消息格式：
- `fix: <feature or bug>`
- 如果相同的相关测试目标已重新执行并通过，修复提交也可作为 GREEN 验证检查点
- 在继续之前，验证此检查点提交位于当前活跃分支上

### 步骤 6：重构
在保持测试通过的同时改进代码质量：
- 消除重复
- 改进命名
- 优化性能
- 提高可读性

如果仓库使用 Git，在重构完成且测试仍为绿色后立即创建一个检查点提交。
推荐的提交消息格式：
- `refactor: clean up after <feature or bug> implementation`
- 在认为 TDD 周期完成之前，验证此检查点提交位于当前活跃分支上

### 步骤 7：验证覆盖率
```bash
npm run test:coverage
# 验证是否达到 80%+ 的覆盖率
```

## 测试模式

### 单元测试模式（Jest/Vitest）
```typescript
import { render, screen, fireEvent } from '@testing-library/react'
import { Button } from './Button'

describe('Button Component', () => {
  it('renders with correct text', () => {
    render(<Button>Click me</Button>)
    expect(screen.getByText('Click me')).toBeInTheDocument()
  })

  it('calls onClick when clicked', () => {
    const handleClick = jest.fn()
    render(<Button onClick={handleClick}>Click</Button>)

    fireEvent.click(screen.getByRole('button'))

    expect(handleClick).toHaveBeenCalledTimes(1)
  })

  it('is disabled when disabled prop is true', () => {
    render(<Button disabled>Click</Button>)
    expect(screen.getByRole('button')).toBeDisabled()
  })
})
```

### API 集成测试模式
```typescript
import { NextRequest } from 'next/server'
import { GET } from './route'

describe('GET /api/markets', () => {
  it('returns markets successfully', async () => {
    const request = new NextRequest('http://localhost/api/markets')
    const response = await GET(request)
    const data = await response.json()

    expect(response.status).toBe(200)
    expect(data.success).toBe(true)
    expect(Array.isArray(data.data)).toBe(true)
  })

  it('validates query parameters', async () => {
    const request = new NextRequest('http://localhost/api/markets?limit=invalid')
    const response = await GET(request)

    expect(response.status).toBe(400)
  })

  it('handles database errors gracefully', async () => {
    // Mock 数据库失败
    const request = new NextRequest('http://localhost/api/markets')
    // 测试错误处理
  })
})
```

### E2E 测试模式（Playwright）
```typescript
import { test, expect } from '@playwright/test'

test('user can search and filter markets', async ({ page }) => {
  // 导航到市场页面
  await page.goto('/')
  await page.click('a[href="/markets"]')

  // 验证页面已加载
  await expect(page.locator('h1')).toContainText('Markets')

  // 搜索市场
  await page.fill('input[placeholder="Search markets"]', 'election')

  // 等待防抖和结果
  await page.waitForTimeout(600)

  // 验证搜索结果已显示
  const results = page.locator('[data-testid="market-card"]')
  await expect(results).toHaveCount(5, { timeout: 5000 })

  // 验证结果包含搜索词
  const firstResult = results.first()
  await expect(firstResult).toContainText('election', { ignoreCase: true })

  // 按状态筛选
  await page.click('button:has-text("Active")')

  // 验证筛选结果
  await expect(results).toHaveCount(3)
})

test('user can create a new market', async ({ page }) => {
  // 先登录
  await page.goto('/creator-dashboard')

  // 填写市场创建表单
  await page.fill('input[name="name"]', 'Test Market')
  await page.fill('textarea[name="description"]', 'Test description')
  await page.fill('input[name="endDate"]', '2025-12-31')

  // 提交表单
  await page.click('button[type="submit"]')

  // 验证成功消息
  await expect(page.locator('text=Market created successfully')).toBeVisible()

  // 验证重定向到市场页面
  await expect(page).toHaveURL(/\/markets\/test-market/)
})
```

## 测试文件组织

```
src/
├── components/
│   ├── Button/
│   │   ├── Button.tsx
│   │   ├── Button.test.tsx          # 单元测试
│   │   └── Button.stories.tsx       # Storybook
│   └── MarketCard/
│       ├── MarketCard.tsx
│       └── MarketCard.test.tsx
├── app/
│   └── api/
│       └── markets/
│           ├── route.ts
│           └── route.test.ts         # 集成测试
└── e2e/
    ├── markets.spec.ts               # E2E 测试
    ├── trading.spec.ts
    └── auth.spec.ts
```

## Mock 外部服务

### Mock Supabase
```typescript
jest.mock('@/lib/supabase', () => ({
  supabase: {
    from: jest.fn(() => ({
      select: jest.fn(() => ({
        eq: jest.fn(() => Promise.resolve({
          data: [{ id: 1, name: 'Test Market' }],
          error: null
        }))
      }))
    }))
  }
}))
```

### Mock Redis
```typescript
jest.mock('@/lib/redis', () => ({
  searchMarketsByVector: jest.fn(() => Promise.resolve([
    { slug: 'test-market', similarity_score: 0.95 }
  ])),
  checkRedisHealth: jest.fn(() => Promise.resolve({ connected: true }))
}))
```

### Mock OpenAI
```typescript
jest.mock('@/lib/openai', () => ({
  generateEmbedding: jest.fn(() => Promise.resolve(
    new Array(1536).fill(0.1) // Mock 1536 维度的嵌入向量
  ))
}))
```

## 测试覆盖率验证

### 运行覆盖率报告
```bash
npm run test:coverage
```

### 覆盖率阈值
```json
{
  "jest": {
    "coverageThresholds": {
      "global": {
        "branches": 80,
        "functions": 80,
        "lines": 80,
        "statements": 80
      }
    }
  }
}
```

## 应避免的常见测试错误

### 错误：测试实现细节
```typescript
// 不要测试内部状态
expect(component.state.count).toBe(5)
```

### 正确：测试用户可见行为
```typescript
// 测试用户看到的内容
expect(screen.getByText('Count: 5')).toBeInTheDocument()
```

### 错误：脆弱的选择器
```typescript
// 容易破坏
await page.click('.css-class-xyz')
```

### 正确：语义化选择器
```typescript
// 对变更具有弹性
await page.click('button:has-text("Submit")')
await page.click('[data-testid="submit-button"]')
```

### 错误：没有测试隔离
```typescript
// 测试相互依赖
test('creates user', () => { /* ... */ })
test('updates same user', () => { /* 依赖前一个测试 */ })
```

### 正确：独立测试
```typescript
// 每个测试设置自己的数据
test('creates user', () => {
  const user = createTestUser()
  // 测试逻辑
})

test('updates user', () => {
  const user = createTestUser()
  // 更新逻辑
})
```

## 持续测试

### 开发期间的 Watch 模式
```bash
npm test -- --watch
# 文件更改时自动运行测试
```

### Pre-Commit 钩子
```bash
# 在每个提交之前运行
npm test && npm run lint
```

### CI/CD 集成
```yaml
# GitHub Actions
- name: Run Tests
  run: npm test -- --coverage
- name: Upload Coverage
  uses: codecov/codecov-action@v3
```

## 最佳实践

1. **先编写测试** — 始终 TDD
2. **每个测试一个断言** — 专注于单一行为
3. **测试名称描述性强** — 解释测试的内容
4. **Arrange-Act-Assert** — 清晰的测试结构
5. **Mock 外部依赖** — 隔离单元测试
6. **测试边界情况** — Null、undefined、空值、大值
7. **测试错误路径** — 不仅仅是快乐路径
8. **保持测试快速** — 每个单元测试 < 50ms
9. **测试后清理** — 无副作用
10. **审查覆盖率报告** — 识别缺口

## 成功指标

- 达到 80%+ 的代码覆盖率
- 所有测试通过（绿色）
- 没有跳过或禁用的测试
- 测试执行速度快（单元测试 < 30s）
- E2E 测试覆盖关键用户流程
- 测试在生产前发现错误

---

**请记住**：测试不是可选项。它们是安全网，使你能够自信地进行重构、快速开发和确保生产可靠性。
