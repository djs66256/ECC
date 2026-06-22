# 导航到路由 (Navigate to Routes)

Angular 提供了声明式和编程式两种在路由之间导航的方式。

## 声明式导航 (`RouterLink`)

在锚点元素上使用 `RouterLink` 指令。

```ts
import {RouterLink, RouterLinkActive} from '@angular/router';

@Component({
  imports: [RouterLink, RouterLinkActive],
  template: `
    <nav>
      <a routerLink="/dashboard" routerLinkActive="active-link">Dashboard</a>
      <a [routerLink]="['/user', userId]">Profile</a>
    </nav>
  `,
})
export class Nav {
  userId = '123';
}
```

- **绝对路径 (Absolute Paths)**: 以 `/` 开头（例如 `/settings`）。
- **相对路径 (Relative Paths)**: 不以 `/` 开头。使用 `../` 向上级导航。

## 编程式导航 (`Router`)

注入 `Router` 服务，通过 TypeScript 代码进行导航。

### `router.navigate()`

使用命令数组进行导航。

```ts
private router = inject(Router);
private route = inject(ActivatedRoute);

// 标准导航
this.router.navigate(['/profile']);

// 带参数
this.router.navigate(['/search'], {
  queryParams: { q: 'angular' },
  fragment: 'results'
});

// 相对导航
this.router.navigate(['edit'], { relativeTo: this.route });
```

### `router.navigateByUrl()`

使用字符串路径。适用于绝对导航或完整 URL。

```ts
this.router.navigateByUrl('/products/123?view=details');

// 替换当前历史记录条目
this.router.navigateByUrl('/login', {replaceUrl: true});
```

## URL 参数

- **路由参数 (Route Params)**: 路径的一部分（例如 `/user/123`）。
- **查询参数 (Query Params)**: 位于 `?` 之后（例如 `/search?q=query`）。
- **矩阵参数 (Matrix Params)**: 作用域限定于某个路径段（例如 `/products;category=books`）。
