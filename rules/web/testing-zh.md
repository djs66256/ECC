> 本文件扩展了 [common/testing.md](../common/testing.md)，补充了 Web 特定的测试内容。

# Web 测试规则

## 优先级顺序

### 1. 视觉回归 (Visual Regression)

- 在关键断点处截图：320、768、1024、1440
- 测试英雄区域、滚动叙事 (scrollytelling) 区域以及有意义的状态
- 对于视觉密集的任务使用 Playwright 截图
- 如果存在两种主题，则两者都测试

### 2. 可访问性 (Accessibility)

- 运行自动化可访问性检查
- 测试键盘导航
- 验证减弱动效 (reduced-motion) 行为
- 验证色彩对比度

### 3. 性能 (Performance)

- 对有意义的页面运行 Lighthouse 或同类工具
- 按照 [performance.md](performance.md) 保持 CWV (Core Web Vitals) 目标

### 4. 跨浏览器 (Cross-Browser)

- 最低要求：Chrome、Firefox、Safari
- 测试滚动、动效和回退行为

### 5. 响应式 (Responsive)

- 测试 320、375、768、1024、1440、1920
- 验证无溢出
- 验证触控交互

## E2E 形态

```ts
import { test, expect } from '@playwright/test';

test('landing hero loads', async ({ page }) => {
  await page.goto('/');
  await expect(page.locator('h1')).toBeVisible();
});
```

- 避免基于超时的脆性断言
- 优先使用确定性等待

## 单元测试 (Unit Tests)

- 测试工具函数、数据转换和自定义钩子 (hooks)
- 对于高度视觉化的组件，视觉回归通常比脆性的标记断言能提供更多信息
- 视觉回归补充覆盖目标，但不替代覆盖目标
