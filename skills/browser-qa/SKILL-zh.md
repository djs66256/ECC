---
name: browser-qa
description: 使用此技能在部署功能后，通过浏览器自动化进行视觉测试（Visual Testing）和 UI 交互验证（UI Interaction Verification）。
metadata:
  origin: ECC
translated_from: browser-qa/SKILL.md
translated_at: 2026-06-22
---

# Browser QA — 自动化视觉测试与交互验证

## 何时使用

- 将功能部署到 staging/preview 环境后
- 需要验证跨页面的 UI 行为时
- 发布前——确认布局、表单、交互确实正常工作
- 审查涉及前端代码的 PR 时
- 可访问性审计（Accessibility Audit）和响应式测试（Responsive Testing）

## 工作原理

使用浏览器自动化 MCP（claude-in-chrome、Playwright 或 Puppeteer）像真实用户一样与在线页面交互。

### 安全第一——影响范围（blast radius）（默认只读）

Browser QA 会驱动真实的身份验证和用户旅程，因此应明确处理影响范围。
默认设为**只读**：绝不对生产环境 URL 运行**变更性**旅程（结账、支付、删除、批量更新）——需要显式的选择加入（opt-in）**以及** staging/preview URL。使用模拟的**测试凭证**，绝不使用真实的生产环境登录信息，并在保存任何截图前**脱敏**处理凭证/令牌/PII。

### 阶段一：冒烟测试（Smoke Test）
```
1. Navigate to target URL
2. Check for console errors (filter noise: analytics, third-party)
3. Verify no 4xx/5xx in network requests
4. Screenshot above-the-fold on desktop + mobile viewport
5. Check Core Web Vitals: LCP < 2.5s, CLS < 0.1, INP < 200ms
   (INP replaced FID in March 2024; thresholds per web.dev)
```

### 阶段二：交互测试（Interaction Test）
```
1. Click every nav link — verify no dead links
2. Submit forms with valid data — verify success state
3. Submit forms with invalid data — verify error state
4. Test auth flow: login → protected page → logout (test creds only, never prod)
5. Test critical user journeys (checkout, onboarding, search)
   — read-only by default; only exercise mutating journeys against staging
     with explicit opt-in (see "Safety first" above)
```

### 阶段三：视觉回归测试（Visual Regression）
```
1. Screenshot key pages at 3 breakpoints (375px, 768px, 1440px)
2. Compare against committed baseline screenshots
   — no baseline ⇒ report INCONCLUSIVE, never a silent PASS
3. Flag layout shifts > 5px, missing elements, overflow
4. Check dark mode if applicable
```

### 阶段四：可访问性测试（Accessibility）
```
1. Run axe-core or equivalent on each page
2. Flag WCAG 2.2 AA violations (contrast, labels, focus order)
3. Verify keyboard navigation works end-to-end
4. Check screen reader landmarks
```

> 注意：axe-core 自动覆盖了大约 30–40% 的 WCAG。运行通过是**必要条件，而非充分条件**——键盘导航（keyboard navigation）、焦点顺序（focus order）和屏幕阅读器（screen reader）检查仍需手动完成。不要仅凭自动化通过就报告"可访问性达标"。

## 输出格式

```markdown
## QA Report — [URL] — [timestamp]

### Smoke Test
- Console errors: 0 critical, 2 warnings (analytics noise)
- Network: all 200/304, no failures
- Core Web Vitals: LCP 1.2s ✓, CLS 0.02 ✓, INP 89ms ✓

### Interactions
- [✓] Nav links: 12/12 working
- [✗] Contact form: missing error state for invalid email
- [✓] Auth flow: login/logout working

### Visual
- [✗] Hero section overflows on 375px viewport
- [✓] Dark mode: all pages consistent

### Accessibility
- 2 AA violations: missing alt text on hero image, low contrast on footer links

### Verdict: SHIP WITH FIXES (2 issues, 0 blockers)
# verdict ∈ SHIP / SHIP WITH FIXES / DO NOT SHIP; use INCONCLUSIVE if no visual baseline
```

## 集成

可与任何浏览器 MCP 配合使用：
- `mChild__claude-in-chrome__*` 工具（推荐——使用你实际的 Chrome 浏览器）
- 通过 `mcp__browserbase__*` 使用 Playwright
- 直接编写 Puppeteer 脚本

与 `/canary-watch` 配合使用可实现部署后监控。
