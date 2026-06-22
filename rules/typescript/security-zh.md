---
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.js"
  - "**/*.jsx"
translated_from: security.md
translated_at: 2026-06-22
---
# TypeScript/JavaScript 安全

> 此文件以 TypeScript/JavaScript 特定内容扩展了 [common/security.md](../common/security.md)。

## 密钥管理

```typescript
// 绝不：硬编码密钥
const apiKey = "sk-proj-xxxxx"

// 始终：使用环境变量
const apiKey = process.env.API_KEY

if (!apiKey) {
  throw new Error('API_KEY 未配置')
}
```

## Agent 支持

- 使用 **security-reviewer** skill 进行全面的安全审计
