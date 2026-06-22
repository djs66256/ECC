---
paths:
  - "**/*.vue"
translated_from: security.md
translated_at: 2026-06-22
---

# Vue 安全 (Vue Security)

> 本文件以 Vue 特定内容扩展 [common/security.md](../common/security.md)。

## Vue 自动转义的内容

- 文本插值 `{{ }}` 和动态属性绑定（`:title`）会自动转义。以下提到的攻击向量则**不受保护**。

## 规则一：仅使用可信来源的模板

- 切勿将不可信内容用作组件模板。禁止在运行时从用户输入编译模板。
- 禁止用户控制 `:is` 来从任意字符串解析组件。

## v-html 与渲染函数

- `v-html` 会绕过转义，是直接的 XSS 攻击向量。应避免在用户内容上使用它。
- 如果无法避免，在绑定前使用 DOMPurify（通过白名单配置）进行清理，或在沙箱化的 iframe 中渲染。Vue 本身建议在持久化前于后端完成清理。
- 渲染函数（Render Function）和作用域插槽（Scoped Slot）的输出存在相同风险。通过 `h()` 配合 `innerHTML` 传递用户 HTML 实质上是 `v-html` 的另一种形式。务必先进行清理。

## URL、样式与事件注入

- `:href` 和 `:src` 不会被转义。`javascript:` URL 可被执行。请验证协议，仅允许 `http` / `https` / `mailto`。Vue 文档引用了 `@braintree/sanitize-url`，但建议在持久化前于后端完成清理。
- 使用用户输入的 `:style` 是不安全的（可能导致 CSS 数据泄露）。应使用对象语法配合白名单属性，切勿使用原始用户字符串。
- 切勿将用户输入绑定到 `onclick`、`onfocus` 或任何事件属性上。

## 客户端包中的密钥

- `import.meta.env.VITE_*` 中的所有内容都会发送到浏览器。请将 API 密钥和令牌保存在服务端。
- 使用 httpOnly cookie 存储会话令牌。切勿将凭据打包到客户端中。

```vue
<!-- unsafe -->
<div v-html="userBio" />
<!-- safe -->
<div v-html="sanitize(userBio)" />
```

## 参考

- ECC 技能：`frontend-patterns`、`vite-patterns`。
- 文档：<https://vuejs.org/guide/best-practices/security.html> · <https://github.com/cure53/DOMPurify> · <https://github.com/braintree/sanitize-url>
