---
name: tdd-workflow
description: 在创建新功能、修复 Bug、重构代码时使用此技能。强制测试驱动开发，覆盖单元测试、集成测试和 E2E 测试，覆盖率要求 80% 以上。
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 测试驱动开发工作流 (TDD Workflow)

此技能确保所有代码开发遵循 TDD 原则，并具备全面的测试覆盖率。

## 何时启用

- 创建新功能或特性
- 修复 Bug 或问题
- 重构现有代码
- 添加 API 端点
- 创建新组件

## 核心原则

### 1. 测试先于代码
始终先编写测试，然后实现通过测试的代码。

### 2. 覆盖率要求
- 最低 80% 覆盖率（单元测试 + 集成测试 + E2E 测试）
- 覆盖所有边界情况 (edge cases)
- 测试错误场景
- 验证边界条件

### 3. 测试类型

#### 单元测试 (Unit Test)
- 独立函数和工具方法
- 组件逻辑
- 纯函数
- 辅助方法与工具函数

#### 集成测试 (Integration Test)
- API 端点
- 数据库操作
- 服务间交互
- 外部 API 调用

#### E2E 测试 (Playwright)
- 关键用户流程
- 完整工作流
- 浏览器自动化
- UI 交互

## TDD 工作流步骤

### 步骤 1：编写用户旅程 (User Journey)
```
作为[角色]，我希望[执行操作]，以便[获得收益]

示例：
作为用户，我希望语义搜索市场，
以便在不确定准确关键词的情况下也能找到相关市场。
```

### 步骤 2：生成测试用例
针对每个用户旅程，创建全面的测试用例：

```typescript
describe('Semantic Search', () => {
  it('returns relevant markets for query', async () => {
    // 测试实现
  })

  it('handles empty query gracefully', async () => {
    // 边界情况测试
  })

  it('falls back to substring search when Redis unavailable', async () => {
    // 回退行为测试
  })

  it('sorts results by similarity score', async () => {
    // 排序逻辑测试
  })
})
```

### 步骤 3：运行测试（预期失败）
```bash
npm test
# 测试应该失败——尚未实现代码
```

### 步骤 4：实现代码
编写能够通过测试的最简代码：

```typescript
// 由测试驱动的实现
export async function searchMarkets(query: string) {
  // 实现代码
}
```

### 步骤 5：重新运行测试
```bash
npm test
# 测试现在应该通过
```

### 步骤 6：重构
保持测试通过的同时提升代码质量：
- 消除重复
- 改进命名
- 优化性能
- 提升可读性

### 步骤 7：验证覆盖率
```bash
npm run test:coverage
# 确认已达到 80% 以上的覆盖率
```

## 测试模式

### 单元测试模式 (Jest/Vitest)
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
    // 模拟数据库故障 (mock database failure)
    const request = new NextRequest('http://localhost/api/markets')
    // 错误处理测试
  })
})
```

### E2E 测试模式 (Playwright)
```typescript
import { test, expect } from '@playwright/test'

test('user can search and filter markets', async ({ page }) => {
  // 导航到市场页面
  await page.goto('/')
  await page.click('a[href="/markets"]')

  // 确认页面已加载
  await expect(page.locator('h1')).toContainText('Markets')

  // 搜索市场
  await page.fill('input[placeholder="Search markets"]', 'election')

  // 等待防抖 (debounce) 和结果
  await page.waitForTimeout(600)

  // 确认搜索结果已显示
  const results = page.locator('[data-testid="market-card"]')
  await expect(results).toHaveCount(5, { timeout: 5000 })

  // 确认结果包含搜索词
  const firstResult = results.first()
  await expect(firstResult).toContainText('election', { ignoreCase: true })

  // 按状态筛选
  await page.click('button:has-text("Active")')

  // 确认筛选后的结果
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

  // 确认成功消息
  await expect(page.locator('text=Market created successfully')).toBeVisible()

  // 确认已重定向到市场页面
  await expect(page).toHaveURL(/\/markets\/test-market/)
})
```

## 测试文件结构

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

## 外部服务模拟 (Mock)

### Supabase 模拟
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

### Redis 模拟
```typescript
jest.mock('@/lib/redis', () => ({
  searchMarketsByVector: jest.fn(() => Promise.resolve([
    { slug: 'test-market', similarity_score: 0.95 }
  ])),
  checkRedisHealth: jest.fn(() => Promise.resolve({ connected: true }))
}))
```

### OpenAI 模拟
```typescript
jest.mock('@/lib/openai', () => ({
  generateEmbedding: jest.fn(() => Promise.resolve(
    new Array(1536).fill(0.1) // 模拟 1536 维嵌入向量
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
// 测试用户能看到的输出
expect(screen.getByText('Count: 5')).toBeInTheDocument()
```

### 错误：脆弱的选择器 (selector)
```typescript
// 容易因样式变更而失效
await page.click('.css-class-xyz')
```

### 正确：语义化的选择器
```typescript
// 对变更更具鲁棒性
await page.click('button:has-text("Submit")')
await page.click('[data-testid="submit-button"]')
```

### 错误：测试之间存在依赖
```typescript
// 测试相互依赖
test('creates user', () => { /* ... */ })
test('updates same user', () => { /* 依赖前一个测试 */ })
```

### 正确：独立的测试
```typescript
// 每个测试独立设置数据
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

### 开发中的监视模式 (Watch Mode)
```bash
npm test -- --watch
# 文件变更时自动运行测试
```

### 预提交钩子 (Pre-commit Hook)
```bash
# 每次提交前执行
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

1. **测试先写** — 始终遵循 TDD
2. **每条测试一个断言** — 聚焦单一行为
3. **描述性的测试名称** — 说明测试内容
4. **Arrange-Act-Assert** — 清晰的测试结构
5. **模拟外部依赖** — 隔离单元测试
6. **测试边界情况** — null、undefined、空值、大数值
7. **测试错误路径** — 不只是快乐路径 (happy path)
8. **保持测试快速** — 每条单元测试低于 50ms
9. **测试后清理** — 不留副作用
10. **审查覆盖率报告** — 发现覆盖缺口

## 成功指标

- 达到 80% 以上的代码覆盖率
- 所有测试通过（全绿）
- 无跳过或禁用的测试
- 测试执行快速（单元测试在 30 秒内完成）
- E2E 测试覆盖关键用户流程
- 测试在上线前发现 Bug

---

**请记住**：测试不是可选项。测试是安全网，使你能自信地重构、快速地开发、并保障生产环境的可靠性。
