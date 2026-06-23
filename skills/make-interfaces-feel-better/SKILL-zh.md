---
name: make-interfaces-feel-better
description: 应用具体的设计工程细节，让界面感觉更加精致。在审阅或改进 UI 间距、排版、边框、阴影、动效、点击区域、图标、文本换行和交互状态时使用。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: community
---

# 让界面感觉更好 (Make Interfaces Feel Better)

使用此技能处理那些能累积成更精致界面的小型设计工程细节。

来源：从社区 PR #1659（由 `linus707` 提供）中抢救而来。

## 何时使用 (When to Use)

- 用户表示 UI 感觉不对劲、平淡、雷同、拥挤、跳跃或不完善。
- 你正在构建控件、卡片、列表、仪表板、导航、表单或工具栏。
- 组件需要 hover（悬停）、active（激活）、focus（聚焦）、enter（进入）、exit（退出）、loading（加载）或 empty（空）状态。
- 前端审阅需要具体的改进前后对比建议。

## 核心原则 (Core Principles)

### 同心圆角 (Concentric Radius)

对于相邻的嵌套圆角表面：

```text
outer radius = inner radius + padding
```

如果内边距较大，将各层视为独立表面，而非强行套用公式。关键在于视觉一致性，而非迷信公式。

### 光学对齐 (Optical Alignment)

几何居中对齐并不总是视觉居中对齐。图标按钮、播放三角形、箭头、星形及非对称图标通常需要细微偏移。尽量修正 SVG；否则通过像素级的 margin 或 padding 调整。

### 阴影与边框 (Shadows And Borders)

使用边框（borders）进行分离和焦点环。当卡片、按钮、下拉菜单或弹出面板需要深度感时，使用分层阴影。阴影应为透明且足够柔和，以适应不同背景。

### 文本换行 (Text Wrapping)

- 在标题和简短标题上使用 `text-wrap: balance`。
- 在中短长度的正文文本、说明文字、描述和列表项上使用 `text-wrap: pretty`。
- 长文、代码和预格式化内容避免使用上述两者。
- 对计数器、计时器、价格、表格以及其他动态变化的数字，使用 `font-variant-numeric: tabular-nums`。

### 字体平滑 (Font Smoothing)

在 macOS 上，当项目尚未设置时，在根布局上应用抗锯齿字体平滑：

```css
html {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
```

### 图片轮廓 (Image Outlines)

图片通常需要细微的内嵌轮廓，以避免其边缘与背景表面模糊在一起。

```css
img {
  outline: 1px solid rgba(0, 0, 0, 0.1);
  outline-offset: -1px;
}

@media (prefers-color-scheme: dark) {
  img {
    outline-color: rgba(255, 255, 255, 0.1);
  }
}
```

使用中性黑或白 alpha 轮廓。不要使用品牌色对图片轮廓进行着色。

### 动效 (Motion)

使用 CSS transitions（过渡动画）处理交互状态变化，因为当用户在动效过程中改变意图时，CSS transitions 可以重新定位目标。将关键帧动画（keyframes）保留给分阶段的一次性进入或加载序列。

好的动效默认值：

- Enter（进入）：结合透明度、微小的 `translateY`，并可选的模糊效果。
- Exit（退出）：比进入更短更轻，通常为 150ms。
- Press（按下）：触感按钮使用 `scale(0.96)`，并提供一种方式在动效造成干扰时禁用它。
- Icon swaps（图标切换）：使用透明度、缩放和模糊进行淡入淡出过渡，而非瞬间切换可见性。

### 过渡范围 (Transition Scope)

绝不使用 `transition: all`。指定发生变化的属性：

```css
.button {
  transition-property: transform, background-color, box-shadow;
  transition-duration: 150ms;
  transition-timing-function: ease-out;
}
```

仅对合成器友好的属性（如 `transform`、`opacity` 和 `filter`）使用 `will-change` 以解决首帧卡顿问题。绝不使用 `will-change: all`。

### 点击区域 (Hit Areas)

交互控件至少应有 40x40px 的点击区域，在布局允许时最好达到 44x44px。当可见图标较小时，可通过伪元素扩展，但不能让扩展后的点击区域相互重叠。

## 审阅输出 (Review Output)

在审阅 UI 精调时，以改进前后对照行的形式报告具体变更：

| 原则 (Principle) | 改进前 (Before) | 改进后 (After) |
| --- | --- | --- |
| 同心圆角 | 父子元素使用相同圆角 | 父元素圆角将内边距纳入计算 |
| 数字等宽 | 计数器随数字变化而移位 | 计数器使用 `tabular-nums` |
| 过渡范围 | `transition: all` | 显式指定过渡属性 |

当文件路径和属性在代码片段中不明显时，请附上相关信息。省略已检查但未修改的原则。

## 检查清单 (Checklist)

- 嵌套圆角元素在视觉上协调一致。
- 图标在视觉上居中对齐。
- 按钮、卡片和弹出面板因正确的原因使用了边框或阴影。
- 标题和短文本避免了别扭的换行。
- 动态数字使用等宽数字。
- 图片在需要的位置使用了中性轮廓。
- 进入和退出动画已拆分、柔和，并在适当情况下可被中断。
- 按钮具有触感激活状态，且动效不过度。
- `transition: all` 和 `will-change: all` 不存在。
- 小型控件仍有可用的点击区域。
