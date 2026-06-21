---
paths:
  - "**/*.ets"
  - "**/*.ts"
  - "**/module.json5"
  - "**/oh-package.json5"
  - "**/build-profile.json5"
translated_from: coding-style.md
translated_at: 2026-06-21
---
# HarmonyOS / ArkTS 编码风格

> 本文档对 [common/coding-style.md](../common/coding-style.md) 进行了 HarmonyOS 及 ArkTS 特定内容的扩展。

## ArkTS 语言约束

ArkTS 是 TypeScript 的一个严格静态类型子集。违反以下约束将导致**编译错误**。

### 类型系统

- 禁止使用 `any` 或 `unknown` 类型 — 始终使用显式类型
- 禁止使用索引访问类型 — 直接使用类型名称
- 禁止使用条件类型别名或 `infer` 关键字
- 禁止使用交叉类型 — 使用继承
- 禁止使用映射类型 — 使用类和常规惯用法
- 禁止在类型注解中使用 `typeof` — 使用显式类型声明
- 禁止使用 `as const` 断言 — 使用显式类型注解
- 禁止使用结构类型 — 使用继承、接口和类型别名
- 除 `Partial`、`Required`、`Readonly`、`Record` 外，禁止使用其他 TypeScript 工具类型
- `Record<K, V>` 的索引表达式类型为 `V | undefined`
- `catch` 子句中省略类型注解（ArkTS 不支持 `any`/`unknown`）

### 函数与类

- 禁止使用函数表达式 — 使用箭头函数
- 禁止使用嵌套函数 — 使用 Lambda
- 禁止使用生成器函数 — 多任务使用 `async`/`await`
- 禁止使用 `Function.apply`、`Function.call`、`Function.bind` — 使用传统 OOP 处理 `this`
- 禁止使用构造函数类型 — 使用 Lambda
- 禁止在接口或对象类型中使用构造函数签名 — 使用方法或类
- 禁止在构造函数内声明类字段 — 在类体中声明
- 禁止在独立函数或静态方法中使用 `this` — 仅在实例方法内使用
- 禁止使用 `new.target`
- 禁止使用确定赋值断言（`let v!: T`）— 使用已初始化的声明
- 禁止使用类字面量 — 引入命名类类型
- 禁止将类作为对象使用（赋值给变量）— 类声明引入的是类型而非值
- 每个类只允许一个静态块 — 将所有静态语句集中在一起

### 对象与属性访问

- 禁止使用动态字段声明或 `obj["field"]` 访问 — 使用 `obj.field` 语法
- 禁止使用 `delete` 运算符 — 使用带 `null` 的可空类型表示不存在
- 禁止赋值原型 — 使用类和接口
- 禁止使用 `in` 运算符 — 使用 `instanceof`
- 禁止重新赋值对象方法 — 使用包装函数或继承
- 禁止使用 `Symbol()` API（`Symbol.iterator` 除外）
- 禁止使用 `globalThis` 或全局作用域 — 使用显式的模块导出/导入
- 禁止将命名空间作为对象使用 — 使用类或模块
- 禁止在命名空间中使用语句 — 使用函数

### 解构与展开

- 禁止使用解构赋值或变量声明 — 使用中间对象和逐字段访问
- 禁止使用解构的参数声明 — 直接传递参数，手动分配局部名称
- 展开运算符仅可在将数组（或数组派生类）展开为剩余参数或数组字面量时使用

### 模块与导入

- 禁止使用 `require()` — 使用常规的 `import` 语法
- 禁止使用 `export = ...` — 使用常规的导出/导入
- 禁止使用导入断言 — ArkTS 中导入在编译时解析
- 禁止使用 UMD 模块
- 禁止在模块名中使用通配符
- 所有 `import` 语句必须位于其他所有语句之前
- TypeScript 代码库不得通过 import 依赖于 ArkTS 代码库（反之则可以）

### 其他限制

- 禁止使用 `var` — 使用 `let`
- 禁止使用 `for...in` 循环 — 数组使用常规的 `for` 循环
- 禁止使用 `with` 语句
- 禁止使用 JSX 表达式
- 禁止使用 `#` 私有标识符 — 使用 `private` 关键字
- 禁止声明合并（类、接口、枚举）— 保持定义紧凑
- 禁止使用索引签名 — 使用数组
- 逗号运算符仅在 `for` 循环内使用
- 一元运算符 `+`、`-`、`~` 仅适用于数值类型（无隐式字符串转换）
- 枚举成员：显式初始化器只能使用相同类型的编译时常量表达式
- 函数返回值类型推断有限 — 省略返回值类型的函数在调用时需显式指定

### 对象字面量

- 仅在编译器能够推断出对应的类或接口时支持
- 以下情况不支持：`any`/`Object`/`object` 类型、包含方法的类/接口、带参数构造函数的类、包含 `readonly` 字段的类

## 命名规则

- 变量 / 函数：`camelCase`（例如：`getUserInfo`、`goodsList`）
- 类 / 接口：`PascalCase`（例如：`UserViewModel`、`IGoodsModel`）
- 常量：`UPPER_SNAKE_CASE`（例如：`MAX_PAGE_SIZE`、`COLOR_PRIMARY`）
- 文件名：组件使用 `PascalCase`（例如：`HomePage.ets`），工具类使用 `camelCase`

## 格式

- 字符串优先使用双引号
- 语句末尾添加分号
- 绝对不要使用 `var` — 优先使用 `const`，其次 `let`
- 所有方法、参数和返回值均需添加完整类型注解

## 文件结构

- 组件文件（`.ets`）：每个文件一个 `@ComponentV2`
- ViewModel 文件：每个文件一个 ViewModel 类
- 模型文件：相关数据模型可共存于同一文件
- 文件控制在 400 行以内。接近 800 行时需提取辅助函数

## 注释

- 文件头：`@file`（文件用途）+ `@author`（开发者）— 在项目已使用文件头的情况下
- 公开方法：JSDoc 配合 `@param`、`@returns`。复杂方法添加 `@example`
- 与项目现有的文档语言保持一致。除非仓库已规范使用中文注释，否则使用英文

## 错误处理

```typescript
// 使用 try/catch 进行适当的错误处理
try {
  const result = await riskyOperation()
  return result
} catch (error) {
  hilog.error(0x0000, 'TAG', 'Operation failed: %{public}s', error)
  throw new Error('User-friendly error message')
}
```

## 不可变性

遵循通用的不可变性原则 — 创建新对象而非直接修改：

```typescript
// BAD: 直接修改
function updateUser(user: UserModel, name: string): UserModel {
  user.name = name  // 直接变更
  return user
}

// GOOD: 不可变 — 创建新实例
function updateUser(user: UserModel, name: string): UserModel {
  const updated = new UserModel()
  updated.id = user.id
  updated.name = name
  updated.email = user.email
  return updated
}
```
