---
translated_from: route-animations.md
translated_at: 2026-06-22
---

# 路由过渡动画 (Route Transition Animations)

Angular 路由器支持浏览器的**视图过渡 API (View Transitions API)**，可在路由之间实现平滑的视觉过渡。

## 启用视图过渡 (Enabling View Transitions)

在路由器配置中添加 `withViewTransitions()`。

```ts
provideRouter(routes, withViewTransitions());
```

这是一种**渐进增强 (progressive enhancement)**。在不支持该 API 的浏览器中，路由器仍可正常工作，但不会有过渡动画。

## 工作原理 (How it Works)

1. 浏览器截取旧状态的截图。
2. 路由器更新 DOM（激活新组件）。
3. 浏览器截取新状态的截图。
4. 浏览器在两个状态之间运行动画。

## 使用 CSS 自定义 (Customizing with CSS)

过渡效果在**全局 CSS 文件**（而非组件作用域 CSS）中进行定制。

使用 `::view-transition-old()` 和 `::view-transition-new()` 伪元素。

```css
/* 示例：淡入淡出 + 滑动 */
::view-transition-old(root) {
  animation: 90ms cubic-bezier(0.4, 0, 1, 1) both fade-out;
}
::view-transition-new(root) {
  animation: 210ms cubic-bezier(0, 0, 0.2, 1) 90ms both fade-in;
}
```

## 高级控制 (Advanced Control)

使用 `onViewTransitionCreated` 来跳过过渡或根据导航上下文自定义行为。

```ts
withViewTransitions({
  onViewTransitionCreated: ({transition, from, to}) => {
    // 跳过特定路由的动画
    if (to.url === '/no-animation') {
      transition.skipTransition();
    }
  },
});
```

## 最佳实践 (Best Practices)

- **全局样式 (Global Styles)**：始终在 `styles.css` 中定义过渡动画，以避免视图封装问题。
- **视图过渡名称 (View Transition Names)**：为需要在路由间平滑过渡的元素（如标题图片）分配唯一的 `view-transition-name`。
