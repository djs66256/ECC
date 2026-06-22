---
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.js"
  - "**/*.jsx"
translated_from: security.md
translated_at: 2026-06-22
---
# TypeScript/JavaScript 安全性

> 本文是对 [common/security.md](../common/security.md) 的扩展，增加了 TypeScript/JavaScript 专属内容。

## Secret（密钥）管理

```typescript
// 绝不要：硬编码的 secret（密钥）
const apiKey = "sk-proj-xxxxx"

// 始终使用：环境变量（Environment Variable）
const apiKey = process.env.API_KEY

if (!apiKey) {
  throw new Error('API_KEY not configured')
}
```

## Agent（代理）支持

- 如需全面的安全审计，请使用 **security-reviewer** skill
