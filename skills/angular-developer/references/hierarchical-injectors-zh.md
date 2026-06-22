# 层次化注入器 (Hierarchical Injectors)

Angular 的依赖注入系统是层次化的，这意味着服务可以限定在应用的不同层级中。

## 注入器层级类型 (Types of Injector Hierarchies)

1. **`EnvironmentInjector`（环境注入器）层级**：通过 `@Injectable({ providedIn: 'root' })` 或在引导时通过 `ApplicationConfig.providers` 配置。这些是全局单例。
2. **`ElementInjector`（元素注入器）层级**：在每个 DOM 元素上隐式创建。通过在 `@Component()` 或 `@Directive()` 的 `providers` 或 `viewProviders` 数组中配置。

## 解析规则 (Resolution Rules)

当请求依赖时，Angular 分两个阶段进行解析：

1. 它从请求的组件/指令开始，沿着 **`ElementInjector`** 树向上搜索，直至根元素。
2. 如果未找到，则搜索 **`EnvironmentInjector`** 树，从最近的环注入器开始向上直到根。
3. 如果仍未找到，则抛出错误（除非标记为 optional）。

## 解析修饰符 (Resolution Modifiers)

你可以使用 `inject()` 中的选项对象来改变 Angular 查找依赖的方式：

- **`optional`**：如果未找到依赖，返回 `null` 而不是抛出错误。
- **`self`**：仅检查当前的 `ElementInjector`，不向父级树查找。
- **`skipSelf`**：跳过当前元素，从父级 `ElementInjector` 开始搜索。
- **`host`**：到达宿主组件的视图边界时停止搜索。

```ts
@Component({...})
export class Example {
  // Returns null if not found instead of crashing
  optionalService = inject(MyService, { optional: true });

  // Skips this component's providers, looks at parent
  parentService = inject(ParentService, { skipSelf: true });
}
```

## `providers` 与 `viewProviders` 对比 (`providers` vs `viewProviders`)

在组件级别提供服务时：

- **`providers`**：该服务对组件、其视图（模板）以及任何**投影内容**（`<ng-content>`）可用。
- **`viewProviders`**：该服务对组件及其视图可用，但**不对**投影内容可用。使用此选项可将服务与消费者传入的内容隔离开来。
