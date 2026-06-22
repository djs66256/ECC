---
translated_from: e2e-testing.md
translated_at: 2026-06-22
---

# 端到端 (E2E) 测试

使用端到端测试在真实浏览器中覆盖关键用户旅程。优先使用 Angular 工作区中已配置的框架，例如 Cypress (Cypress) 或 Playwright (Playwright)。

## 运行 E2E 测试

查看 `package.json` 和 `angular.json` 中的项目特定命令。常见模式包括：

```shell
npm run e2e
pnpm e2e
ng e2e
```

当应用需要先构建或启动时，请使用现有的项目脚本，而不是创建并行的测试入口点。

## 测试结构

- 将 E2E 测试规范放在已配置测试框架的目录下，例如 `cypress/e2e/` 或 `e2e/`。
- 将可复用的登录/设置辅助函数放在框架的 support 目录中。
- 保持测试夹具 (fixture) 明确且精简，使每个测试能够说明其所依赖的用户状态。

### Cypress 示例

```typescript
describe('Login flow', () => {
  it('redirects to dashboard on valid credentials', () => {
    cy.visit('/login');
    cy.get('[data-cy=email]').type('user@example.com');
    cy.get('[data-cy=password]').type('password123');
    cy.get('[data-cy=submit]').click();
    cy.url().should('include', '/dashboard');
  });
});
```

### Playwright 示例

```typescript
import {expect, test} from '@playwright/test';

test('redirects to dashboard on valid credentials', async ({page}) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill('user@example.com');
  await page.getByLabel('Password').fill('password123');
  await page.getByRole('button', {name: 'Sign in'}).click();
  await expect(page).toHaveURL(/dashboard/);
});
```

## 最佳实践

- 优先使用无障碍定位器（`getByRole`、`getByLabel`）或稳定的 `data-*` 属性。
- 避免依赖 CSS 类名、DOM 层级或附带文本的选择器。
- 等待特定的 UI 状态、路由或网络响应，而非使用固定延时。
- 保持冒烟测试简短，将完整工作流覆盖留给最有价值的路径。
