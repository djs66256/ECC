# 注入上下文 (Injection Context)

`inject()` 函数只能在代码于**注入上下文 (injection context)** 中执行时使用。

## 注入上下文在哪些地方可用？

在以下场景中，注入上下文是自动可用的：

1. 由 DI 实例化的类（`@Injectable`、`@Component`、`@Directive`、`@Pipe`）的**字段初始化器 (Field initializers)**。
2. 由 DI 实例化的类的**构造函数 (Constructors)**。
3. 在 `useFactory` 或 `InjectionToken` 配置中指定的**工厂函数 (Factory functions)**。
4. 由 Angular 执行的**函数式 API (Functional APIs)**（例如，函数式路由守卫、解析器、拦截器）。

```ts
@Component({...})
export class Example {
  // Valid: Field initializer
  private router = inject(Router);

  constructor() {
    // Valid: Constructor
    const http = inject(HttpClient);
  }

  onClick() {
    // Invalid: Not an injection context
    // const auth = inject(AuthService);
  }
}
```

## `runInInjectionContext`

如果需要在注入上下文中执行函数（通常用于动态组件创建或测试），请使用 `runInInjectionContext`。这需要访问一个现有的注入器（如 `EnvironmentInjector` 或 `Injector`）。

```ts
import {Injectable, inject, EnvironmentInjector, runInInjectionContext} from '@angular/core';

@Injectable({providedIn: 'root'})
export class MyService {
  private injector = inject(EnvironmentInjector);

  doSomethingDynamic() {
    runInInjectionContext(this.injector, () => {
      // Now valid to use inject() here
      const router = inject(Router);
    });
  }
}
```

## `assertInInjectionContext`

在工具函数中使用 `assertInInjectionContext` 来确保它们从有效的上下文中被调用。如果不是，它会抛出一个明确的错误。

```ts
import {assertInInjectionContext, inject, ElementRef} from '@angular/core';

export function injectNativeElement<T extends Element>(): T {
  assertInInjectionContext(injectNativeElement);
  return inject(ElementRef).nativeElement;
}
```
