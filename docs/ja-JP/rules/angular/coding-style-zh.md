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
translated_at: 2026-06-21
---
# Angular 编码风格

> 此文件对 [common/coding-style.md](../common/coding-style.md) 进行了 Angular 特定内容的扩展。

## 版本确认

在编写代码之前，请务必确认项目的 Angular 版本 — 不同版本之间的功能差异很大。运行 `ng version` 或检查 `package.json`。如果创建新项目，除非用户指定，否则不要固定版本。

生成或修改 Angular 代码后，在完成之前务必运行 `ng build` 以检测错误。

## 文件命名

遵循 Angular CLI 的约定，每个文件放置一个成果物（artifact）:

- `user-profile.component.ts` + `user-profile.component.html` + `user-profile.component.spec.ts`
- `user.service.ts`、`auth.guard.ts`、`date-format.pipe.ts`
- 功能文件夹: `features/users/`、`features/auth/`
- CLI 生成: `ng generate component features/users/user-card`

## 组件

优先使用独立组件（standalone component，v17+ 默认）。所有新组件均应使用 `OnPush` 变更检测。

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

## 依赖注入

优先使用 `inject()` 而非构造函数注入。构造函数应保持为空或完全删除。

```typescript
// 正确
@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);
  private router = inject(Router);
}

// 错误: 构造函数注入冗长且不利于 tree-shaking
constructor(private http: HttpClient, private router: Router) {}
```

对于非类依赖，请使用 `InjectionToken`:

```typescript
const API_URL = new InjectionToken<string>('API_URL');

// 提供:
{ provide: API_URL, useValue: 'https://api.example.com' }

// 使用:
private apiUrl = inject(API_URL);
```

## Signal

### 基本原语

```typescript
count = signal(0);
doubled = computed(() => this.count() * 2);

increment() {
  this.count.update(n => n + 1);
}
```

### `linkedSignal` — 可写派生状态

当信号需要在源变更时重置或自适应，但又能独立写入时，请使用 `linkedSignal`:

```typescript
selectedOption = linkedSignal(() => this.options()[0]);
// options 变更时重置为第一个选项，但用户可以覆盖该值
```

### `resource` — 将异步数据转换为 Signal

使用 `resource()` 无需手动订阅即可响应式地获取异步数据:

```typescript
userResource = resource({
  request: () => ({ id: this.userId() }),
  loader: ({ request }) => fetch(`/api/users/${request.id}`).then(r => r.json()),
});

// 访问: userResource.value(), userResource.isLoading(), userResource.error()
```

### `effect` 的使用方法

`effect()` 仅应用于需要对 Signal 变更作出响应的副作用（日志记录、第三方 DOM 操作）。不要使用 effect 来同步 Signal — 应改用 `computed` 或 `linkedSignal`。渲染后的 DOM 操作请使用 `afterRenderEffect`。

```typescript
// 正确: 副作用
effect(() => console.log('User changed:', this.user()));

// 错误: 应改用 computed
effect(() => { this.fullName.set(`${this.first()} ${this.last()}`); });
```

## 模板

使用 v17+ 的块语法。`@for` 中必须指定 `track`:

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

模板中的逻辑应保持为简单表达式，复杂逻辑应移至组件方法或 pipe 中。

## 表单

根据项目现有方法选择合适的表单策略:

- **Signal Forms**（v21+）: 推荐用于 v21+ 的新项目。基于 Signal 的表单状态管理。
- **Reactive Forms**: `FormBuilder` + `FormGroup` + `FormControl`。适合具有动态验证的复杂表单。
- **Template-Driven Forms**: `ngModel`。仅适用于简单表单。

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

## 组件样式

使用组件级别样式并采用 `ViewEncapsulation.Emulated`（默认）。除非有意构建样式泄漏的设计系统，否则避免使用 `ViewEncapsulation.None`。

- 样式应限定在组件范围内，不在组件样式表中使用全局类名
- 使用 `:host` 为宿主元素设置样式
- 优先使用 CSS 自定义属性（custom properties）实现可主题化的值

## 变更检测

- 所有新组件默认使用 `ChangeDetectionStrategy.OnPush`
- Signal 和 `async` pipe 会自动处理变更检测 — 避免使用 `markForCheck()` 和 `detectChanges()`
- 使用 OnPush 时，不要原地修改 `@Input()` 对象
