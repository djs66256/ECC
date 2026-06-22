> 本文件扩展了 [common/security.md](../common/security.md)，增加了针对 Web 的安全性内容。

# Web 安全规则 (Web Security Rules)

## 内容安全策略 (Content Security Policy)

始终为生产环境配置 CSP。

### 基于 Nonce 的 CSP (Nonce-Based CSP)

对脚本使用每个请求的 nonce，而不是 `'unsafe-inline'`。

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

根据项目调整源地址。不要原封不动地照搬此代码块。

## XSS 预防 (XSS Prevention)

- 绝不注入未经清理的 HTML
- 避免使用 `innerHTML` / `dangerouslySetInnerHTML`，除非事先已进行清理
- 对动态模板值进行转义
- 在绝对必要时，使用经过审查的本地清理器对用户 HTML 进行清理

## 第三方脚本 (Third-Party Scripts)

- 异步加载
- 从 CDN 加载时使用 SRI
- 每季度审计一次
- 在可行的情况下，关键依赖项优先选择自托管

## HTTPS 和标头 (HTTPS and Headers)

```text
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

## 表单 (Forms)

- 对改变状态的表单进行 CSRF 防护
- 对提交端点进行速率限制
- 在客户端和服务端均进行验证
- 优先使用蜜罐或轻量级反滥用控制，而非繁琐的 CAPTCHA 默认方案
