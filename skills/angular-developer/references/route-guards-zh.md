# 路由守卫 (Route Guards)

路由守卫控制用户是否可以导航进入或离开某个路由。

## 守卫类型 (Types of Guards)

- **`CanActivate`**：用户能否访问此路由？（例如，身份验证检查）
- **`CanActivateChild`**：用户能否访问此路由的子路由？
- **`CanDeactivate`**：用户能否离开此路由？（例如，未保存的更改）
- **`CanMatch`**：是否应考虑将该路由用于匹配？（例如，功能开关）。如果返回 `false`，路由器将继续检查其他路由。

## 创建守卫 (Creating a Guard)

从 Angular 15 开始，守卫通常是函数式的。

```ts
export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (authService.isLoggedIn()) {
    return true;
  }

  // 重定向到登录页
  return router.parseUrl('/login');
};
```

## 应用守卫 (Applying Guards)

将它们以数组形式添加到路由配置中。它们按顺序执行。

```ts
{
  path: 'admin',
  component: Admin,
  canActivate: [authGuard],
  canActivateChild: [adminChildGuard],
  canDeactivate: [unsavedChangesGuard]
}
```

## 返回值 (Return Values)

- `boolean`：返回 `true` 表示允许，`false` 表示阻止。
- `UrlTree` 或 `RedirectCommand`：重定向到不同的路由。
- `Observable` 或 `Promise`：解析为上述类型。

## 安全说明 (Security Note)

**客户端守卫不能替代服务器端安全措施。** 始终在服务器上验证权限。
