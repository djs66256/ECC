---
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.js"
  - "**/*.jsx"
translated_from: security.md
translated_at: 2026-06-21
---
# TypeScript/JavaScript 安全

> 本文是对 [common/security.md](../common/security.md) 的扩展，包含 TypeScript/JavaScript 特定内容。

## 密钥管理 (Secrets Management)

```typescript
// 绝不要：硬编码密钥
const apiKey = "sk-proj-xxxxx"

// 始终：使用环境变量
const apiKey = process.env.OPENAI_API_KEY

if (!apiKey) {
  throw new Error('OPENAI_API_KEY not configured')
}
```

## Agent 支持 (Agent Support)

- 使用 **security-reviewer** skill 进行全面的安全审计
