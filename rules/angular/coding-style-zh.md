---
paths:
  - "**/*.component.ts"
  - "**/*.component.html"
  - "**/*.service.ts"
  - "**/*.directive.ts"
  - "**/*.pipe.ts"
  - "**/*.guard.ts"
  - "**/*.resolver.ts"
  - "**/*.module.ts"
translated_from: coding-style.md
translated_at: 2026-06-22
---
# Angular 编码风格 (Angular Coding Style)

> 本文档在 [common/coding-style.md](../common/coding-style.md) 的基础上增加了 Angular 特定内容。

## 版本意识 (Version Awareness)

在编写代码前务必检查项目的 Angular 版本——不同版本之间的特性差异显著。运行 `ng version` 或查看 `package.json`。创建新项目时，除非用户指定，否则不要锁定版本。

生成或修改 Angular 代码后，始终运行 `ng build` 来在完成前捕获错误。

## 文件命名 (File Naming)

遵循 Angular CLI 约定——每个文件一个工件：

- `user-profile.component.ts` + `user-profile.component.html` + `user-profile.component.spec.ts`
- `user.service.ts`、`auth.guard.ts`、`date-format.pipe.ts`
- 功能目录：`features/users/`、`features/auth/`
- 使用 CLI 生成：`ng generate component features/users/user-card`

## 组件 (Components)

优先使用独立组件（standalone components，v17+ 默认）。所有新组件使用 `OnPush` 变更检测。

```typescript
@Component({
  selector: 'app-user-card',
  standalone: true,
  imports: [RouterModule],
  templateUrl: './user-card.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class UserCardComponent {
  user = input.required<User>();
  select = output<string>();
}
```

## 依赖注入 (Dependency Injection)

使用 `inject()` 而非构造函数注入。保持构造函数为空或完全移除。

```typescript
// 正确 (CORRECT)
@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);
  private router = inject(Router);
}

// 错误 (WRONG)：构造函数注入冗长且不利于 tree-shaking
constructor(private http: HttpClient, private router: Router) {}
```

对非类依赖使用 `InjectionToken`：

```typescript
const API_URL = new InjectionToken<string>('API_URL');

// 提供 (Provide):
{ provide: API_URL, useValue: 'https://api.example.com' }

// 消费 (Consume):
private apiUrl = inject(API_URL);
```

## Signals

### 核心基元 (Core Primitives)

```typescript
count = signal(0);
doubled = computed(() => this.count() * 2);

increment() {
  this.count.update(n => n + 1);
}
```

### `linkedSignal` — 可写派生状态 (Writable Derived State)

当某个 signal 需要在源数据变化时重置或自适应，同时又要支持独立写入时，使用 `linkedSignal`：

```typescript
selectedOption = linkedSignal(() => this.options()[0]);
// 当 options 变化时重置为第一个选项，但用户可覆盖
```

### `resource` — 将异步数据接入 Signals

使用 `resource()` 以响应式方式获取异步数据，无需手动管理订阅：

```typescript
userResource = resource({
  request: () => ({ id: this.userId() }),
  loader: ({ request }) => fetch(`/api/users/${request.id}`).then(r => r.json()),
});

// 访问：userResource.value()、userResource.isLoading()、userResource.error()
```

### `effect` 的使用 (Usage)

仅在需要响应 signal 变化而执行副作用时使用 `effect()`（如日志记录、第三方 DOM 操作）。切勿使用 effects 来同步 signals——应使用 `computed` 或 `linkedSignal` 代替。对于渲染后的 DOM 操作，请使用 `afterRenderEffect`。

```typescript
// 正确 (CORRECT)：副作用
effect(() => console.log('User changed:', this.user()));

// 错误 (WRONG)：应使用 computed 代替
effect(() => { this.fullName.set(`${this.first()} ${this.last()}`); });
```

## 模板 (Templates)

使用 v17+ 块语法。始终在 `@for` 中提供 `track`：

```html
@for (item of items(); track item.id) {
  <app-item [item]="item" />
}

@if (isLoading()) {
  <app-spinner />
} @else if (error()) {
  <app-error [message]="error()" />
} @else {
  <app-content [data]="data()" />
}
```

模板中不应包含简单条件以外的逻辑——将其移至组件方法或管道中。

## 表单 (Forms)

选择与项目现有方式匹配的表单策略：

- **Signal Forms**（v21+）：v21+ 新项目首选。基于 signal 的表单状态管理。
- **Reactive Forms**：`FormBuilder` + `FormGroup` + `FormControl`。适用于具有动态验证的复杂表单。
- **Template-Driven Forms**：`ngModel`。仅适用于简单表单。

```typescript
// Reactive Forms — 大多数应用的标准做法
export class LoginComponent {
  private fb = inject(FormBuilder);

  form = this.fb.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(8)]],
  });

  submit() {
    if (this.form.valid) {
      // 使用 this.form.value
    }
  }
}
```

## 组件样式 (Component Styles)

使用组件级样式搭配 `ViewEncapsulation.Emulated`（默认）。除非构建需要有意让样式泄漏的设计系统，否则避免使用 `ViewEncapsulation.None`。

- 将样式限定在组件范围内——不要在组件样式表中使用全局类名
- 使用 `:host` 设置宿主元素样式
- 优先使用 CSS 自定义属性来实现可主题化的值

## 变更检测 (Change Detection)

- 所有新组件默认使用 `ChangeDetectionStrategy.OnPush`
- Signals 和 `async` 管道会自动处理检测——避免使用 `markForCheck()` 和 `detectChanges()`
- 使用 OnPush 时，切勿原地修改 `@Input()` 对象
