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

> 此文件扩展了 [common/coding-style.md](../common/coding-style.md)，增加了 TypeScript/JavaScript 专属内容。

## 类型与 Interface（Type and Interface）

使用类型（Type）使公共 API、共享模型和组件属性（Component Props）更加清晰、可读且可复用。

### 公共 API（Public API）

- 为导出的函数、共享工具函数（Utility）和公共类方法添加参数与返回类型
- 允许 TypeScript 推断局部变量类型
- 将重复的内联对象形状提取为命名类型（Named Type）或接口（Interface）

```typescript
// YANLIŞ: Açık tipler olmadan dışa aktarılan fonksiyon
export function formatUser(user) {
  return `${user.firstName} ${user.lastName}`
}

// DOĞRU: Public API'larda açık tipler
interface User {
  firstName: string
  lastName: string
}

export function formatUser(user: User): string {
  return `${user.firstName} ${user.lastName}`
}
```

### Interface 与 Type Alias（类型别名）

- 对于可扩展或可实现的对象形状，使用 `interface`
- 对于联合类型（Union）、交叉类型（Intersection）、元组（Tuple）、映射类型（Mapped Type）和工具类型（Utility Type），使用 `type`
- 除非为了互操作性而需要 `enum`，否则优先使用字符串字面量联合类型（String Literal Union）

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

### 避免使用 `any`（Avoid `any`）

- 在应用代码中避免使用 `any`
- 对于外部或不可信输入，使用 `unknown`，然后安全地收窄类型
- 当值的类型取决于调用方时，使用泛型（Generic）

```typescript
// YANLIŞ: any tip güvenliğini kaldırır
function getErrorMessage(error: any) {
  return error.message
}

// DOĞRU: unknown güvenli daraltmayı zorlar
function getErrorMessage(error: unknown): string {
  if (error instanceof Error) {
    return error.message
  }

  return 'Unexpected error'
}
```

### React Props（React 属性）

- 使用命名的 `interface` 或 `type` 定义组件属性
- 为回调属性（Callback Props）显式标注类型
- 除非有特定原因，否则不要使用 `React.FC`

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

### JavaScript 文件（JavaScript Files）

- 在 `.js` 和 `.jsx` 文件中，当类型有助于提高清晰度且 TypeScript 迁移不切实际时，使用 JSDoc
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

## 不可变性（Immutability）

对于不可变更新，使用展开运算符（Spread Operator）：

```typescript
interface User {
  id: string
  name: string
}

// YANLIŞ: Mutation
function updateUser(user: User, name: string): User {
  user.name = name // MUTASYON!
  return user
}

// DOĞRU: Immutability
function updateUser(user: Readonly<User>, name: string): User {
  return {
    ...user,
    name
  }
}
```

## 错误处理（Error Handling）

使用 try-catch 配合 async/await，并安全地收窄未知错误（Unknown Error）：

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
    // Production logger'ınızla değiştirin (örneğin, pino veya winston).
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

## 输入验证（Input Validation）

使用 Zod 进行基于模式（Schema）的验证，并从模式中推断类型：

```typescript
import { z } from 'zod'

const userSchema = z.object({
  email: z.string().email(),
  age: z.number().int().min(0).max(150)
})

type UserInput = z.infer<typeof userSchema>

const validated: UserInput = userSchema.parse(input)
```

## Console.log（控制台日志）

- 生产代码中不应有 `console.log` 语句
- 改用合适的日志库
- 请查看钩子（Hook）以进行自动检测
