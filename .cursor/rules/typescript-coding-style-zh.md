---
description: "TypeScript 编码风格，扩展通用规则"
globs: ["**/*.ts", "**/*.tsx", "**/*.js", "**/*.jsx"]
alwaysApply: false
translated_from: typescript-coding-style.md
translated_at: 2026-06-21
---
# TypeScript/JavaScript 编码风格

> 此文件在通用编码风格规则基础上，增加了 TypeScript/JavaScript 特定的内容。

## 不可变性 (Immutability)

使用展开运算符进行不可变更新：

```typescript
// 错误：可变操作
function updateUser(user, name) {
  user.name = name  // 发生了变更！
  return user
}

// 正确：不可变操作
function updateUser(user, name) {
  return {
    ...user,
    name
  }
}
```

## 错误处理 (Error Handling)

使用 async/await 配合 try-catch：

```typescript
try {
  const result = await riskyOperation()
  return result
} catch (error) {
  console.error('操作失败：', error)
  throw new Error('详细的用户友好错误信息')
}
```

## 输入验证 (Input Validation)

使用 Zod 进行基于模式的验证：

```typescript
import { z } from 'zod'

const schema = z.object({
  email: z.string().email(),
  age: z.number().int().min(0).max(150)
})

const validated = schema.parse(input)
```

## Console.log

- 生产代码中不允许出现 `console.log` 语句
- 应使用合适的日志库替代
- 参见 hooks 中的自动检测机制
