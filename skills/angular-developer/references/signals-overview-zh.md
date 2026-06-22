# Angular Signals 概述

Signals（信号）是现代 Angular 应用中响应式编程的基础。**Signal** 是一个值的包装器，当该值发生变化时，它会通知感兴趣的消费者。

## 可写 Signals（`signal`）

使用 `signal()` 创建可直接更新的状态。

```ts
import {signal} from '@angular/core';

// 创建一个可写 signal
const count = signal(0);

// 读取值（始终需要调用 getter 函数）
console.log(count());

// 直接更新值
count.set(3);

// 基于前一个值进行更新
count.update((value) => value + 1);
```

### 暴露为只读

从服务（Service）中暴露状态时，最佳实践是暴露只读版本以防止外部修改。

```ts
private readonly _count = signal(0);
// 消费者可以读取此值，但不能调用 .set() 或 .update()
readonly count = this._count.asReadonly();
```

## 计算型 Signals（`computed`）

使用 `computed()` 创建从其他 signal 派生值的只读 signal。

- **惰性求值（Lazily Evaluated）**：派生函数在计算型 signal 被读取之前不会运行。
- **记忆化（Memoized）**：结果会被缓存。仅当其所依赖的某个 signal 发生变化时才会重新计算。
- **动态依赖（Dynamic Dependencies）**：仅跟踪在派生过程中**实际读取**的 signal。

```ts
import {signal, computed} from '@angular/core';

const count = signal(0);
const doubleCount = computed(() => count() * 2);

// doubleCount 会在 count 发生变化时自动更新。
```

## 响应式上下文（Reactive Contexts）

**响应式上下文**是一种运行时状态，Angular 在此状态下监视 signal 的读取以建立依赖关系。

Angular 在评估以下内容时会自动进入响应式上下文：

- `computed` signal
- `effect` 回调
- `linkedSignal` 计算
- 组件模板

### 非追踪读取（`untracked`）

如果你需要在响应式上下文内部读取 signal **而不**建立依赖关系（这样当 signal 变化时上下文不会重新执行），请使用 `untracked()`。

```ts
import {effect, untracked} from '@angular/core';

effect(() => {
  // 此 effect 仅在 currentUser 变化时运行。
  // 即使在这里读取了 counter，它也不会在 counter 变化时运行。
  console.log(`User: ${currentUser()}, Count: ${untracked(counter)}`);
});
```

### 响应式上下文中的异步操作

响应式上下文仅在**同步**代码中有效。在 `await` 之后的 signal 读取将不会被追踪。**务必在异步边界之前读取 signal。**

```ts
// 错误：theme() 不会被追踪，因为它是在 await 之后读取的
effect(async () => {
  const data = await fetchUserData();
  console.log(theme());
});

// 正确：在 await 之前读取 signal
effect(async () => {
  const currentTheme = theme();
  const data = await fetchUserData();
  console.log(currentTheme);
});
```
