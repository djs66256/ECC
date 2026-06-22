# 使用 `resource` 实现异步响应式

> [!IMPORTANT]
> `resource` API 目前在 Angular 中仍处于实验阶段。

`Resource` 将异步数据获取整合到 Angular 基于信号（signal）的响应式系统中。当它的依赖发生变化时，它会执行一个异步加载器函数，并将状态和结果以同步信号（signal）的形式暴露出来。

## 基本用法

`resource` 函数接受一个选项对象，包含两个主要属性：

1. `params`：一个响应式计算（类似 `computed`）。当其中读取的信号发生变化时，资源会重新获取数据。
2. `loader`：一个基于参数获取数据的异步函数。

```ts
import { Component, resource, signal, computed } from '@angular/core';

@Component({...})
export class UserProfile {
  userId = signal('123');

  userResource = resource({
    // Reactively tracking userId
    params: () => ({ id: this.userId() }),

    // Executes whenever params change
    loader: async ({ params, abortSignal }) => {
      const response = await fetch(`/api/users/${params.id}`, { signal: abortSignal });
      if (!response.ok) throw new Error('Network error');
      return response.json();
    }
  });

  // Use the resource value in computed signals
  userName = computed(() => {
    if (this.userResource.hasValue()) {
      return this.userResource.value()?.name;
    } else {
      return 'Loading...';
    }
  });
}
```

## 中止请求

如果前一个加载器仍在运行而 `params` 信号发生了变化，`Resource` 将尝试使用提供的 `abortSignal` 中止未完成的请求。**请始终将 `abortSignal` 传递给你的 `fetch` 调用。**

## 重新加载数据

你可以通过调用 `.reload()` 以命令式方式强制资源在参数不变的情况下重新运行加载器。

```ts
this.userResource.reload();
```

## 资源状态信号

`Resource` 对象提供了多个信号用于读取其当前状态：

- `value()`：解析后的数据，或 `undefined`。
- `hasValue()`：类型守卫布尔值。如果存在值则返回 `true`。
- `isLoading()`：布尔值，指示加载器是否正在运行。
- `error()`：加载器抛出的错误，或 `undefined`。
- `status()`：表示精确状态的字符串常量（`'idle'`、`'loading'`、`'resolved'`、`'error'`、`'reloading'`、`'local'`）。

## 本地变更

你可以直接乐观地更新资源的值。这会将状态更改为 `'local'`。

```ts
this.userResource.value.set({name: 'Optimistic Update'});
```

## 使用 `httpResource` 进行响应式数据获取

如果你正在使用 Angular 的 `HttpClient`，建议优先使用 `httpResource`。它是一个专门的包装器，在提供相同基于信号（signal）的资源 API 的同时，利用了 Angular HTTP 栈（包括拦截器）的能力。
