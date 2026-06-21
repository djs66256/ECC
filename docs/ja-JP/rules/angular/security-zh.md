---
paths:
  - "**/*.component.ts"
  - "**/*.component.html"
  - "**/*.service.ts"
  - "**/*.interceptor.ts"
translated_from: security.md
translated_at: 2026-06-21
---
# Angular 安全性

> 此文件通过 Angular 特定内容扩展了 [common/security.md](../common/security.md)。

## XSS 防护

Angular 会自动对绑定的值进行消毒。请勿针对用户控制的输入绕过消毒器。

```typescript
// 错误：绕过消毒 — XSS 风险
this.safeHtml = this.sanitizer.bypassSecurityTrustHtml(userInput);

// 正确：在信任前明确进行消毒
this.safeHtml = this.sanitizer.sanitize(SecurityContext.HTML, userInput);
```

- 未经记录和审查的理由，不要使用 `bypassSecurityTrust*` 方法
- 不要对不可信内容使用 `[innerHTML]` — 请使用 `innerText` 或消毒管道
- 不要将 `[href]` 绑定到用户输入 — Angular 并非在所有上下文中都会阻止 `javascript:` URL
- 不要从用户数据构建模板字符串

## HTTP 安全性

请仅使用 `HttpClient` — 除非没有替代方案，否则不要使用原生的 `fetch()` 或 `XHR`。

```typescript
// 错误：绕过拦截器（认证标头、错误处理、日志记录）
const res = await fetch('/api/users');

// 正确
users$ = this.http.get<User[]>('/api/users');
```

- 通过拦截器附加认证令牌 — 不要硬编码到单个服务调用中
- 对 API 响应进行类型化和验证 — 在边界处将外部数据视为 `unknown`
- 不要记录可能包含令牌、PII 或凭据的 HTTP 响应

## 机密管理

```typescript
// 错误：在源代码中硬编码的机密
const apiKey = 'sk-live-xxxx';

// 正确：通过环境注入
import { environment } from '../environments/environment';
const apiKey = environment.apiKey;
```

- 将 `environment.ts` 视作配置形式 — 不要将实际机密存储在受源代码管理的环境文件中
- 通过 CI/CD 注入生产机密（环境变量、机密管理器）

## 路由守卫

所有经过身份验证或受角色限制的路由都需要守卫。不要仅依赖隐藏 UI 元素。

```typescript
{
  path: 'admin',
  canMatch: [authGuard, roleGuard('admin')],
  loadChildren: () => import('./admin/admin.routes'),
}
```

对敏感路由使用 `canMatch` — 这会防止对未认证用户加载路由模块本身。

## SSR 安全性

使用 Angular SSR 时：

- 除非有意公开，否则不要通过 `TransferState` 将服务器端环境变量暴露给客户端
- 在服务器端渲染之前对所有输入进行消毒 — 基于 DOM 的 XSS 也可能在服务器端发生
- 不要在服务器上使用 `window`、`document`、`localStorage` — 通过 `isPlatformBrowser` 进行门控，或通过 `DOCUMENT` 令牌注入

## 内容安全策略

请在服务器端设置 CSP 标头。避免在 `script-src` 中使用 `unsafe-inline`。在使用内联脚本的 SSR 中，请通过 Angular 的 CSP 支持使用 nonce。

## 代理支持

- 对于全面的安全审计，请使用 **security-reviewer** 技能
