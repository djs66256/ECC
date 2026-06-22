# 使用 `linkedSignal` 管理依赖状态

`linkedSignal` 函数允许你创建与其他状态内在关联的可写状态。它非常适合那些需要从输入或其他信号派生默认值，但用户仍可独立修改的状态。

如果源状态发生变化，`linkedSignal` 会重置为新的计算值。

## 基本用法

当只需要基于源重新计算时，传入一个计算函数。`linkedSignal` 的工作方式类似于 `computed`，但生成的信号是可写的（你可以对其调用 `.set()` 或 `.update()`）。

```ts
import { Component, signal, linkedSignal } from '@angular/core';

@Component({...})
export class ShippingMethodPicker {
  shippingOptions = signal(['Ground', 'Air', 'Sea']);

  // 默认值为第一个选项。
  // 如果 shippingOptions 发生变化，selectedOption 会重置为新的第一个选项。
  selectedOption = linkedSignal(() => this.shippingOptions()[0]);

  changeShipping(index: number) {
    // 我们仍然可以手动更新这个信号！
    this.selectedOption.set(this.shippingOptions()[index]);
  }
}
```

## 高级用法：考虑先前状态

有时，当源状态发生变化时，如果用户的手动选择仍然有效，你可能希望保留它。为此，可以使用对象语法提供 `source` 和 `computation`。

`computation` 函数接收源的新值以及一个 `previous` 对象，该对象包含先前的源值和先前的 `linkedSignal` 值。

```ts
interface ShippingMethod { id: number; name: string; }

@Component({...})
export class ShippingMethodPicker {
  shippingOptions = signal<ShippingMethod[]>([
    {id: 0, name: 'Ground'}, {id: 1, name: 'Air'}, {id: 2, name: 'Sea'}
  ]);

  selectedOption = linkedSignal<ShippingMethod[], ShippingMethod>({
    source: this.shippingOptions,
    computation: (newOptions, previous) => {
      // 如果新加载的选项中仍然包含用户先前选择的选项，则保持选中状态。
      // 否则，重置为第一个选项。
      return newOptions.find(opt => opt.id === previous?.value.id) ?? newOptions[0];
    }
  });
}
```

### 何时使用 `linkedSignal`、`computed` 和 `effect`

- 使用 `computed`：当状态**严格**从其他状态派生且不应手动更新时。
- 使用 `linkedSignal`：当状态从其他状态派生，但用户**必须**能够覆盖或手动更新时。
- **切勿**使用 `effect` 将一个状态同步到另一个状态。这是一种反模式。请改用 `computed` 或 `linkedSignal`。
