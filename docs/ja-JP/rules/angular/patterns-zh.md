---
paths:
  - "**/*.component.ts"
  - "**/*.component.html"
  - "**/*.service.ts"
  - "**/*.store.ts"
  - "**/*.routes.ts"
translated_from: patterns.md
translated_at: 2026-06-21
---
# Angular 模式 (Angular Patterns)

> 此文件扩展了 [common/patterns.md](../common/patterns.md) 中 Angular 特定的内容。

## Smart / Dumb 组件分离

Smart（容器）组件负责数据获取和状态管理。Dumb（展示）组件仅接收输入和发出输出，不注入服务。

```typescript
// Smart — 拥有数据
@Component({ standalone: true, changeDetection: ChangeDetectionStrategy.OnPush })
export class UserPageComponent {
  private userService = inject(UserService);
  user = toSignal(this.userService.getUser(this.userId));
}
```

```html
<!-- Dumb — 纯展示 -->
<app-user-card [user]="user()" (select)="onSelect($event)" />
```

## 服务层 (Service Layer)

服务拥有所有的数据访问和业务逻辑。组件仅负责委托 — 不要在组件中放置 `HttpClient`。

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }
}
```

## 使用 `resource` 进行异步数据

对于响应式异步获取，请使用 `resource()`。在简单数据加载场景中，优先于手动的 RxJS 管道：

```typescript
export class UserDetailComponent {
  userId = input.required<string>();

  userResource = resource({
    request: () => ({ id: this.userId() }),
    loader: ({ request }) =>
      firstValueFrom(inject(UserService).getUser(request.id)),
  });
}
```

状态访问：`userResource.value()`、`userResource.isLoading()`、`userResource.error()`、`userResource.reload()`。

## 信号状态模式 (Signal State Pattern)

```typescript
// 本地可变状态
count = signal(0);

// 派生状态（不复制）
doubled = computed(() => this.count() * 2);

// 随源数据重置的可写派生状态
selectedItem = linkedSignal(() => this.items()[0]);

// 从 Observable 到信号的桥接
users = toSignal(this.userService.getUsers(), { initialValue: [] });
```

不要将派生值存储到另一个信号中 — 请使用 `computed`。不要使用 `effect` 同步信号 — 请使用 `computed` 或 `linkedSignal`。

## 订阅清理 (Subscription Cleanup)

所有手动订阅请使用 `takeUntilDestroyed()`。新代码中不要使用手动的 `ngOnDestroy` + `Subject` + `takeUntil`。

```typescript
export class UserComponent {
  private destroyRef = inject(DestroyRef);

  ngOnInit() {
    this.userService.updates$
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe(update => this.handleUpdate(update));
  }
}
```

## 路由 (Routing)

### 路由定义

```typescript
// app.routes.ts
export const routes: Routes = [
  { path: '', component: HomeComponent },
  {
    path: 'admin',
    canMatch: [authGuard],           // CanMatch 可防止块本身被加载
    loadChildren: () => import('./admin/admin.routes').then(m => m.ADMIN_ROUTES),
  },
  {
    path: 'users/:id',
    resolve: { user: userResolver },
    component: UserDetailComponent,
  },
];
```

- 对未认证用户阻止加载路由模块时，优先使用 `canMatch` 而非 `canActivate`
- 所有功能模块通过 `loadChildren` 进行懒加载
- 使用 `resolve` 预取数据，避免组件内出现加载状态

### 函数式守卫

```typescript
export const authGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  return auth.isAuthenticated()
    ? true
    : inject(Router).createUrlTree(['/login']);
};
```

### 数据解析器 (Data Resolver)

```typescript
export const userResolver: ResolveFn<User> = (route) => {
  return inject(UserService).getUser(route.paramMap.get('id')!);
};
```

### 视图过渡 (View Transition)

使用 View Transitions API 实现平滑路由过渡：

```typescript
// app.config.ts
provideRouter(routes, withViewTransitions())
```

## 依赖注入模式 (Dependency Injection Patterns)

### 作用域提供者 (Scoped Provider)

当服务不应为单例时，在组件或路由级别提供：

```typescript
@Component({
  providers: [UserEditService],   // 限定在此组件子树中
})
export class UserEditComponent {}
```

### `InjectionToken`

```typescript
export const CONFIG = new InjectionToken<AppConfig>('APP_CONFIG');

// 在提供者中:
{ provide: CONFIG, useValue: appConfig }
{ provide: CONFIG, useFactory: () => loadConfig(), deps: [] }

// 使用:
private config = inject(CONFIG);
```

### `viewProviders` 与 `providers`

- `providers`: 对组件及其所有内容子元素可用
- `viewProviders`: 仅在组件自身的视图中可用（投影内容不可用）

## HTTP 拦截器 (HTTP Interceptor)

使用函数式拦截器（v15+）处理认证、错误处理和重试：

```typescript
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).token();
  if (!token) return next(req);
  return next(req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }));
};
```

在 `app.config.ts` 中注册：

```typescript
provideHttpClient(withInterceptors([authInterceptor, errorInterceptor]))
```

## RxJS 操作符 (RxJS Operators)

- `switchMap` — 搜索、导航（取消前一个请求）
- `mergeMap` — 独立的并行请求
- `exhaustMap` — 表单提交（完成前忽略）
- 始终使用 `catchError` 处理错误 — 不要让流隐式终止

```typescript
search$ = this.query$.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(q => this.service.search(q).pipe(catchError(() => of([])))),
);
```

## 表单 (Forms)

请与项目现有的表单策略保持一致。v21+ 的新应用优先使用信号表单 (Signal Forms)。

```typescript
// Reactive Forms — 复杂表单的标准
export class UserFormComponent {
  private fb = inject(FormBuilder);

  form = this.fb.group({
    name: ['', Validators.required],
    email: ['', [Validators.required, Validators.email]],
  });
}
```

## 渲染策略 (Rendering Strategies)

- **CSR**（默认）：标准 SPA
- **SSR + 水合 (Hydration)**: `ng add @angular/ssr` — 改善 FCP 和 SEO
- **SSG（预渲染）**: 为内容密集型路由在构建时生成静态页面

使用 SSR 时，不要直接使用 `window`、`document`、`localStorage` — 请使用 `isPlatformBrowser` 或 `DOCUMENT` 令牌。

## 可访问性 (Accessibility)

使用 Angular CDK 构建无头且可访问的组件（Accordion、Listbox、Combobox、Menu、Tabs、Toolbar、Tree、Grid）。不要手动管理 ARIA 属性，而是应用样式：

```css
[aria-selected="true"] { background: var(--color-selected); }
```

## 技能参考 (Skill Reference)

有关信号、表单、路由、DI、SSR 和可访问性模式的详细指导，请参考技能：`angular-developer`。
