---
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.js"
  - "**/*.jsx"
translated_from: coding-style.md
translated_at: 2026-06-22
---

# TypeScript/JavaScript 编码风格

> 本文件以 TypeScript/JavaScript 特定内容扩展了 [common/coding-style.md](../common/coding-style.md)。

## 类型与接口

使用类型让公共 API、共享模型和组件属性更加显式、可读和可复用。

### 公共 API

- 为导出函数、共享工具函数和公共类方法添加参数类型和返回类型
- 让 TypeScript 推断明显的局部变量类型
- 将重复的内联对象形状提取为具名类型或接口

```typescript
// WRONG: 导出函数缺少显式类型
export function formatUser(user) {
  return `${user.firstName} ${user.lastName}`
}

// CORRECT: 公共 API 上使用显式类型
interface User {
  firstName: string
  lastName: string
}

export function formatUser(user: User): string {
  return `${user.firstName} ${user.lastName}`
}
```

### 接口 vs. 类型别名

- 对于可能被扩展或实现的对象形状，使用 `interface`
- 对于联合类型、交叉类型、元组、映射类型和工具类型，使用 `type`
- 优先使用字符串字面量联合类型而非 `enum`，除非为了互操作性而必须使用 `enum`

```typescript
interface User {
  id: string
  email: string
}

type UserRole = 'admin' | 'member'
type UserWithRole = User & {
  role: UserRole
}
```

### 避免使用 `any`

- 在应用代码中避免使用 `any`
- 对于外部或不受信任的输入，使用 `unknown`，然后安全地收窄类型
- 当值的类型取决于调用方时，使用泛型

```typescript
// WRONG: any 消除了类型安全性
function getErrorMessage(error: any) {
  return error.message
}

// CORRECT: unknown 强制安全收窄
function getErrorMessage(error: unknown): string {
  if (error instanceof Error) {
    return error.message
  }

  return 'Unexpected error'
}
```

### React 属性

- 使用具名 `interface` 或 `type` 定义组件属性
- 显式地类型化回调属性
- 除非有特定理由，否则不要使用 `React.FC`

```typescript
interface User {
  id: string
  email: string
}

interface UserCardProps {
  user: User
  onSelect: (id: string) => void
}

function UserCard({ user, onSelect }: UserCardProps) {
  return <button onClick={() => onSelect(user.id)}>{user.email}</button>
}
```

### JavaScript 文件

- 在 `.js` 和 `.jsx` 文件中，当类型有助于提升清晰度且不便迁移到 TypeScript 时，使用 JSDoc
- 保持 JSDoc 与运行时行为一致

```javascript
/**
 * @param {{ firstName: string, lastName: string }} user
 * @returns {string}
 */
export function formatUser(user) {
  return `${user.firstName} ${user.lastName}`
}
```

## 不可变性

使用展开运算符进行不可变更新：

```typescript
interface User {
  id: string
  name: string
}

// WRONG: 直接修改（Mutation）
function updateUser(user: User, name: string): User {
  user.name = name // MUTATION!
  return user
}

// CORRECT: 不可变更新
function updateUser(user: Readonly<User>, name: string): User {
  return {
    ...user,
    name
  }
}
```

## 错误处理

使用 async/await 配合 try-catch，并安全地收窄未知错误类型：

```typescript
interface User {
  id: string
  email: string
}

declare function riskyOperation(userId: string): Promise<User>

function getErrorMessage(error: unknown): string {
  if (error instanceof Error) {
    return error.message
  }

  return 'Unexpected error'
}

const logger = {
  error: (message: string, error: unknown) => {
    // 替换为你的生产环境日志库（例如 pino 或 winston）
  }
}

async function loadUser(userId: string): Promise<User> {
  try {
    const result = await riskyOperation(userId)
    return result
  } catch (error: unknown) {
    logger.error('Operation failed', error)
    throw new Error(getErrorMessage(error))
  }
}
```

## 输入验证

使用 Zod 进行基于 schema 的验证，并从 schema 推断类型：

```typescript
import { z } from 'zod'

const userSchema = z.object({
  email: z.string().email(),
  age: z.number().int().min(0).max(150)
})

type UserInput = z.infer<typeof userSchema>

const validated: UserInput = userSchema.parse(input)
```

## Console.log

- 生产代码中不得包含 `console.log` 语句
- 请使用合适的日志库替代
- 参见 hooks 章节了解自动检测机制
