# 样式预设参考 (Style Presets Reference)

`frontend-slides` 的精选视觉样式。

使用此文件可参考：
- 强制性的视口适配 CSS 基础 (viewport-fitting CSS base)
- 预设选择与风格映射 (mood mapping)
- CSS 陷阱与验证规则

仅使用抽象形状。除非用户明确要求，否则避免使用插图。

## 视口适配 (Viewport Fit) 不可妥协

每张幻灯片必须完全适配在一个视口内。

### 黄金法则 (Golden Rule)

```text
Each slide = exactly one viewport height.
Too much content = split into more slides.
Never scroll inside a slide.
```

### 密度限制 (Density Limits)

| 幻灯片类型 | 最大内容量 |
|------------|-----------|
| 标题幻灯片 (Title slide) | 1 个标题 + 1 个副标题 + 可选标语 |
| 内容幻灯片 (Content slide) | 1 个标题 + 4-6 条要点或 2 个段落 |
| 功能网格 (Feature grid) | 最多 6 张卡片 |
| 代码幻灯片 (Code slide) | 最多 8-10 行 |
| 引用幻灯片 (Quote slide) | 1 条引用 + 出处 |
| 图片幻灯片 (Image slide) | 1 张图片，最好不超过 60vh |

## 强制性基础 CSS (Mandatory Base CSS)

将以下代码块复制到每个生成的演示文稿中，然后在其之上应用主题。

```css
/* ===========================================
   VIEWPORT FITTING: MANDATORY BASE STYLES
   =========================================== */

html, body {
    height: 100%;
    overflow-x: hidden;
}

html {
    scroll-snap-type: y mandatory;
    scroll-behavior: smooth;
}

.slide {
    width: 100vw;
    height: 100vh;
    height: 100dvh;
    overflow: hidden;
    scroll-snap-align: start;
    display: flex;
    flex-direction: column;
    position: relative;
}

.slide-content {
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
    max-height: 100%;
    overflow: hidden;
    padding: var(--slide-padding);
}

:root {
    --title-size: clamp(1.5rem, 5vw, 4rem);
    --h2-size: clamp(1.25rem, 3.5vw, 2.5rem);
    --h3-size: clamp(1rem, 2.5vw, 1.75rem);
    --body-size: clamp(0.75rem, 1.5vw, 1.125rem);
    --small-size: clamp(0.65rem, 1vw, 0.875rem);

    --slide-padding: clamp(1rem, 4vw, 4rem);
    --content-gap: clamp(0.5rem, 2vw, 2rem);
    --element-gap: clamp(0.25rem, 1vw, 1rem);
}

.card, .container, .content-box {
    max-width: min(90vw, 1000px);
    max-height: min(80vh, 700px);
}

.feature-list, .bullet-list {
    gap: clamp(0.4rem, 1vh, 1rem);
}

.feature-list li, .bullet-list li {
    font-size: var(--body-size);
    line-height: 1.4;
}

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 250px), 1fr));
    gap: clamp(0.5rem, 1.5vw, 1rem);
}

img, .image-container {
    max-width: 100%;
    max-height: min(50vh, 400px);
    object-fit: contain;
}

@media (max-height: 700px) {
    :root {
        --slide-padding: clamp(0.75rem, 3vw, 2rem);
        --content-gap: clamp(0.4rem, 1.5vw, 1rem);
        --title-size: clamp(1.25rem, 4.5vw, 2.5rem);
        --h2-size: clamp(1rem, 3vw, 1.75rem);
    }
}

@media (max-height: 600px) {
    :root {
        --slide-padding: clamp(0.5rem, 2.5vw, 1.5rem);
        --content-gap: clamp(0.3rem, 1vw, 0.75rem);
        --title-size: clamp(1.1rem, 4vw, 2rem);
        --body-size: clamp(0.7rem, 1.2vw, 0.95rem);
    }

    .nav-dots, .keyboard-hint, .decorative {
        display: none;
    }
}

@media (max-height: 500px) {
    :root {
        --slide-padding: clamp(0.4rem, 2vw, 1rem);
        --title-size: clamp(1rem, 3.5vw, 1.5rem);
        --h2-size: clamp(0.9rem, 2.5vw, 1.25rem);
        --body-size: clamp(0.65rem, 1vw, 0.85rem);
    }
}

@media (max-width: 600px) {
    :root {
        --title-size: clamp(1.25rem, 7vw, 2.5rem);
    }

    .grid {
        grid-template-columns: 1fr;
    }
}

@media (prefers-reduced-motion: reduce) {
    *, *::before, *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.2s !important;
    }

    html {
        scroll-behavior: auto;
    }
}
```

## 视口检查清单 (Viewport Checklist)

- 每个 `.slide` 均设置了 `height: 100vh`、`height: 100dvh` 和 `overflow: hidden`
- 所有排版均使用 `clamp()`
- 所有间距均使用 `clamp()` 或视口单位 (viewport units)
- 图片设置了 `max-height` 约束
- 网格使用 `auto-fit` + `minmax()` 进行自适应
- 在 `700px`、`600px` 和 `500px` 处设置了短高度断点 (short-height breakpoints)
- 如果内容感觉拥挤，拆分幻灯片

## 风格到预设映射 (Mood to Preset Mapping)

| 风格 (Mood) | 推荐预设 (Good Presets) |
|-------------|-------------------------|
| 令人印象深刻 / 自信 (Impressed / Confident) | Bold Signal, Electric Studio, Dark Botanical |
| 兴奋 / 充满活力 (Excited / Energized) | Creative Voltage, Neon Cyber, Split Pastel |
| 平静 / 专注 (Calm / Focused) | Notebook Tabs, Paper & Ink, Swiss Modern |
| 受启发 / 感动 (Inspired / Moved) | Dark Botanical, Vintage Editorial, Pastel Geometry |

## 预设目录 (Preset Catalog)

### 1. Bold Signal

- 氛围 (Vibe): 自信、高冲击力、主题演讲级别
- 最适合: 融资路演、产品发布、声明性演讲
- 字体: Archivo Black + Space Grotesk
- 调色板: 炭黑底色、热橙色焦点卡片、亮白文字
- 特色: 超大章节编号、深色背景上的高对比度卡片

### 2. Electric Studio

- 氛围: 干净、大胆、专业机构品质
- 最适合: 客户演示、战略评审
- 字体: 仅使用 Manrope
- 调色板: 黑色、白色、饱和钴蓝强调色
- 特色: 双面板分割和锐利的编辑对齐

### 3. Creative Voltage

- 氛围: 充满活力、复古现代、俏皮自信
- 最适合: 创意工作室、品牌推广、产品故事叙述
- 字体: Syne + Space Mono
- 调色板: 电光蓝、霓虹黄、深海蓝
- 特色: 半色调纹理、徽章、强烈对比

### 4. Dark Botanical

- 氛围: 优雅、高端、氛围感
- 最适合: 奢侈品牌、深度叙事、高端产品展示
- 字体: Cormorant + IBM Plex Sans
- 调色板: 近黑色、暖象牙色、腮红色、金色、陶土色
- 特色: 模糊抽象圆形、精致线条、克制动效

### 5. Notebook Tabs

- 氛围: 编辑风格、条理清晰、质感
- 最适合: 报告、评审、结构化故事叙述
- 字体: Bodoni Moda + DM Sans
- 调色板: 炭黑背景上的奶油色纸张搭配柔和标签
- 特色: 纸张效果、彩色侧边标签、活页夹细节

### 6. Pastel Geometry

- 氛围: 亲和、现代、友好
- 最适合: 产品概览、用户引导、轻量级品牌展示
- 字体: 仅使用 Plus Jakarta Sans
- 调色板: 淡蓝色背景、奶油色卡片、柔粉色/薄荷绿/薰衣草紫强调色
- 特色: 垂直药丸形状、圆角卡片、柔和阴影

### 7. Split Pastel

- 氛围: 俏皮、现代、创意
- 最适合: 机构介绍、工作坊、作品集
- 字体: 仅使用 Outfit
- 调色板: 桃色 + 薰衣草紫分割背景搭配薄荷绿徽章
- 特色: 分割背景、圆角标签、浅色网格叠加

### 8. Vintage Editorial

- 氛围: 风趣、个性驱动、杂志风格
- 最适合: 个人品牌、观点型演讲、故事叙述
- 字体: Fraunces + Work Sans
- 调色板: 奶油色、炭黑色、暖灰强调色
- 特色: 几何装饰、带边框引用、醒目衬线标题

### 9. Neon Cyber

- 氛围: 未来感、科技风、动感
- 最适合: AI、基础设施、开发者工具、未来议题演讲
- 字体: Clash Display + Satoshi
- 调色板: 午夜蓝、青色、洋红色
- 特色: 发光效果、粒子、网格、数据雷达能量

### 10. Terminal Green

- 氛围: 开发者导向、黑客风格简洁
- 最适合: API、CLI 工具、工程演示
- 字体: 仅使用 JetBrains Mono
- 调色板: GitHub 暗色主题 + 终端绿色
- 特色: 扫描线、命令行框架、精准等宽节奏

### 11. Swiss Modern

- 氛围: 极简、精确、数据驱动
- 最适合: 企业展示、产品战略、数据分析
- 字体: Archivo + Nunito
- 调色板: 白色、黑色、信号红
- 特色: 可见网格、非对称布局、几何纪律

### 12. Paper & Ink

- 氛围: 文学气息、深思熟虑、故事驱动
- 最适合: 论文、主题叙事、宣言式展示
- 字体: Cormorant Garamond + Source Serif 4
- 调色板: 暖奶油色、炭黑色、深红强调色
- 特色: 拉引引用 (pull quotes)、首字下沉 (drop caps)、优雅线条

## 直接选择提示 (Direct Selection Prompts)

如果用户已经知道自己想要的样式，可以直接从上述预设名称中选择，无需强制生成预览。

## 动画感受映射 (Animation Feeling Mapping)

| 感受 (Feeling) | 运动方向 (Motion Direction) |
|----------------|----------------------------|
| 戏剧性 / 电影感 (Dramatic / Cinematic) | 慢速淡入淡出、视差效果、大规模缩放入场 |
| 科技风 / 未来感 (Techy / Futuristic) | 发光、粒子、网格运动、文字乱码 |
| 俏皮 / 友好 (Playful / Friendly) | 弹性缓动、圆角形状、浮动运动 |
| 专业 / 商务 (Professional / Corporate) | 微妙的 200-300ms 过渡、干净的幻灯片切换 |
| 平静 / 极简 (Calm / Minimal) | 非常克制的运动、以空白为先 |
| 编辑 / 杂志风格 (Editorial / Magazine) | 强层级结构、交错文字与图像互动 |

## CSS 陷阱：取反函数 (Negating Functions)

切勿编写以下代码：

```css
right: -clamp(28px, 3.5vw, 44px);
margin-left: -min(10vw, 100px);
```

浏览器会静默忽略这些写法。

应始终使用以下替代写法：

```css
right: calc(-1 * clamp(28px, 3.5vw, 44px));
margin-left: calc(-1 * min(10vw, 100px));
```

## 验证尺寸 (Validation Sizes)

至少测试以下分辨率：
- 桌面端: `1920x1080`、`1440x900`、`1280x720`
- 平板端: `1024x768`、`768x1024`
- 移动端: `375x667`、`414x896`
- 横屏手机: `667x375`、`896x414`

## 反模式 (Anti-Patterns)

请勿使用：
- 紫色背景 + 白色文字的初创公司模板
- Inter / Roboto / Arial 作为视觉主字体，除非用户明确要求实用主义的中性风格
- 密密麻麻的要点列表、极小字体或需要滚动查看的代码块
- 当抽象几何图形能更好地完成效果时，使用装饰性插图
