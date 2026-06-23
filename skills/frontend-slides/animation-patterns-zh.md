# 动画模式参考 (Animation Patterns Reference)

在生成演示文稿时使用此参考。将动画与预期感觉相匹配。

## 效果与感觉对照指南 (Effect-to-Feeling Guide)

| 感觉 | 动画 | 视觉提示 |
|---------|-----------|-------------|
| **戏剧性 / 电影感 (Dramatic/Cinematic)** | 慢速淡入（1-1.5s），大规模过渡（0.9 到 1），视差滚动 (parallax scrolling) | 深色背景，聚光灯效果，全出血图像 (full-bleed images) |
| **科技感 / 未来感 (Techy/Futuristic)** | 霓虹辉光（box-shadow），故障/乱码文字 (glitch/scramble text)，网格揭示 (grid reveals) | 粒子系统 (particle systems，canvas)，网格图案 (grid patterns)，等宽字体 (monospace accents)，青色/品红/电光蓝 (cyan/magenta/electric blue) |
| **俏皮 / 友好 (Playful/Friendly)** | 弹跳缓动 (bouncy easing，弹簧物理)，浮动/摇摆 (floating/bobbing) | 圆角，柔和/明亮色彩，手绘元素 |
| **专业 / 商务 (Professional/Corporate)** | 微妙快速动画（200-300ms），干净幻灯片 | 海军蓝/石板灰/炭灰 (navy/slate/charcoal)，精确间距，数据可视化 (data visualization) 为主 |
| **冷静 / 极简 (Calm/Minimal)** | 极慢微妙运动，柔和淡入 | 大留白 (high whitespace)，柔和调色板 (muted palette)，衬线字体 (serif typography)，宽松内边距 (generous padding) |
| **编辑 / 杂志 (Editorial/Magazine)** | 交错文字揭示 (staggered text reveals)，图文呼应 (image-text interplay) | 强烈层级排版 (strong type hierarchy)，引用框 (pull quotes)，打破网格布局 (grid-breaking layouts)，衬线标题 + 无衬线正文 |

## 入场动画 (Entrance Animations)

```css
/* Fade + Slide Up (most versatile) */
.reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.6s var(--ease-out-expo),
                transform 0.6s var(--ease-out-expo);
}
.visible .reveal {
    opacity: 1;
    transform: translateY(0);
}

/* Scale In */
.reveal-scale {
    opacity: 0;
    transform: scale(0.9);
    transition: opacity 0.6s, transform 0.6s var(--ease-out-expo);
}
.visible .reveal-scale {
    opacity: 1;
    transform: scale(1);
}

/* Slide from Left */
.reveal-left {
    opacity: 0;
    transform: translateX(-50px);
    transition: opacity 0.6s, transform 0.6s var(--ease-out-expo);
}
.visible .reveal-left {
    opacity: 1;
    transform: translateX(0);
}

/* Blur In */
.reveal-blur {
    opacity: 0;
    filter: blur(10px);
    transition: opacity 0.8s, filter 0.8s var(--ease-out-expo);
}
.visible .reveal-blur {
    opacity: 1;
    filter: blur(0);
}
```

## 背景效果 (Background Effects)

```css
/* Gradient Mesh — layered radial gradients for depth */
.gradient-bg {
    background:
        radial-gradient(ellipse at 20% 80%, rgba(120, 0, 255, 0.3) 0%, transparent 50%),
        radial-gradient(ellipse at 80% 20%, rgba(0, 255, 200, 0.2) 0%, transparent 50%),
        var(--bg-primary);
}

/* Noise Texture — inline SVG for grain */
.noise-bg {
    background-image: url("data:image/svg+xml,..."); /* Inline SVG noise */
}

/* Grid Pattern — subtle structural lines */
.grid-bg {
    background-image:
        linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px);
    background-size: 50px 50px;
}
```

## 交互效果 (Interactive Effects)

```javascript
/* 3D Tilt on Hover — adds depth to cards/panels */
class TiltEffect {
    constructor(element) {
        this.element = element;
        this.element.style.transformStyle = 'preserve-3d';
        this.element.style.perspective = '1000px';

        this.element.addEventListener('mousemove', (e) => {
            const rect = this.element.getBoundingClientRect();
            const x = (e.clientX - rect.left) / rect.width - 0.5;
            const y = (e.clientY - rect.top) / rect.height - 0.5;
            this.element.style.transform = `rotateY(${x * 10}deg) rotateX(${-y * 10}deg)`;
        });

        this.element.addEventListener('mouseleave', () => {
            this.element.style.transform = 'rotateY(0) rotateX(0)';
        });
    }
}
```

## 故障排查 (Troubleshooting)

| 问题 | 修复 |
|---------|-----|
| 字体未加载 (Fonts not loading) | 检查 Fontshare/Google Fonts URL；确保 CSS 中字体名称匹配 |
| 动画未触发 (Animations not running) | 验证 Intersection Observer 是否运行；检查 `.visible` 类是否已添加 |
| 滚动吸附 (scroll snap) 不起作用 | 确保在 html 上设置了 `scroll-snap-type: y mandatory`；每个幻灯片需要 `scroll-snap-align: start` |
| 移动端问题 (Mobile issues) | 在 768px 断点处禁用重效果；测试触摸事件；减少粒子数量 |
| 性能问题 (Performance issues) | 谨慎使用 `will-change`；优先使用 `transform`/`opacity` 动画；节流 (throttle) 滚动处理函数 |
