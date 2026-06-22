---
paths:
  - "**/*.component.ts"
  - "**/*.component.html"
  - "**/*.service.ts"
  - "**/*.store.ts"
  - "**/*.routes.ts"
translated_from: patterns.md
translated_at: 2026-06-22
---
# Angular 模式 (Angular Patterns)

> 本文件使用 Angular 特定内容扩展了 [common/patterns.md](../common/patterns.md)。

## 智能组件 / 哑组件分离 (Smart / Dumb Component Split)

智能（容器）组件负责数据获取和状态管理。哑（展示）组件仅接收输入和触发输出——不进行服务注入 (service injection)。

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

服务 (Service) 拥有所有数据访问和业务逻辑。组件进行委托——组件中不使用 `HttpClient`。

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }
}
```

## 使用 `resource` 进行异步数据管理

使用 `resource()` 进行响应式异步获取。对于简单数据加载，优先于手动 RxJS 管道 (pipeline)：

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

访问状态：`userResource.value()`、`userResource.isLoading()`、`userResource.error()`、`userResource.reload()`。

## 信号状态模式 (Signal State Patterns)

```typescript
// 本地可变状态
count = signal(0);

// 派生状态（绝不重复）
doubled = computed(() => this.count() * 2);

// 随源数据重置的可写派生状态
selectedItem = linkedSignal(() => this.items()[0]);

// 桥接 Observable 到 signal
users = toSignal(this.userService.getUsers(), { initialValue: [] });
```

绝不要将派生值存储在独立的 signal 中——应使用 `computed`。绝不要使用 `effect` 来同步 signal——应使用 `computed` 或 `linkedSignal`。

## 订阅清理 (Subscription Cleanup)

对所有手动订阅使用 `takeUntilDestroyed()`。在新代码中绝不要使用手动 `ngOnDestroy` + `Subject` + `takeUntil`。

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

### 路由定义 (Route Definition)

```typescript
// app.routes.ts
export const routes: Routes = [
  { path: '', component: HomeComponent },
  {
    path: 'admin',
    canMatch: [authGuard],           // CanMatch 防止完全加载模块块
    loadChildren: () => import('./admin/admin.routes').then(m => m.ADMIN_ROUTES),
  },
  {
    path: 'users/:id',
    resolve: { user: userResolver },
    component: UserDetailComponent,
  },
];
```

- 当未经授权的用户不应加载路由模块时，优先使用 `canMatch` 而非 `canActivate`
- 使用 `loadChildren` 懒加载所有功能模块
- 使用 `resolve` 预取数据，避免组件中出现加载状态

### 函数式守卫 (Functional Guards)

```typescript
export const authGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  return auth.isAuthenticated()
    ? true
    : inject(Router).createUrlTree(['/login']);
};
```

### 数据解析器 (Data Resolvers)

```typescript
export const userResolver: ResolveFn<User> = (route) => {
  return inject(UserService).getUser(route.paramMap.get('id')!);
};
```

### 视图过渡 (View Transitions)

使用视图过渡 API (View Transitions API) 实现平滑的路由过渡：

```typescript
// app.config.ts
provideRouter(routes, withViewTransitions())
```

## 依赖注入模式 (Dependency Injection Patterns)

### 作用域内提供者 (Scoped Providers)

在组件或路由层级提供服务，使其不应成为单例 (singleton)：

```typescript
@Component({
  providers: [UserEditService],   // 作用域限定于此组件子树
})
export class UserEditComponent {}
```

### `InjectionToken`

```typescript
export const CONFIG = new InjectionToken<AppConfig>('APP_CONFIG');

// 在提供者中：
{ provide: CONFIG, useValue: appConfig }
{ provide: CONFIG, useFactory: () => loadConfig(), deps: [] }

// 消费：
private config = inject(CONFIG);
```

### `viewProviders` 与 `providers` 的区别

- `providers`：对组件及其所有内容子节点可用
- `viewProviders`：仅对组件自身的视图可用（不包括投影内容）

## HTTP 拦截器 (HTTP Interceptors)

使用函数式拦截器 (v15+) 处理认证、错误处理和重试：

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

- `switchMap` — 搜索、导航（取消前一个）
- `mergeMap` — 独立的并行请求
- `exhaustMap` — 表单提交（忽略直至完成）
- 始终使用 `catchError` 处理错误——绝不让流 (stream) 无声消亡

```typescript
search$ = this.query$.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(q => this.service.search(q).pipe(catchError(() => of([])))),
);
```

## 表单 (Forms)

与项目现有表单策略保持一致。对于新的 v21+ 应用，优先使用 signal 表单 (signal forms)。

```typescript
// 响应式表单 (Reactive Forms) — 复杂表单的标准方式
export class UserFormComponent {
  private fb = inject(FormBuilder);

  form = this.fb.group({
    name: ['', Validators.required],
    email: ['', [Validators.required, Validators.email]],
  });
}
```

## 渲染策略 (Rendering Strategies)

- **CSR**（默认）：标准单页应用 (SPA)
- **SSR + 水合 (Hydration)**：`ng add @angular/ssr` — 改善首次内容绘制 (FCP) 和 SEO
- **SSG（预渲染）**：构建时生成内容密集型路由的静态页面

使用 SSR 时，避免直接使用 `window`、`document`、`localStorage`——应使用 `isPlatformBrowser` 或 `DOCUMENT` 令牌 (token)。

## 无障碍 (Accessibility)

使用 Angular CDK 构建无样式、可访问的组件（Accordion、Listbox、Combobox、Menu、Tabs、Toolbar、Tree、Grid）。设置 ARIA 属性样式而非手动管理它们：

```css
[aria-selected="true"] { background: var(--color-selected); }
```

## 技能参考 (Skill Reference)

关于 signal、表单、路由、依赖注入、SSR 和无障碍模式的深入指导，请参阅技能：`angular-developer`。
