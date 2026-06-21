---
description: 使用 Playwright 创建并运行 E2E 测试。创建测试旅程，执行测试，捕获截图/视频/追踪（Trace），并上传产物（Artifact）。
translated_from: e2e.md
translated_at: 2026-06-21
---

# E2E 命令

此命令调用 **e2e-runner** 代理，使用 Playwright 创建、维护和运行 E2E 测试。

## 此命令的功能

1. **创建测试旅程** - 针对用户流程生成 Playwright 测试
2. **运行 E2E 测试** - 在多个浏览器中执行测试
3. **捕获产物（Artifact）** - 失败时捕获截图、视频和追踪（Trace）
4. **上传结果** - HTML 报告和 JUnit XML
5. **识别不稳定测试（Flaky Test）** - 隔离不稳定测试

## 使用时机

应在以下情况使用 `/e2e`：
- 核心用户旅程测试（登录、交易、支付）
- 验证多步骤流程在 E2E 中是否正常
- UI 交互和导航测试
- 验证前后端集成
- 生产部署准备

## 工作原理

e2e-runner 代理执行以下操作：

1. **分析用户流程**并识别测试场景
2. 使用 Page Object Model（页面对象模型）模式**创建 Playwright 测试**
3. 在多个浏览器（Chrome、Firefox、Safari）中**执行测试**
4. 通过截图、视频和追踪**捕获失败信息**
5. 生成包含结果和产物的**报告**
6. **识别不稳定测试**并提供修复建议

## 使用示例

````
User: /e2e 市场搜索与查看流程测试

Agent (e2e-runner):
# E2E 测试创建：市场搜索与查看流程

## 识别的测试场景

**用户旅程:** 市场搜索 → 查看结果 → 点击市场 → 查看详情

**测试范围:**
1. 导航至市场页面
2. 执行语义搜索
3. 验证搜索结果
4. 点击第一个结果
5. 确认市场详情页面加载
6. 确认图表渲染

## 生成的测试代码

```typescript
// tests/e2e/markets/search-and-view.spec.ts
import { test, expect } from '@playwright/test'
import { MarketsPage } from '../../pages/MarketsPage'
import { MarketDetailsPage } from '../../pages/MarketDetailsPage'

test.describe('Market Search and View Flow', () => {
  test('user can search markets and view details', async ({ page }) => {
    // 1. 导航至市场页面
    const marketsPage = new MarketsPage(page)
    await marketsPage.goto()

    // 确认页面加载
    await expect(page).toHaveTitle(/Markets/)
    await expect(page.locator('h1')).toContainText('Markets')

    // 2. 执行语义搜索
    await marketsPage.searchMarkets('election')

    // 等待 API 响应
    await page.waitForResponse(resp =>
      resp.url().includes('/api/markets/search') && resp.status() === 200
    )

    // 3. 验证搜索结果
    const marketCards = marketsPage.marketCards
    await expect(marketCards.first()).toBeVisible()
    const resultCount = await marketCards.count()
    expect(resultCount).toBeGreaterThan(0)

    // 截图搜索结果
    await page.screenshot({ path: 'artifacts/search-results.png' })

    // 4. 点击第一个结果
    const firstMarketTitle = await marketCards.first().textContent()
    await marketCards.first().click()

    // 5. 确认市场详情页面加载
    await expect(page).toHaveURL(/\/markets\/[a-z0-9-]+/)

    const detailsPage = new MarketDetailsPage(page)
    await expect(detailsPage.marketName).toBeVisible()
    await expect(detailsPage.marketDescription).toBeVisible()

    // 6. 确认图表渲染
    await expect(detailsPage.priceChart).toBeVisible()

    // 确认市场名称匹配
    const detailsTitle = await detailsPage.marketName.textContent()
    expect(detailsTitle?.toLowerCase()).toContain(
      firstMarketTitle?.toLowerCase().substring(0, 20) || ''
    )

    // 截图市场详情
    await page.screenshot({ path: 'artifacts/market-details.png' })
  })

  test('search with no results shows empty state', async ({ page }) => {
    const marketsPage = new MarketsPage(page)
    await marketsPage.goto()

    // 搜索不存在的市场
    await marketsPage.searchMarkets('xyznonexistentmarket123456')

    // 确认空状态
    await expect(page.locator('[data-testid="no-results"]')).toBeVisible()
    await expect(page.locator('[data-testid="no-results"]')).toContainText(
      /no.*results|no.*markets/i
    )

    const marketCount = await marketsPage.marketCards.count()
    expect(marketCount).toBe(0)
  })

  test('can clear search and see all markets again', async ({ page }) => {
    const marketsPage = new MarketsPage(page)
    await marketsPage.goto()

    // 初始市场数量
    const initialCount = await marketsPage.marketCards.count()

    // 执行搜索
    await marketsPage.searchMarkets('trump')
    await page.waitForLoadState('networkidle')

    // 确认过滤结果
    const filteredCount = await marketsPage.marketCards.count()
    expect(filteredCount).toBeLessThan(initialCount)

    // 清除搜索
    await marketsPage.searchInput.clear()
    await page.waitForLoadState('networkidle')

    // 确认所有市场再次显示
    const finalCount = await marketsPage.marketCards.count()
    expect(finalCount).toBe(initialCount)
  })
})
```

## 测试执行

```bash
# 运行生成的测试
npx playwright test tests/e2e/markets/search-and-view.spec.ts

Running 3 tests using 3 workers

  ✓  [chromium] › search-and-view.spec.ts:5:3 › user can search markets and view details (4.2s)
  ✓  [chromium] › search-and-view.spec.ts:52:3 › search with no results shows empty state (1.8s)
  ✓  [chromium] › search-and-view.spec.ts:67:3 › can clear search and see all markets again (2.9s)

  3 passed (9.1s)

生成的产物（Artifact）:
- artifacts/search-results.png
- artifacts/market-details.png
- playwright-report/index.html
```

## 测试报告

```
╔══════════════════════════════════════════════════════════════╗
║                    E2E 测试结果                              ║
╠══════════════════════════════════════════════════════════════╣
║ 状态:       PASS: 所有测试通过                                 ║
║ 总数:       3 个测试                                         ║
║ 通过:       3 (100%)                                         ║
║ 失败:       0                                                ║
║ 不稳定:     0                                                ║
║ 耗时:       9.1s                                             ║
╚══════════════════════════════════════════════════════════════╝

产物（Artifact）:
 截图:     2 个文件
 视频:     0 个文件（仅失败时）
 追踪:     0 个文件（仅失败时）
 HTML 报告: playwright-report/index.html

查看报告: npx playwright show-report
```

PASS: 已准备好集成 CI/CD 的 E2E 测试套件！
````

## 测试产物

测试执行时会捕获以下产物（Artifact）：

**所有测试:**
- 包含时间线和结果的 HTML 报告
- 用于 CI 集成的 JUnit XML

**仅在失败时:**
- 失败状态的截图
- 测试过程的视频录制
- 用于调试的追踪文件（Trace File）（可逐步回放）
- 网络日志
- 控制台日志

## 查看产物

```bash
# 在浏览器中查看 HTML 报告
npx playwright show-report

# 查看特定追踪文件
npx playwright show-trace artifacts/trace-abc123.zip

# 截图保存在 artifacts/ 目录中
open artifacts/search-results.png
```

## 不稳定测试检测

如果测试间歇性失败：

```
WARNING:  检测到不稳定测试（Flaky Test）: tests/e2e/markets/trade.spec.ts

测试在 10 次中通过 7 次（70% 通过率）

常见失败原因:
"等待元素 '[data-testid="confirm-btn"]' 超时"

建议修复方案:
1. 添加显式等待: await page.waitForSelector('[data-testid="confirm-btn"]')
2. 增加超时时间: { timeout: 10000 }
3. 检查组件的竞态条件（Race Condition）
4. 确认元素未被动画隐藏

隔离建议: 在修复前标记为 test.fixme()
```

## 浏览器配置

默认情况下，测试在多个浏览器中运行：
- Chromium（桌面版 Chrome）
- Firefox（桌面版）
- WebKit（桌面版 Safari）
- Mobile Chrome（可选）

可在 `playwright.config.ts` 中调整浏览器配置。

## CI/CD 集成

添加到 CI 流水线：

```yaml
# .github/workflows/e2e.yml
- name: Install Playwright
  run: npx playwright install --with-deps

- name: Run E2E tests
  run: npx playwright test

- name: Upload artifacts
  if: always()
  uses: actions/upload-artifact@v3
  with:
    name: playwright-report
    path: playwright-report/
```

## 最佳实践

**应做事项:**
- 使用 Page Object Model（页面对象模型）提高可维护性
- 使用 data-testid 属性作为选择器
- 等待 API 响应而非使用固定超时
- 使用 E2E 测试核心用户旅程
- 在合并到 main 分支前运行测试
- 测试失败时审查产物

**不应做事项:**
- 使用脆弱的选择器（CSS 类名可能会变）
- 测试实现细节
- 针对生产环境运行测试
- 忽略不稳定测试
- 失败时跳过产物审查
- 用 E2E 测试所有边缘情况（应使用单元测试）

## 与其他命令的配合

- 使用 `/plan` 识别需要测试的核心旅程
- 使用 `/tdd` 编写单元测试（更快、更细粒度）
- 使用 `/e2e` 进行集成和用户旅程测试
- 使用 `/code-review` 验证测试质量

## 相关代理

此命令调用 `e2e-runner` 代理：
`~/.claude/agents/e2e-runner.md`

## 快速命令

```bash
# 运行所有 E2E 测试
npx playwright test

# 运行特定测试文件
npx playwright test tests/e2e/markets/search.spec.ts

# 以 headed 模式运行（显示浏览器）
npx playwright test --headed

# 调试测试
npx playwright test --debug

# 生成测试代码
npx playwright codegen http://localhost:3000

# 查看报告
npx playwright show-report
```
