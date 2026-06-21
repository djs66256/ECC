---
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.js"
  - "**/*.jsx"
translated_from: security.md
translated_at: 2026-06-21
---
# TypeScript/JavaScript 安全性

> 此文件通过 TypeScript/JavaScript 特有的内容对 [common/security.md](../common/security.md) 进行了扩展。

## 密钥管理（Secret Management）

```typescript
// 絶対にダメ: ハードコードされたシークレット
const apiKey = "sk-proj-xxxxx"

// 常に: 環境変数
const apiKey = process.env.API_KEY

if (!apiKey) {
  throw new Error('API_KEY not configured')
}
```

## 代理支持（Agent Support）

- 如需全面的安全审计，请使用 **security-reviewer** 技能。
