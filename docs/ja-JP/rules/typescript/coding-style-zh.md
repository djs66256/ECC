---
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.js"
  - "**/*.jsx"
translated_from: coding-style.md
translated_at: 2026-06-21
---
# TypeScript/JavaScript 编码风格

> 此文件在 [common/coding-style.md](../common/coding-style.md) 的基础上扩展了 TypeScript/JavaScript 特有的内容。

## 类型与接口

使用类型使公共 API、共享模型和组件 props 更加显式、可读且可复用。

### 公共 API

- 为导出的函数、共享工具函数和公共类方法添加参数类型和返回值类型
- 对于显而易见的局部变量类型，让 TypeScript 进行类型推断
- 将重复出现的内联对象形状提取为具名类型或接口

```typescript
// 错误：导出函数没有显式类型
export function formatUser(user) {
  return `${user.firstName} ${user.lastName}`
}

// 正确：公共 API 中使用显式类型
interface User {
  firstName: string
  lastName: string
}

export function formatUser(user: User): string {
  return `${user.firstName} ${user.lastName}`
}
```

### 接口 vs 类型别名

- 对于可能被扩展或实现的对象形状，使用 `interface`
- 对于联合类型、交叉类型、元组、映射类型和工具类型，使用 `type`
- 除非为了互操作性必须使用 `enum`，否则优先使用字符串字面量联合类型而非 `enum`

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
- 对于外部或不可信输入，使用 `unknown` 并进行安全地类型收窄（narrowing）
- 当值的类型取决于调用方时，使用泛型

```typescript
// 错误：any 消除了类型安全性
function getErrorMessage(error: any) {
  return error.message
}

// 正确：unknown 强制进行安全地类型收窄
function getErrorMessage(error: unknown): string {
  if (error instanceof Error) {
    return error.message
  }

  return 'Unexpected error'
}
```

### React Props

- 使用具名 `interface` 或 `type` 定义组件 props
- 回调 props 需要显式类型标注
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

- 在 `.js` 和 `.jsx` 文件中，当类型能提高清晰度且迁移到 TypeScript 不可行时，使用 JSDoc
- 确保 JSDoc 与运行时行为保持一致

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

// 错误：可变操作
function updateUser(user: User, name: string): User {
  user.name = name // 可变操作！
  return user
}

// 正确：不可变操作
function updateUser(user: Readonly<User>, name: string): User {
  return {
    ...user,
    name
  }
}
```

## 错误处理

使用 async/await 和 try-catch，对 unknown 错误进行安全类型收窄：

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
    // 请替换为生产级日志库（如 pino 或 winston）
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

- 不要在生产代码中保留 `console.log` 语句
- 改用适当的日志记录库
- 关于自动检测，请参考 hooks 相关文档
