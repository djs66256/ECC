# 组件样式 (Component Styling)

Angular 组件可以定义仅应用于其模板的样式，从而实现封装和模块化。

## 定义样式 (Defining Styles)

样式可以内联定义，也可以放在单独的文件中。

```ts
@Component({
  selector: 'app-photo',
  // Inline styles
  styles: `
    img {
      border-radius: 50%;
    }
  `,
  // OR external file
  styleUrl: 'photo.component.css',
})
export class Photo {}
```

## 视图封装 (View Encapsulation)

每个组件都有一个视图封装设置，用于确定样式的作用域范围。

| 模式                             | 行为                                                                        |
| :------------------------------- | :-------------------------------------------------------------------------- |
| `Emulated`（默认）               | 使用唯一的 HTML 属性将样式限定在组件内。全局样式仍可能渗透进来。            |
| `ShadowDom`                      | 使用浏览器原生的 Shadow DOM API 完全隔离样式。                                |
| `None`                           | 禁用封装。组件样式变为全局样式。                                            |
| `ExperimentalIsolatedShadowDom`  | 严格保证仅应用组件自身的样式。                                              |

### 使用方式

```ts
import { ViewEncapsulation } from '@angular/core';

@Component({
  ...,
  encapsulation: ViewEncapsulation.None,
})
export class GlobalStyled {}
```

## 特殊选择器 (Special Selectors)

### `:host`

定位到组件的宿主元素（即匹配组件选择器的元素）。

```css
:host {
  display: block;
  border: 1px solid black;
}
```

### `:host-context()`

根据宿主元素的祖先条件来定位宿主元素。

```css
/* 如果任意祖先元素含有 'theme-dark' 类，则应用此样式 */
:host-context(.theme-dark) {
  background-color: #333;
}
```

### `::ng-deep`

对特定规则禁用视图封装，使其能够"渗透"到子组件中。
**注意：Angular 团队强烈不鼓励使用 `::ng-deep`。** 支持它仅出于向后兼容的考虑。

## 模板中的样式 (Styles in Templates)

你可以在组件模板中直接使用 `<style>` 元素。视图封装规则仍然适用。

```html
<style>
  .dynamic-class {
    color: red;
  }
</style>
<div class="dynamic-class">Hello</div>
```

## 外部样式 (External Styles)

在 CSS 中使用 `<link>` 或 `@import` 被视为外部样式。**外部样式不受模拟视图封装 (Emulated View Encapsulation) 的影响。**
