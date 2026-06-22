---
translated_from: define-routes.md
translated_at: 2026-06-22
---

# 定义路由 (Define Routes)

路由是定义特定 URL 路径应渲染哪个组件的对象。

## 基本配置 (Basic Configuration)

在 `Routes` 数组中定义路由，并通过 `appConfig` 中的 `provideRouter` 提供它们。

```ts
// app.routes.ts
export const routes: Routes = [
  {path: '', component: HomePage},
  {path: 'admin', component: AdminPage},
];

// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes)],
};
```

## URL 路径 (URL Paths)

- **静态路径 (Static)**：匹配精确字符串（例如 `'admin'`）。
- **路由参数 (Route Parameters)**：以冒号为前缀的动态片段（例如 `'user/:id'`）。
- **通配符 (Wildcard)**：使用 `**` 匹配任意 URL。适用于"未找到"页面。**务必放在数组末尾。**

## 匹配策略 (Matching Strategy)

Angular 采用**先匹配优先 (first-match wins)** 策略。具体路由必须排在较宽泛的路由之前。

## 重定向 (Redirects)

使用 `redirectTo` 将一个路径指向另一个路径。

```ts
{ path: 'articles', redirectTo: '/blog' },
{ path: 'blog', component: Blog },
```

## 页面标题 (Page Titles)

为路由关联标题以提升可访问性。标题可以是静态的，也可以是动态的（通过 `ResolveFn` 或自定义的 `TitleStrategy`）。

```ts
{ path: 'home', component: Home, title: 'Home Page' }
```

## 路由数据与提供商 (Route Data and Providers)

- **静态数据 (Static Data)**：使用 `data` 属性附加元数据。
- **路由级提供商 (Route Providers)**：使用 `providers` 数组将依赖项限定在特定路由及其子路由范围内。

## 嵌套（子）路由 (Nested (Child) Routes)

使用 `children` 属性定义子视图。父组件必须包含 `<router-outlet />`。

```ts
{
  path: 'product/:id',
  component: Product,
  children: [
    { path: 'info', component: ProductInfo },
    { path: 'reviews', component: ProductReviews },
  ],
}
```
