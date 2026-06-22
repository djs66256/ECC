---
name: tdd-workflow
description: 在编写新功能、修复错误或重构代码时使用此技能(skill)。通过单元测试(unit test)、集成测试(integration test)和端到端测试(E2E test)实现 80% 以上的覆盖率(coverage)，推行测试驱动开发(TDD, Test-Driven Development)。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# 测试驱动开发 (TDD, Test-Driven Development) 工作流

本技能(skill)确保所有代码开发遵循测试驱动开发(TDD, Test-Driven Development)原则，并具备全面的测试覆盖(coverage)。

## 何时使用

- 编写新功能或功能特性时
- 修复错误或问题时
- 重构现有代码时
- 添加 API 端点(endpoint)时
- 创建新组件(component)时

## 核心原则

### 1. 测试在代码之前
始终先编写测试(test)，然后实现代码使其通过测试。

### 2. 覆盖率要求
- 最低 80% 覆盖率（单元测试(unit test) + 集成测试(integration test) + 端到端测试(E2E test)）
- 覆盖所有边界情况
- 测试错误场景
- 验证边界条件

### 3. 测试类型

#### 单元测试 (Unit Test)
- 单个函数和辅助工具
- 组件逻辑
- 纯函数(pure function)
- 辅助函数和工具(utility)

#### 集成测试 (Integration Test)
- API 端点
- 数据库操作
- 服务交互
- 外部 API 调用

#### 端到端测试 (E2E Test, Playwright)
- 关键用户流程
- 完整工作流
- 浏览器自动化
- UI 交互

## TDD 工作流步骤

### 步骤 1：编写用户故事 (User Story)
```
[角色(Rol)] 作为，[行动(eylem)] 我想要，以便 [收益(fayda)] 获得

示例：
作为用户，我想要语义搜索(semantic search)市场，
以便即使没有完整关键字也能找到相关市场。
```

### 步骤 2：创建测试场景
为每个用户故事(user story)创建全面的测试场景：

```typescript
describe('Semantik Arama', () => {
  it('sorgu için ilgili marketleri döndürür', async () => {
    // Test implementasyonu
  })

  it('boş sorguyu zarif şekilde işler', async () => {
    // Uç durumu test et
  })

  it('Redis kullanılamazsa substring aramaya geri döner', async () => {
    // Fallback davranışını test et
  })

  it('sonuçları benzerlik skoruna göre sıralar', async () => {
    // Sıralama mantığını test et
  })
})
```

### 步骤 3：运行测试（应失败）
```bash
npm test
# Testler başarısız olmalı - henüz implement etmedik
```

### 步骤 4：实现代码
编写最少量的代码使测试通过：

```typescript
// Testler tarafından yönlendirilen implementasyon
export async function searchMarkets(query: string) {
  // Implementasyon buraya
}
```

### 步骤 5：再次运行测试
```bash
npm test
# Testler artık geçmeli
```

### 步骤 6：重构 (Refactor)
在保持测试通过（绿色）的同时改进代码质量：
- 消除重复
- 改善命名
- 优化性能
- 提高可读性

### 步骤 7：验证覆盖率
```bash
npm run test:coverage
# %80+ kapsam sağlandığını doğrula
```

## 测试模式

### 单元测试模式 (Jest/Vitest)
```typescript
import { render, screen, fireEvent } from '@testing-library/react'
import { Button } from './Button'

describe('Button Bileşeni', () => {
  it('doğru metinle render eder', () => {
    render(<Button>Tıkla</Button>)
    expect(screen.getByText('Tıkla')).toBeInTheDocument()
  })

  it('tıklandığında onClick\'i çağırır', () => {
    const handleClick = jest.fn()
    render(<Button onClick={handleClick}>Tıkla</Button>)

    fireEvent.click(screen.getByRole('button'))

    expect(handleClick).toHaveBeenCalledTimes(1)
  })

  it('disabled prop true olduğunda devre dışı kalır', () => {
    render(<Button disabled>Tıkla</Button>)
    expect(screen.getByRole('button')).toBeDisabled()
  })
})
```

### API 集成测试模式
```typescript
import { NextRequest } from 'next/server'
import { GET } from './route'

describe('GET /api/markets', () => {
  it('marketleri başarıyla döndürür', async () => {
    const request = new NextRequest('http://localhost/api/markets')
    const response = await GET(request)
    const data = await response.json()

    expect(response.status).toBe(200)
    expect(data.success).toBe(true)
    expect(Array.isArray(data.data)).toBe(true)
  })

  it('query parametrelerini validate eder', async () => {
    const request = new NextRequest('http://localhost/api/markets?limit=invalid')
    const response = await GET(request)

    expect(response.status).toBe(400)
  })

  it('veritabanı hatalarını zarif şekilde işler', async () => {
    // Veritabanı başarısızlığını mock'la
    const request = new NextRequest('http://localhost/api/markets')
    // Hata işlemeyi test et
  })
})
```

### 端到端测试模式 (E2E, Playwright)
```typescript
import { test, expect } from '@playwright/test'

test('kullanıcı marketleri arayabilir ve filtreleyebilir', async ({ page }) => {
  // Markets sayfasına git
  await page.goto('/')
  await page.click('a[href="/markets"]')

  // Sayfanın yüklendiğini doğrula
  await expect(page.locator('h1')).toContainText('Markets')

  // Marketleri ara
  await page.fill('input[placeholder="Marketleri ara"]', 'election')

  // Debounce ve sonuçları bekle
  await page.waitForTimeout(600)

  // Arama sonuçlarının gösterildiğini doğrula
  const results = page.locator('[data-testid="market-card"]')
  await expect(results).toHaveCount(5, { timeout: 5000 })

  // Sonuçların arama terimini içerdiğini doğrula
  const firstResult = results.first()
  await expect(firstResult).toContainText('election', { ignoreCase: true })

  // Duruma göre filtrele
  await page.click('button:has-text("Aktif")')

  // Filtrelenmiş sonuçları doğrula
  await expect(results).toHaveCount(3)
})

test('kullanıcı yeni market oluşturabilir', async ({ page }) => {
  // Önce login ol
  await page.goto('/creator-dashboard')

  // Market oluşturma formunu doldur
  await page.fill('input[name="name"]', 'Test Market')
  await page.fill('textarea[name="description"]', 'Test açıklama')
  await page.fill('input[name="endDate"]', '2025-12-31')

  // Formu gönder
  await page.click('button[type="submit"]')

  // Başarı mesajını doğrula
  await expect(page.locator('text=Market başarıyla oluşturuldu')).toBeVisible()

  // Market sayfasına yönlendirmeyi doğrula
  await expect(page).toHaveURL(/\/markets\/test-market/)
})
```

## 测试文件组织

```
src/
├── components/
│   ├── Button/
│   │   ├── Button.tsx
│   │   ├── Button.test.tsx          # Unit testler
│   │   └── Button.stories.tsx       # Storybook
│   └── MarketCard/
│       ├── MarketCard.tsx
│       └── MarketCard.test.tsx
├── app/
│   └── api/
│       └── markets/
│           ├── route.ts
│           └── route.test.ts         # Integration testler
└── e2e/
    ├── markets.spec.ts               # E2E testler
    ├── trading.spec.ts
    └── auth.spec.ts
```

## 模拟外部服务 (Mock)

### Supabase 模拟 (Mock)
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

### Redis 模拟 (Mock)
```typescript
jest.mock('@/lib/redis', () => ({
  searchMarketsByVector: jest.fn(() => Promise.resolve([
    { slug: 'test-market', similarity_score: 0.95 }
  ])),
  checkRedisHealth: jest.fn(() => Promise.resolve({ connected: true }))
}))
```

### OpenAI 模拟 (Mock)
```typescript
jest.mock('@/lib/openai', () => ({
  generateEmbedding: jest.fn(() => Promise.resolve(
    new Array(1536).fill(0.1) // Mock 1536-boyutlu embedding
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
// İç state'i test etme
expect(component.state.count).toBe(5)
```

### 正确：测试用户可见的行为
```typescript
// Kullanıcıların gördüğünü test et
expect(screen.getByText('Sayı: 5')).toBeInTheDocument()
```

### 错误：脆弱的选择器 (Selector)
```typescript
// Kolayca bozulur
await page.click('.css-class-xyz')
```

### 正确：语义化选择器 (Selector)
```typescript
// Değişikliklere karşı dayanıklı
await page.click('button:has-text("Gönder")')
await page.click('[data-testid="submit-button"]')
```

### 错误：测试未隔离
```typescript
// Testler birbirine bağımlı
test('kullanıcı oluşturur', () => { /* ... */ })
test('aynı kullanıcıyı günceller', () => { /* önceki teste bağımlı */ })
```

### 正确：独立测试
```typescript
// Her test kendi verisini hazırlar
test('kullanıcı oluşturur', () => {
  const user = createTestUser()
  // Test mantığı
})

test('kullanıcı günceller', () => {
  const user = createTestUser()
  // Güncelleme mantığı
})
```

## 持续测试

### 开发时使用监视模式 (Watch Mode)
```bash
npm test -- --watch
# Dosya değişikliklerinde testler otomatik çalışır
```

### 预提交钩子 (Pre-Commit Hook)
```bash
# Her commit öncesi çalışır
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

1. **先写测试** - 始终遵循 TDD
2. **每个测试一个断言** - 专注于单一行为
3. **描述性测试名称** - 说明测试的内容
4. **Arrange-Act-Assert** - 清晰的测试结构
5. **模拟外部依赖** - 隔离单元测试
6. **测试边界情况** - Null、未定义(undefined)、空值、大数据
7. **测试错误路径** - 不仅测试正常路径(happy path)
8. **保持测试快速** - 每个单元测试 < 50ms
9. **测试后清理** - 无副作用
10. **审查覆盖率报告** - 发现空白点

## 成功指标

- 实现 80% 以上代码覆盖率
- 所有测试通过（绿色）
- 无跳过或禁用的测试
- 测试执行速度快（单元测试 < 30s）
- 端到端测试覆盖关键用户流程
- 测试在上线(production)前捕获错误

---

**请记住**：测试不是可选项。它们是保障安全重构、快速开发和上线可靠性的安全网。
