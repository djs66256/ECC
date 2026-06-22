---
paths:
  - "**/*.component.ts"
  - "**/*.component.html"
  - "**/*.service.ts"
  - "**/*.interceptor.ts"
translated_from: security.md
translated_at: 2026-06-22
---

# Angular 安全

> 本文档是对 [common/security.md](../common/security.md) 的 Angular 特定内容扩展。

## XSS 预防

Angular 会自动对绑定的值进行消毒（sanitize）。切勿绕过用户可控输入的消毒器。

```typescript
// 错误：绕过消毒 — XSS 风险
this.safeHtml = this.sanitizer.bypassSecurityTrustHtml(userInput);

// 正确：在信任前显式消毒
this.safeHtml = this.sanitizer.sanitize(SecurityContext.HTML, userInput);
```

- 绝不使用 `bypassSecurityTrust*` 方法，除非有记录在案且经过审查的理由
- 避免对不可信内容使用 `[innerHTML]` — 请使用 `innerText` 或消毒管道（sanitizing pipe）
- 绝不将 `[href]` 绑定到用户输入 — Angular 并非在所有上下文中都能阻止 `javascript:` URL
- 绝不从用户数据构造模板字符串

## HTTP 安全

请专门使用 `HttpClient` — 除非别无选择，否则绝不使用原生的 `fetch()` 或 `XHR`。

```typescript
// 错误：绕过拦截器（认证头、错误处理、日志记录）
const res = await fetch('/api/users');

// 正确
users$ = this.http.get<User[]>('/api/users');
```

- 通过拦截器（interceptors）附加认证令牌 — 切勿在单个服务调用中硬编码
- 对 API 响应进行类型定义和验证 — 在边界处将外部数据视为 `unknown`
- 切勿记录可能包含令牌、个人可识别信息（PII）或凭据的 HTTP 响应

## 机密管理

```typescript
// 错误：源码中硬编码的密钥
const apiKey = 'sk-live-xxxx';

// 正确：通过环境注入
import { environment } from '../environments/environment';
const apiKey = environment.apiKey;
```

- 将 `environment.ts` 视为配置模板 — 切勿在源码控制的环境文件中存储真实机密
- 通过 CI/CD（环境变量、机密管理器）注入生产环境机密

## 路由守卫

每个经过身份验证或角色限制的路由都必须有守卫。仅靠隐藏 UI 元素是不够的。

```typescript
{
  path: 'admin',
  canMatch: [authGuard, roleGuard('admin')],
  loadChildren: () => import('./admin/admin.routes'),
}
```

对于敏感路由请使用 `canMatch` — 它能防止未经授权的用户加载路由模块。

## SSR 安全

使用 Angular SSR 时：

- 切勿通过 `TransferState` 向客户端暴露服务端环境变量，除非它们是有意公开的
- 在服务端渲染之前对所有输入进行消毒 — 基于 DOM 的 XSS 也可能在服务端发生
- 避免在服务端使用 `window`、`document`、`localStorage` — 使用 `isPlatformBrowser` 进行门控，或通过 `DOCUMENT` 令牌注入

## 内容安全策略

在服务端配置 CSP 头。避免在 `script-src` 中使用 `unsafe-inline`。在使用 SSR 内联脚本时，请通过 Angular 的 CSP 支持使用 nonces。

## Agent 支持

- 使用 **security-reviewer** 技能进行全面的安全审计
