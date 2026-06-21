> 此文件使用 Web 特有的测试内容扩展自 [common/testing.md](../common/testing.md)。

# Web 测试规则

## 优先级

### 1. 视觉回归测试

- 在主要断点处截取屏幕截图：320、768、1024、1440
- 测试英雄区域、滚动叙述区域以及有意义的视觉状态
- 对视觉密集型工作使用 Playwright 屏幕截图
- 如果存在两种主题，则对两者都进行测试

### 2. 可访问性

- 执行自动可访问性检查
- 测试键盘导航
- 验证动画减弱行为
- 验证色彩对比度

### 3. 性能

- 对有意义的页面运行 Lighthouse 或等效工具
- 维持 [performance.md](performance.md) 中的 CWV 目标

### 4. 跨浏览器

- 最低要求：Chrome、Firefox、Safari
- 测试滚动、动画和降级行为

### 5. 响应式

- 在 320、375、768、1024、1440、1920 下进行测试
- 验证不存在溢出问题
- 验证触摸交互

## E2E 格式

```ts
import { test, expect } from '@playwright/test';

test('landing hero loads', async ({ page }) => {
  await page.goto('/');
  await expect(page.locator('h1')).toBeVisible();
});
```

- 避免不稳定的超时型断言
- 优先使用确定性等待

## 单元测试

- 测试工具函数、数据转换和自定义 Hook
- 在高度视觉化的组件中，视觉回归通常比脆弱的标记断言提供更强的信号
- 视觉回归是对覆盖率目标的补充，而非替代
