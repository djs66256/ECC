---
description: "扩展通用规则的 TypeScript 安全性规则"
globs: ["**/*.ts", "**/*.tsx", "**/*.js", "**/*.jsx"]
alwaysApply: false
translated_from: typescript-security.md
translated_at: 2026-06-21
---
# TypeScript/JavaScript 安全性

> 此文件以 TypeScript/JavaScript 专属内容扩展了通用安全性规则。

## 密钥管理

```typescript
// 绝不：硬编码密钥
const apiKey = "sk-proj-xxxxx"

// 始终：使用环境变量
const apiKey = process.env.OPENAI_API_KEY

if (!apiKey) {
  throw new Error('OPENAI_API_KEY 未配置')
}
```

## Agent 支持

- 使用 **security-reviewer** skill 进行全面的安全审计
