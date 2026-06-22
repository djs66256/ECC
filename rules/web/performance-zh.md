> 此文件用 Web 特定的性能内容扩展了 [common/performance.md](../common/performance.md)。

# Web 性能规则 (Web Performance Rules)

## Core Web Vitals 目标

| 指标 (Metric) | 目标 (Target) |
|--------|--------|
| LCP | < 2.5 秒 |
| INP | < 200 毫秒 |
| CLS | < 0.1 |
| FCP | < 1.5 秒 |
| TBT | < 200 毫秒 |

## 打包预算 (Bundle Budget)

| 页面类型 (Page Type) | JS 预算 (gzipped) | CSS 预算 |
|-----------|---------------------|------------|
| 着陆页 (Landing page) | < 150kb | < 30kb |
| 应用页 (App page) | < 300kb | < 50kb |
| 微型站点 (Microsite) | < 80kb | < 15kb |

## 加载策略 (Loading Strategy)

1. 在合理的情况下内联首屏关键 CSS
2. 仅预加载主视觉图片和主要字体
3. 延迟非关键 CSS 或 JS
4. 动态导入重型库

```js
const gsapModule = await import('gsap');
const { ScrollTrigger } = await import('gsap/ScrollTrigger');
```

## 图片优化 (Image Optimization)

- 显式设置 `width` 和 `height`
- 仅主视觉媒体使用 `loading="eager"` 加 `fetchpriority="high"`
- 首屏以下资源使用 `loading="lazy"`
- 优先使用 AVIF 或 WebP 并附带回退方案
- 切勿提供远超出渲染尺寸的源图片

## 字体加载 (Font Loading)

- 最多使用两种字体族，除非有明确的例外情况
- `font-display: swap`
- 尽可能进行字体子集化
- 仅预加载真正关键的字重/样式

## 动画性能 (Animation Performance)

- 仅对合成器友好属性进行动画处理
- 谨慎使用 `will-change`，完成后及时移除
- 简单过渡优先使用 CSS
- JS 动效使用 `requestAnimationFrame` 或成熟的动画库
- 避免滚动处理程序频繁触发；使用 IntersectionObserver 或行为良好的库

## 性能检查清单 (Performance Checklist)

- [ ] 所有图片均具有显式尺寸
- [ ] 无意外的渲染阻塞资源
- [ ] 无动态内容引起的布局偏移
- [ ] 动效仅作用于合成器友好属性
- [ ] 第三方脚本以 async/defer 方式加载，且仅在必要时加载
