# 路由加载策略

Angular 支持两种主要的路由和组件加载策略，以平衡初始加载时间与导航响应速度。

## 预加载（Eager Loading）

组件被打包到初始 JavaScript 资源包中，立即可用。

```ts
{ path: 'home', component: Home }
```

- **优点**：无缝切换。
- **缺点**：增加初始包体积。

## 惰性加载（Lazy Loading）

组件或路由仅在用户导航到它们时被加载。这会创建独立的 JavaScript "块"。

### 惰性加载组件

使用 `loadComponent` 按需获取组件。

```ts
{
  path: 'admin',
  loadComponent: () => import('./admin/admin.component').then(m => m.AdminComponent)`,
}
```

### 惰性加载子路由

使用 `loadChildren` 获取一组路由。

```ts
{
  path: 'settings',
  loadChildren: () => import('./settings/settings.routes'),
}
```

## 注入上下文与惰性加载

加载函数在当前路由的**注入上下文（injection context）**中运行。这使得你可以调用 `inject()` 来做出上下文感知的加载决策。

```ts
{
  path: 'dashboard',
  loadComponent: () => {
    const flags = inject(FeatureFlags);
    return flags.isPremium
      ? import('./premium-dashboard')
      : import('./basic-dashboard');
  },
}
```

## 建议

- 主要着陆页面使用**预加载（Eager Loading）**。
- 其他所有功能区域使用**惰性加载（Lazy Loading）**，以保持初始包体积较小。
