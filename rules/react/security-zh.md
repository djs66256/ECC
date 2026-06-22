---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
  - "**/components/**/*.ts"
  - "**/app/**/*.ts"
  - "**/pages/**/*.ts"
translated_from: security.md
translated_at: 2026-06-22
---

# React 安全性 (React Security)

> 本文以 React 特有内容扩展了 [typescript/security.md](../typescript/security.md) 和 [common/security.md](../common/security.md)。

## 通过 `dangerouslySetInnerHTML` 的 XSS 攻击

**关键等级。** 该属性名本身就具有警示性——应将每一次使用都视为代码审查的暂停点。

```tsx
// 关键：未经过滤的用户输入
<div dangerouslySetInnerHTML={{ __html: userBio }} />

// 正确做法：
// 1. 以文本形式渲染
<div>{userBio}</div>

// 2. 通过经过滤的库渲染解析后的 Markdown
<ReactMarkdown>{userBio}</ReactMarkdown>

// 3. 如果需要原始 HTML，先用 DOMPurify 进行过滤
import DOMPurify from "isomorphic-dompurify";
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(userBio) }} />
```

每次 `dangerouslySetInnerHTML` 调用的审查清单：

- 输入是否始终受我们控制？记录来源。
- 如果来自用户：是否在**同一调用点**进行了过滤？（仅在确认所有使用者都经过验证时，才接受在 API 边界处进行过滤。）
- 过滤器的配置是采用标签允许列表（allowlisting），而非拒绝列表（denylisting）？

## 不安全的 URL 协议

`javascript:` 和 `data:` 协议的 URL 出现在 `href`、`src` 和 `xlink:href` 中时会执行任意代码。

```tsx
// 关键：javascript: URL 注入
<a href={user.website}>访问</a>   // 如果 user.website = "javascript:alert(1)"

// 正确做法：验证协议
function safeUrl(url: string): string | undefined {
  try {
    const parsed = new URL(url);
    if (["http:", "https:", "mailto:"].includes(parsed.protocol)) return url;
  } catch {
    return undefined;
  }
  return undefined;
}
<a href={safeUrl(user.website)}>访问</a>
```

React 在开发模式下会对 `href` 中的 `javascript:` URL 发出警告，但不会在运行时阻止它们。`data:` URL 及其他协议同样可能漏过。务必始终进行验证。

## `target="_blank"` 未配合 `rel`

`<a target="_blank">` 若不带 `rel="noopener noreferrer"`，目标页面可以访问 `window.opener` 并执行导航劫持。

```tsx
// 错误
<a href={externalUrl} target="_blank">外部链接</a>

// 正确
<a href={externalUrl} target="_blank" rel="noopener noreferrer">外部链接</a>
```

现代浏览器在使用 `target="_blank"` 时默认启用 `noopener`，但不要依赖浏览器默认行为——请显式声明。

## 服务端操作（Server Action）输入验证

服务端操作（`"use server"`）的信任级别等同于公共 API 端点。请验证每一个输入。

```tsx
"use server";
import { z } from "zod";

const Input = z.object({
  email: z.string().email(),
  age: z.number().int().min(0).max(120),
});

export async function updateUser(_state: unknown, formData: FormData) {
  const parsed = Input.safeParse({
    email: formData.get("email"),
    age: Number(formData.get("age")),
  });
  if (!parsed.success) return { error: parsed.error.flatten() };
  // ...
}
```

- 在操作内部进行身份认证——不要信任客户端的路由守卫
- 授权：确认当前用户对其正在修改的特定记录拥有权限
- 对敏感操作进行速率限制

## 通过环境变量泄露机密

带特定前缀的环境变量会被打包到客户端中。请将其视为公开信息。

| 框架 | 公开前缀 | 私有 |
|---|---|---|
| Next.js | `NEXT_PUBLIC_*` | 所有其他 |
| Vite | `VITE_*` | 仅服务端 `.env` |
| Create React App | `REACT_APP_*`，外加 `NODE_ENV` 和 `PUBLIC_URL` | 所有其他（不带 `REACT_APP_` 前缀的变量仅限服务端） |
| Remix | 仅在 `loader`/`action` 中访问 `process.env` | 同上 |

```ts
// 关键：机密泄露到客户端打包文件中
const apiKey = process.env.NEXT_PUBLIC_STRIPE_SECRET_KEY;
```

每次涉及环境变量的 PR 都要审查：该字符串出现在公共打包文件中会带来问题吗？

## 认证 / 授权

- 切勿在 `localStorage` 中存储会话——任何 XSS 攻击都能访问到。请使用 httpOnly 安全 cookie。
- 切勿信任客户端设置的状态来对敏感 UI 进行门控。JSX 中的渲染级门控只能阻止显示，不能阻止访问——必须由 API 端来强制执行。
- 跨站请求伪造（CSRF）：基于 cookie 的认证需要 CSRF 令牌或 `SameSite=Strict`/`Lax` cookie。
- 在使用非框架默认值时，对表单操作采用双重提交 cookie（double-submit cookie）或来源验证。

## 内容安全策略 (Content Security Policy, CSP)

在服务端配置。React 应用最低可接受的 CSP 如下：

```
default-src 'self';
script-src 'self' 'nonce-{REQUEST_NONCE}';
style-src 'self' 'unsafe-inline';
img-src 'self' data: https:;
connect-src 'self' https://api.example.com;
frame-ancestors 'none';
```

- 避免在 `script-src` 中使用 `unsafe-inline` 和 `unsafe-eval`
- 对于包含内联脚本的 SSR（Next.js 流式渲染、水合数据），使用按请求生成的 nonce——Next.js 和 Remix 都支持 nonce 注入
- `style-src 'unsafe-inline'` 对于 CSS-in-JS 库通常是不可避免的——请记录这一权衡

## 通过对象展开导致的原型污染 (Prototype Pollution)

```tsx
// 错误：将不可信的 JSON 直接展开到状态中
const update = await req.json();
setState({ ...state, ...update });    // 攻击者可控制 __proto__

// 正确做法：通过 schema 解析，或对键进行守卫
const Allowed = z.object({ name: z.string(), email: z.string().email() });
const parsed = Allowed.parse(await req.json());
setState({ ...state, ...parsed });
```

## SSR 模板注入

使用 `renderToString` 或 `renderToPipeableStream` 时：

- 在 JSX 内部渲染的所有值都由 React 进行了转义——安全
- 传递给 `dangerouslySetInnerHTML` 的值**不会**被转义——规则与客户端相同
- 在 React 输出外部手动构建的 HTML 包装器必须进行转义或过滤——切勿将用户输入拼接到周围的 HTML 模板中

## 第三方组件

- 在添加任何 UI 库之前，先执行 `npm audit`
- 检查该库是否在其输入上内部使用了 `dangerouslySetInnerHTML`（例如富文本编辑器）
- 锁定版本，在重大升级前审查变更日志
- 警惕那些接受 HTML 字符串作为属性的组件

## 生产环境源码映射（Source Map）暴露

生产构建应在不附带源码映射（source map）的情况下发布，或者将 sourcemap 上传到错误追踪服务（如 Sentry）并从公共打包文件中移除。公开的 sourcemap 会泄露内部逻辑和文件结构。

## Agent 支持

- 使用 `security-reviewer` agent 对代码库进行全面安全审计
- 使用 `react-reviewer` agent 在主动代码审查中检查 React 特有模式及上述规则
