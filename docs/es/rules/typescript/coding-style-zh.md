---
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.js"
  - "**/*.jsx"
translated_from: coding-style.md
translated_at: 2026-06-21
---
# TypeScript/JavaScript 代码风格

> 本文档以 TypeScript/JavaScript 专属内容扩展了 [common/coding-style.md](../common/coding-style.md)。

## 类型与接口

使用类型让公共 API、共享模型和组件属性显式、可读且可复用。

### 公共 API

- 为导出的函数、共享工具方法和类的公开方法添加参数类型和返回类型
- 让 TypeScript 推断局部变量的明显类型
- 将重复的内联对象形式提取为命名类型或接口

```typescript
// 错误：导出的函数没有显式类型
export function formatUser(user) {
  return `${user.firstName} ${user.lastName}`
}

// 正确：公共 API 使用显式类型
interface User {
  firstName: string
  lastName: string
}

export function formatUser(user: User): string {
  return `${user.firstName} ${user.lastName}`
}
```

### Interface 与 Type Alias 的选择

- 使用 `interface` 定义可能被扩展或实现的对象形状
- 使用 `type` 定义联合类型、交叉类型、元组、映射类型和工具类型
- 优先使用字符串字面量联合类型而非 `enum`，除非需要 `enum` 进行互操作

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
- 对外部或不可信输入使用 `unknown`，然后安全地收窄类型
- 当值的类型取决于调用方时使用泛型

```typescript
// 错误：any 消除了类型安全性
function getErrorMessage(error: any) {
  return error.message
}

// 正确：unknown 强制安全收窄
function getErrorMessage(error: unknown): string {
  if (error instanceof Error) {
    return error.message
  }

  return 'Unexpected error'
}
```

### React 组件属性

- 使用命名 `interface` 或 `type` 定义组件属性
- 显式指定回调属性的类型
- 除非有特定理由，否则不使用 `React.FC`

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

- 在 `.js` 和 `.jsx` 文件中，当类型能提升可读性且迁移到 TypeScript 不切实际时，使用 JSDoc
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

使用扩展运算符进行不可变更新：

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

使用 async/await 搭配 try-catch，并安全地收窄 unknown 类型的错误：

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
    // 替换为你的生产日志工具（例如 pino 或 winston）。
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

使用 Zod 进行基于模式的验证，并从模式中推断类型：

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

- 生产代码中不能包含 `console.log` 语句
- 改用合适的日志库
- 参见用于自动检测的 hooks
