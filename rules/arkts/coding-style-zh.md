---
paths:
  - "**/*.ets"
  - "**/*.ts"
  - "**/module.json5"
  - "**/oh-package.json5"
  - "**/build-profile.json5"
translated_from: coding-style.md
translated_at: 2026-06-22
---
# HarmonyOS / ArkTS 编码风格

> 本文件在 [common/coding-style.md](../common/coding-style.md) 的基础上增加了 HarmonyOS 和 ArkTS 特定的内容。

## ArkTS 语言约束

ArkTS 是 TypeScript 的一个严格、静态类型的子集。违反这些约束会导致**编译失败**。

### 类型系统

- 不允许使用 `any` 或 `unknown` 类型——始终使用显式类型
- 不允许使用索引访问类型——直接使用类型名称
- 不允许使用条件类型别名或 `infer` 关键字
- 不允许使用交叉类型——改用继承
- 不允许使用映射类型——改用类和常规惯用法
- 不允许使用 `typeof` 进行类型标注——改用显式类型声明
- 不允许使用 `as const` 断言——改用显式类型标注
- 不允许使用结构类型——改用继承、接口或类型别名
- 不允许使用 TypeScript 工具类型，除 `Partial`、`Required`、`Readonly`、`Record` 外
- 对于 `Record<K, V>`，索引表达式的类型为 `V | undefined`
- 在 `catch` 子句中省略类型标注（ArkTS 不支持 `any`/`unknown`）

### 函数与类

- 不允许使用函数表达式——改用箭头函数
- 不允许使用嵌套函数——改用 lambda 表达式
- 不允许使用生成器函数——改用 `async`/`await` 实现多任务
- 不允许使用 `Function.apply`、`Function.call`、`Function.bind`——遵循传统 OOP 处理 `this`
- 不允许使用构造函数类型表达式——改用 lambda 表达式
- 不允许在接口或对象类型中使用构造函数签名——改用方法或类
- 不允许在构造函数中声明类字段——在类体中声明
- 不允许在独立函数或静态方法中使用 `this`——仅在实例方法中使用
- 不允许使用 `new.target`
- 不允许使用确定赋值断言（`let v!: T`）——使用初始化声明
- 不允许使用类字面量——引入具名类类型
- 不允许将类作为对象使用（赋值给变量）——类声明引入的是类型，而非值
- 每个类仅允许一个静态块——合并所有静态语句

### 对象与属性访问

- 不允许动态声明字段或使用 `obj["field"]` 访问——使用 `obj.field` 语法
- 不允许使用 `delete` 操作符——使用可空类型配合 `null` 标记缺失
- 不允许使用原型赋值——改用类和接口
- 不允许使用 `in` 操作符——改用 `instanceof`
- 不允许重新赋值对象方法——使用包装函数或继承
- 不允许使用 `Symbol()` API（`Symbol.iterator` 除外）
- 不允许使用 `globalThis` 或全局作用域——使用显式模块导出/导入
- 不允许将命名空间作为对象使用——改用类或模块
- 不允许在命名空间内编写语句——改用函数

### 解构与展开

- 不允许使用解构赋值或变量声明——使用中间对象和逐字段访问
- 不允许使用解构参数声明——直接传递参数，手动分配局部变量名
- 展开运算符仅用于将数组（或数组派生类）展开到剩余参数或数组字面量中

### 模块与导入

- 不允许使用 `require()`——使用常规 `import` 语法
- 不允许使用 `export = ...`——使用常规导出/导入
- 不允许使用导入断言——导入在 ArkTS 中属于编译时操作
- 不允许使用 UMD 模块
- 不允许在模块名称中使用通配符
- 所有 `import` 语句必须出现在所有其他语句之前
- TypeScript 代码库不得通过 import 依赖 ArkTS 代码库（反向依赖受支持）

### 其他限制

- 不允许使用 `var`——改用 `let`
- 不允许使用 `for...in` 循环——对数组使用常规 `for` 循环
- 不允许使用 `with` 语句
- 不允许使用 JSX 表达式
- 不允许使用 `#` 私有标识符——使用 `private` 关键字
- 不允许声明合并（类、接口、枚举）——保持定义紧凑
- 不允许使用索引签名——改用数组
- 逗号运算符仅允许在 `for` 循环中使用
- 一元运算符 `+`、`-`、`~` 仅用于数值类型（不支持隐式字符串转换）
- 枚举成员：显式初始化器仅允许使用同类型的编译时表达式
- 函数返回类型推断能力有限——在调用省略返回类型的函数时，请显式指定返回类型

### 对象字面量

- 仅在编译器能推断出对应类或接口时受支持
- 不支持以下情况：`any`/`Object`/`object` 类型、包含方法的类/接口、带参数化构造函数的类、包含 `readonly` 字段的类

## 命名规范

- 变量/函数：`camelCase`（例如 `getUserInfo`、`goodsList`）
- 类/接口：`PascalCase`（例如 `UserViewModel`、`IGoodsModel`）
- 常量：`UPPER_SNAKE_CASE`（例如 `MAX_PAGE_SIZE`、`COLOR_PRIMARY`）
- 文件名：组件使用 `PascalCase`（例如 `HomePage.ets`），工具类使用 `camelCase`

## 格式

- 优先使用双引号表示字符串
- 语句末尾加分号
- 绝不使用 `var`——优先使用 `const`，其次 `let`
- 所有方法、参数、返回值必须具有完整的类型标注

## 文件组织

- 组件文件（`.ets`）：每个文件一个 `@ComponentV2`
- ViewModel 文件：每个文件一个 ViewModel 类
- Model 文件：相关的数据模型可以放在同一个文件中
- 保持文件在 400 行以内；接近 800 行时应提取辅助函数

## 注释

- 文件头部：`@file`（文件用途）+ `@author`（开发者），如果项目已使用文件头
- 公共方法：JSDoc 配合 `@param`、`@returns`；复杂方法添加 `@example`
- 与项目现有的文档语言保持一致；除非仓库已统一使用中文注释，否则使用英文

## 错误处理

```typescript
// Use try/catch with proper error handling
try {
  const result = await riskyOperation()
  return result
} catch (error) {
  hilog.error(0x0000, 'TAG', 'Operation failed: %{public}s', error)
  throw new Error('User-friendly error message')
}
```

## 不可变性

遵循通用的不可变性原则——创建新对象而非修改：

```typescript
// BAD: mutation
function updateUser(user: UserModel, name: string): UserModel {
  user.name = name  // direct mutation
  return user
}

// GOOD: immutable - create new instance
function updateUser(user: UserModel, name: string): UserModel {
  const updated = new UserModel()
  updated.id = user.id
  updated.name = name
  updated.email = user.email
  return updated
}
```
