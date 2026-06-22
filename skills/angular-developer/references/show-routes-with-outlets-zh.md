# 展示带 Outlet 的路由 (Show Routes with Outlets)

`RouterOutlet` 指令是一个占位符，Angular 在其中渲染当前 URL 对应的组件。

## 基本用法

在模板中包含 `<router-outlet />`。Angular 会将路由组件作为紧跟 outlet 的兄弟元素插入。

```html
<app-header /> <router-outlet />
<!-- 路由内容将出现在此处 -->
<app-footer />
```

## 嵌套 Outlet

子路由需要在父组件的模板中有自己的 `<router-outlet />`。

```ts
// 父组件模板
<h1>设置</h1>
<router-outlet /> <!-- Profile 或 Security 等子组件在此渲染 -->
```

## 命名 Outlet（辅助路由）

页面可以拥有多个 outlet。为 outlet 指定 `name` 以精确匹配目标。默认名称为 `'primary'`。

```html
<router-outlet />
<!-- 主 outlet -->
<router-outlet name="sidebar" />
<!-- 辅助 outlet -->
```

在路由配置中定义 `outlet`：

```ts
{
  path: 'chat',
  component: Chat,
  outlet: 'sidebar'
}
```

## Outlet 生命周期事件

`RouterOutlet` 在组件变化时触发事件：

- `activate`：新组件实例化。
- `deactivate`：组件销毁。
- `attach` / `detach`：与 `RouteReuseStrategy` 配合使用。

```html
<router-outlet (activate)="onActivate($event)" />
```

## 通过 `routerOutletData` 传递数据

你可以使用 `routerOutletData` 输入属性将上下文数据传递给路由组件。目标组件通过 `ROUTER_OUTLET_DATA` 注入令牌以信号 (Signal) 形式访问这些数据。

```ts
// 在父组件中
<router-outlet [routerOutletData]="{ theme: 'dark' }" />

// 在路由组件中
outletData = inject(ROUTER_OUTLET_DATA) as Signal<{ theme: string }>;
```
