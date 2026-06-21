> 此文件在 [common/performance.md](../common/performance.md) 基础上扩展了 Web 特有的性能内容。

# Web 性能规则

## Core Web Vitals 目标

| 指标 | 目标 |
|-----------|------|
| LCP | < 2.5 秒 |
| INP | < 200ms |
| CLS | < 0.1 |
| FCP | < 1.5 秒 |
| TBT | < 200ms |

## 打包预算

| 页面类型 | JS 预算（gzip 压缩后） | CSS 预算 |
|-------------|---------------------------|--------------|
| 落地页 | < 150kb | < 30kb |
| 应用页面 | < 300kb | < 50kb |
| 微型站点 | < 80kb | < 15kb |

## 加载策略

1. 在合理的情况下，将关键的首屏 CSS 内联化
2. 仅预加载 hero 图像和主要字体
3. 延迟加载非关键的 CSS 和 JS
4. 对重量级库进行动态导入

```js
const gsapModule = await import('gsap');
const { ScrollTrigger } = await import('gsap/ScrollTrigger');
```

## 图像优化

- 显式设置 `width` 和 `height`
- 仅对 hero 媒体使用 `loading="eager"` 和 `fetchpriority="high"`
- 对首屏以下的资源使用 `loading="lazy"`
- 优先使用 AVIF 或 WebP 并附带回退方案
- 不要提供远大于渲染尺寸的源图像

## 字体加载

- 除非有明确例外，字体家族不超过 2 种
- `font-display: swap`
- 尽可能进行子集化
- 仅预加载真正关键的字重/样式

## 动画性能

- 仅对合成器友好的属性进行动画
- `will-change` 应限定使用范围，并在完成后移除
- 简单过渡优先使用 CSS
- JS 动画使用 `requestAnimationFrame` 或成熟的动画库
- 避免滥用滚动处理函数，使用 IntersectionObserver 或行为良好的库

## 性能检查清单

- [ ] 所有图像均具有显式尺寸
- [ ] 无意外渲染阻塞资源
- [ ] 无动态内容导致的布局偏移
- [ ] 动画仅限于合成器友好的属性
- [ ] 第三方脚本以 async/defer 加载，且仅在必要时使用
