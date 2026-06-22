# 使用 `effect` 和 `afterRenderEffect` 的副作用

在 Angular 中，**effect（副作用）** 是一种操作，每当它所追踪的一个或多个 signal（信号）值发生变化时，就会执行。

## 何时使用 `effect`

Effect 旨在将 signal 状态同步到命令式的、非 signal 的 API。

**有效使用场景：**

- 记录分析数据（analytics）。
- 将状态同步到 `localStorage` 或 `sessionStorage`。
- 对 `<canvas>` 或第三方图表库执行自定义渲染。

**关键规则：不要使用 effect 来传播状态。**

如果你发现在 effect _内部_ 使用 `.set()` 或 `.update()` 来保持两个 signal 同步，那就错了。这会导致 `ExpressionChangedAfterItHasBeenChecked` 错误和无限循环。**始终使用 `computed()` 或 `linkedSignal()` 进行状态派生。**

## 基本用法

Effect 在变更检测过程中异步执行。它们至少会运行一次。

```ts
import { Component, signal, effect } from '@angular/core';

@Component({...})
export class Example {
  count = signal(0);

  constructor() {
    // Effect 必须在注入上下文中创建（例如构造函数）
    effect((onCleanup) => {
      console.log(`Count changed to ${this.count()}`);

      const timer = setTimeout(() => console.log('Timer finished'), 1000);

      // 清理函数在下一次执行前或销毁时运行
      onCleanup(() => clearTimeout(timer));
    });
  }
}
```

## 使用 `afterRenderEffect` 进行 DOM 操作

标准 `effect` 在 Angular 更新 DOM _之前_ 运行。如果需要根据 signal 变化手动检查或修改 DOM（例如集成第三方 UI 库），请使用 `afterRenderEffect`。

`afterRenderEffect` 在 Angular 完成 DOM 渲染后运行。

### 渲染阶段

为防止重排（强制布局抖动），`afterRenderEffect` 强制你将 DOM 读写操作划分为特定的阶段。

```ts
import { Component, afterRenderEffect, viewChild, ElementRef } from '@angular/core';

@Component({...})
export class Chart {
  canvas = viewChild.required<ElementRef>('canvas');

  constructor() {
    afterRenderEffect({
      // 1. 从 DOM 读取
      earlyRead: () => {
        return this.canvas().nativeElement.getBoundingClientRect().width;
      },
      // 2. 写入 DOM（接收前一阶段的结果）
      write: (width) => {
        // 切勿在 write 阶段从 DOM 读取数据
        setupChart(this.canvas().nativeElement, width);
      }
    });
  }
}
```

**可用阶段（按此顺序执行）：**

1. `earlyRead`
2. `write`（切勿在此读取）
3. `mixedReadWrite`（尽量避免）
4. `read`（切勿在此写入）

_注意：`afterRenderEffect` 仅在客户端运行，绝不会在服务端渲染（SSR）期间执行。_
