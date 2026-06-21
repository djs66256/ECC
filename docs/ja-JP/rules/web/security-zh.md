> 本文档在 [common/security.md](../common/security.md) 的基础上扩展了 Web 特有的安全内容。

# Web 安全规则

## 内容安全策略 (Content Security Policy)

生产环境中始终配置 CSP。

### 基于 Nonce 的 CSP

使用基于请求的 nonce 来替代 `'unsafe-inline'`。

```text
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-{RANDOM}' https://cdn.jsdelivr.net;
  style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
  img-src 'self' data: https:;
  font-src 'self' https://fonts.gstatic.com;
  connect-src 'self' https://*.example.com;
  frame-src 'none';
  object-src 'none';
  base-uri 'self';
```

请根据项目实际情况调整源列表，不要直接复制此代码块使用。

## XSS 防护

- 不要注入未经消毒的 HTML
- 不要在没有消毒的情况下使用 `innerHTML` / `dangerouslySetInnerHTML`
- 对动态模板值进行转义
- 如果确实必要，请使用经过验证的本地消毒器处理用户 HTML

## 第三方脚本

- 异步加载
- 从 CDN 分发时使用 SRI
- 每季度进行一次审计
- 在可行的情况下，关键依赖优先考虑自托管

## HTTPS 与安全头

```text
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

## 表单

- 对修改状态的表单启用 CSRF 防护
- 在提交端点上实施速率限制
- 同时进行客户端和服务器端验证
- 优先使用蜜罐或轻量级的反滥用控制，而非默认使用重型 CAPTCHA
