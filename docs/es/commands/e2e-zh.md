---
description: 使用 Playwright 创建并运行端到端测试。生成测试流程、执行测试、捕获截图/视频/追踪信息并上传工件。
translated_from: e2e.md
translated_at: 2026-06-21
---

# E2E 命令

本命令调用 **e2e-runner** agent，使用 Playwright 创建、维护和执行端到端测试。

## 本命令的功能

1. **创建测试流程** — 为用户流程生成 Playwright 测试
2. **执行 E2E 测试** — 在多个浏览器中运行测试
3. **捕获工件** — 失败时的截图、视频和追踪信息
4. **上传结果** — HTML 报告和 JUnit XML
5. **识别不稳定测试** — 隔离非确定性测试

## 何时使用

在以下情况下使用 `/e2e` 命令：
- 测试关键用户流程（登录、交易、支付）
- 验证多步骤流程是否端到端正常工作
- 测试 UI 交互和导航
- 验证前后端集成
- 准备生产环境部署

## 工作原理

e2e-runner agent：

1. **分析用户流程**并识别测试场景
2. **使用 Page Object Model 模式生成 Playwright 测试**
3. **执行测试**（Chrome、Firefox、Safari）
4. **捕获失败信息**，包含截图、视频和追踪记录
5. **生成报告**，包含结果和工件
6. **识别不稳定测试**并建议修复方案

## 使用示例

```
用户：/e2e 测试市场搜索和查看流程

Agent (e2e-runner)：
# 创建 E2E 测试：市场搜索与查看流程

## 已识别的测试场景

**用户流程：** 搜索市场 → 查看结果 → 点击市场 → 查看详情

**测试覆盖范围：**
1. 进入市场页面
2. 执行语义搜索
3. 验证搜索结果
4. 点击第一个结果
5. 验证市场详情页面加载
6. 验证图表渲染

## 生成的测试代码

```typescript
// tests/e2e/markets/search-and-view.spec.ts
import { test, expect } from '@playwright/test'
import { MarketsPage } from '../../pages/MarketsPage'
import { MarketDetailsPage } from '../../pages/MarketDetailsPage'

test.describe('Market Search and View Flow', () => {
  test('用户可以搜索市场并查看详情', async ({ page }) => {
    // 1. 进入市场页面
    const marketsPage = new MarketsPage(page)
    await marketsPage.goto()

    // 验证页面已加载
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

    // 截取搜索结果截图
    await page.screenshot({ path: 'artifacts/search-results.png' })

    // 4. 点击第一个结果
    const firstMarketTitle = await marketCards.first().textContent()
    await marketCards.first().click()

    // 5. 验证市场详情页面加载
    await expect(page).toHaveURL(/\/markets\/[a-z0-9-]+/)

    const detailsPage = new MarketDetailsPage(page)
    await expect(detailsPage.marketName).toBeVisible()
    await expect(detailsPage.marketDescription).toBeVisible()

    // 6. 验证图表渲染
    await expect(detailsPage.priceChart).toBeVisible()

    // 验证市场名称匹配
    const detailsTitle = await detailsPage.marketName.textContent()
    expect(detailsTitle?.toLowerCase()).toContain(
      firstMarketTitle?.toLowerCase().substring(0, 20) || ''
    )

    // 截取市场详情截图
    await page.screenshot({ path: 'artifacts/market-details.png' })
  })

  test('搜索无结果时应显示空状态', async ({ page }) => {
    const marketsPage = new MarketsPage(page)
    await marketsPage.goto()

    // 搜索一个不存在的市场
    await marketsPage.searchMarkets('xyznonexistentmarket123456')

    // 验证空状态
    await expect(page.locator('[data-testid="no-results"]')).toBeVisible()
    await expect(page.locator('[data-testid="no-results"]')).toContainText(
      /no.*results|no.*markets/i
    )

    const marketCount = await marketsPage.marketCards.count()
    expect(marketCount).toBe(0)
  })

  test('可以清除搜索并重新查看所有市场', async ({ page }) => {
    const marketsPage = new MarketsPage(page)
    await marketsPage.goto()

    // 初始市场数量
    const initialCount = await marketsPage.marketCards.count()

    // 执行搜索
    await marketsPage.searchMarkets('trump')
    await page.waitForLoadState('networkidle')

    // 验证筛选后的结果
    const filteredCount = await marketsPage.marketCards.count()
    expect(filteredCount).toBeLessThan(initialCount)

    // 清除搜索
    await marketsPage.searchInput.clear()
    await page.waitForLoadState('networkidle')

    // 验证所有市场重新显示
    const finalCount = await marketsPage.marketCards.count()
    expect(finalCount).toBe(initialCount)
  })
})
```

## 执行测试

```bash
# 运行生成的测试
npx playwright test tests/e2e/markets/search-and-view.spec.ts

使用 3 个工作进程运行 3 个测试

  ✓  [chromium] › search-and-view.spec.ts:5:3 › 用户可以搜索市场并查看详情 (4.2s)
  ✓  [chromium] › search-and-view.spec.ts:52:3 › 搜索无结果显示空状态 (1.8s)
  ✓  [chromium] › search-and-view.spec.ts:67:3 › 可以清除搜索并查看所有市场 (2.9s)

  3 passed (9.1s)

生成的工件：
- artifacts/search-results.png
- artifacts/market-details.png
- playwright-report/index.html
```

## 测试报告

```
╔══════════════════════════════════════════════════════════════╗
║                      E2E 测试结果                            ║
╠══════════════════════════════════════════════════════════════╣
║ 状态：     通过：所有测试均通过                               ║
║ 总计：     3 个测试                                          ║
║ 通过：     3 (100%)                                          ║
║ 失败：     0                                                 ║
║ 不稳定：   0                                                 ║
║ 耗时：     9.1s                                              ║
╚══════════════════════════════════════════════════════════════╝

工件：
 截图：         2 个文件
 视频：         0 个文件（仅在失败时生成）
 追踪信息：     0 个文件（仅在失败时生成）
 HTML 报告：    playwright-report/index.html

查看报告：npx playwright show-report
```

通过：E2E 测试套件已准备好用于 CI/CD 集成！

## 测试工件

运行测试时，会捕获以下工件：

**所有测试：**
- 包含时间线和结果的 HTML 报告
- 用于 CI 集成的 JUnit XML

**仅在失败时：**
- 失败状态的截图
- 测试过程的视频录制
- 用于调试的追踪文件（可逐步回放）
- 网络日志
- 控制台日志

## 查看工件

```bash
# 在浏览器中查看 HTML 报告
npx playwright show-report

# 查看特定的追踪文件
npx playwright show-trace artifacts/trace-abc123.zip

# 截图保存在 artifacts/ 目录中
open artifacts/search-results.png
```

## 不稳定测试检测

如果测试间歇性失败：

```
警告：检测到不稳定测试：tests/e2e/markets/trade.spec.ts

该测试在 10 次运行中通过了 7 次（70% 成功率）

最常见的失败原因：
"等待元素 '[data-testid="confirm-btn"]' 超时"

建议的修复方案：
1. 添加显式等待：await page.waitForSelector('[data-testid="confirm-btn"]')
2. 增加超时时间：{ timeout: 10000 }
3. 检查组件的竞态条件
4. 验证元素是否被动画遮挡

隔离建议：在修复前标记为 test.fixme()
```

## 浏览器配置

默认情况下，测试在多个浏览器中执行：
- PASS：Chromium（桌面版 Chrome）
- PASS：Firefox（桌面版）
- PASS：WebKit（桌面版 Safari）
- PASS：Mobile Chrome（可选）

配置 `playwright.config.ts` 以调整浏览器设置。

## CI/CD 集成

添加到你的 CI pipeline：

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

**应该做：**
- 使用 Page Object Model 提高可维护性
- 使用 data-testid 属性作为选择器
- 等待 API 响应，而非武断设定超时
- 端到端测试关键用户流程
- 在合并到主分支前运行测试
- 测试失败时检查工件

**不应该做：**
- 不要使用脆弱的选择器（CSS 类名可能会变）
- 不要测试实现细节
- 不要在生产环境运行测试
- 不要忽视不稳定测试
- 不要忽略失败时的工件检查
- 不要用 E2E 测试所有边界情况（请使用单元测试）

## 快速命令

```bash
# 运行所有 E2E 测试
npx playwright test

# 运行特定的测试文件
npx playwright test tests/e2e/markets/search.spec.ts

# 以 headed 模式运行（查看浏览器）
npx playwright test --headed

# 调试测试
npx playwright test --debug

# 生成测试代码
npx playwright codegen http://localhost:3000

# 查看报告
npx playwright show-report
```

## 相关 Agent

本命令调用由 ECC 提供的 `e2e-runner` agent。

手动安装时，源文件位于：
`agents/e2e-runner.md`

## 与其他命令的集成

- 使用 `/plan` 识别需要测试的关键流程
- 使用 `/tdd` 进行单元测试（更快、更详细）
- 使用 `/e2e` 进行集成测试和用户流程测试
- 使用 `/code-review` 验证测试质量
