# 创建和使用服务 (Creating and Using Services)

Angular 中的服务是可复用的代码单元，负责处理多个组件或其他服务需要访问的数据获取、业务逻辑或状态管理。

## 创建服务 (Creating a Service)

你可以使用 Angular CLI 生成一个服务：

```bash
ng generate service my-data
```

或者手动创建一个 TypeScript 类并使用 `@Injectable()` 装饰器进行标注。

```ts
import {Injectable} from '@angular/core';

@Injectable({
  providedIn: 'root',
})
export class BasicDataStore {
  private data: string[] = [];

  addData(item: string): void {
    this.data.push(item);
  }

  getData(): string[] {
    return [...this.data];
  }
}
```

### `providedIn: 'root'` 选项

对于大多数服务，使用 `providedIn: 'root'` 是推荐的做法。它告诉 Angular：

- **创建单个实例（单例）**，供整个应用使用。
- **自动使其全局可用**，无需在任何 `providers` 数组中列出。
- **启用摇树优化 (tree-shaking)**，这意味着只有在实际注入该服务时，它才会被包含在最终的 JavaScript 打包文件中。

## 注入服务 (Injecting a Service)

创建服务后，你可以使用 `inject()` 函数将其注入到组件、指令或其他服务中。

### 注入到组件

```ts
import {Component, inject} from '@angular/core';
import {BasicDataStore} from './basic-data-store.service';

@Component({
  selector: 'app-example',
  template: `
    <div>
      <p>Data items: {{ dataStore.getData().length }}</p>
      <button (click)="dataStore.addData('New Item')">Add Item</button>
    </div>
  `,
})
export class Example {
  // 将服务作为类字段注入
  dataStore = inject(BasicDataStore);
}
```

### 注入到另一个服务

服务可以以完全相同的方式注入其他服务。

```ts
import {Injectable, inject} from '@angular/core';
import {AdvancedDataStore} from './advanced-data-store.service';

@Injectable({
  providedIn: 'root',
})
export class BasicDataStore {
  // 注入另一个服务
  private advancedDataStore = inject(AdvancedDataStore);

  private data: string[] = [];

  getData(): string[] {
    // 合并本服务与注入服务的数据
    return [...this.data, ...this.advancedDataStore.getData()];
  }
}
```

## 高级服务模式 (Advanced Service Patterns)

虽然 `providedIn: 'root'` 覆盖了大多数场景，但有时你可能需要：

- **组件特定的实例**：如果组件需要自己独立的服务实例，直接在组件的 `@Component({ providers: [MyService] })` 数组中提供它。
- **工厂提供者 (Factory providers)**：用于动态创建。
- **值提供者 (Value providers)**：用于注入配置对象。
