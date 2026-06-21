---
translated_from: STYLE_PRESETS.md
translated_at: 2026-06-21
---

# 样式预设参考 (Style Presets Reference)

为 `frontend-slides` 整理的视觉样式集。

本文件用于：
- 必备的视口适配 CSS 基础
- 预设选择与氛围映射
- CSS 陷阱与验证规则

仅使用抽象图形。除非用户明确要求，否则避免使用插画。

## 视口适配不容商量

每张幻灯片必须完整适配一个视口。

### 黄金法则

```text
Each slide = exactly one viewport height.
Too much content = split into more slides.
Never scroll inside a slide.
```

### 密度限制

| 幻灯片类型 | 最大内容 |
|------------|----------|
| 标题幻灯片 | 1 个标题 + 1 个子标题 + 可选标语 |
| 内容幻灯片 | 1 个标题 + 4-6 条要点或 2 个段落 |
| 功能网格 | 最多 6 张卡片 |
| 代码幻灯片 | 最多 8-10 行 |
| 引用幻灯片 | 1 条引用 + 出处 |
| 图片幻灯片 | 1 张图片，建议不超过 60vh |

## 必备基础 CSS

将以下代码块复制到每个生成的演示文稿中，然后在其上叠加主题样式。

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

## 视口检查清单

- 每个 `.slide` 都设置了 `height: 100vh`、`height: 100dvh` 和 `overflow: hidden`
- 所有排版使用 `clamp()`
- 所有间距使用 `clamp()` 或视口单位
- 图片设置了 `max-height` 限制
- 网格通过 `auto-fit` + `minmax()` 自适应
- 矮屏断点为 `700px`、`600px` 和 `500px`
- 如果感觉内容拥挤，请拆分幻灯片

## 氛围到预设的映射

| 氛围 | 推荐预设 |
|------|----------|
| 印象深刻 / 自信 | Bold Signal、Electric Studio、Dark Botanical |
| 兴奋 / 充满活力 | Creative Voltage、Neon Cyber、Split Pastel |
| 平静 / 专注 | Notebook Tabs、Paper & Ink、Swiss Modern |
| 受到启发 / 感动 | Dark Botanical、Vintage Editorial、Pastel Geometry |

## 预设目录

### 1. Bold Signal（大胆信号）

- 氛围：自信、高冲击力、适合主题演讲
- 适合场景：融资演示、产品发布、声明
- 字体：Archivo Black + Space Grotesk
- 调色板：深灰底色、亮橙焦点卡片、清晰白字
- 标志性风格：超大章节编号、深色背景上的高对比度卡片

### 2. Electric Studio（电动工作室）

- 氛围：干净、大胆、职业工作室风格
- 适合场景：客户演示、战略回顾
- 字体：仅 Manrope
- 调色板：黑色、白色、高饱和钴蓝点缀
- 标志性风格：双栏分割与锐利的编辑对齐

### 3. Creative Voltage（创意电压）

- 氛围：充满活力、复古现代、玩趣自信
- 适合场景：创意工作室、品牌工作、产品故事讲述
- 字体：Syne + Space Mono
- 调色板：电光蓝、霓虹黄、深海军蓝
- 标志性风格：半色调纹理、徽章、强烈对比

### 4. Dark Botanical（暗黑植物）

- 氛围：优雅、高端、氛围感
- 适合场景：奢侈品牌、有深度的叙事、高端产品演示
- 字体：Cormorant + IBM Plex Sans
- 调色板：近黑、暖象牙白、腮红、金色、陶土色
- 标志性风格：模糊抽象圆形、细线、克制动效

### 5. Notebook Tabs（笔记本标签）

- 氛围：编辑风格、条理清晰、触感
- 适合场景：报告、回顾、结构化叙事
- 字体：Bodoni Moda + DM Sans
- 调色板：深灰底色上的奶油色纸张搭配柔和标签
- 标志性风格：纸张效果、彩色侧标签、活页夹细节

### 6. Pastel Geometry（柔和几何）

- 氛围：亲切、现代、友好
- 适合场景：产品概览、新手引导、轻松的品牌演示
- 字体：仅 Plus Jakarta Sans
- 调色板：淡蓝底色、奶油色卡片、柔粉/薄荷/薰衣草点缀
- 标志性风格：垂直药丸形状、圆角卡片、柔和阴影

### 7. Split Pastel（分割柔和）

- 氛围：玩趣、现代、创意
- 适合场景：机构简介、工作坊、作品集
- 字体：仅 Outfit
- 调色板：桃色 + 薰衣草分割底色配薄荷徽章
- 标志性风格：分割背景、圆角标签、浅色网格叠加

### 8. Vintage Editorial（复古编辑）

- 氛围：诙谐、个性鲜明、杂志风格
- 适合场景：个人品牌、有观点的演讲、故事讲述
- 字体：Fraunces + Work Sans
- 调色板：奶油色、深灰、灰暖色点缀
- 标志性风格：几何装饰、带边框的引用框、醒目的衬线标题

### 9. Neon Cyber（霓虹赛博）

- 氛围：未来感、科技感、动态
- 适合场景：AI、基础设施、开发工具、未来主题演讲
- 字体：Clash Display + Satoshi
- 调色板：午夜海军蓝、青色、品红
- 标志性风格：发光、粒子、网格、数据雷达能量感

### 10. Terminal Green（终端绿）

- 氛围：开发者导向、极客风格干净利落
- 适合场景：API、CLI 工具、工程演示
- 字体：仅 JetBrains Mono
- 调色板：GitHub 深色模式 + 终端绿色
- 标志性风格：扫描线、命令行框架、精确的等宽节奏

### 11. Swiss Modern（瑞士现代）

- 氛围：极简、精确、数据优先
- 适合场景：企业、产品策略、数据分析
- 字体：Archivo + Nunito
- 调色板：白色、黑色、信号红
- 标志性风格：可见网格、不对称、几何纪律

### 12. Paper & Ink（纸墨）

- 氛围：文学感、深思熟虑、故事驱动
- 适合场景：文章、主题演讲叙事、宣言式演示
- 字体：Cormorant Garamond + Source Serif 4
- 调色板：暖奶油色、深灰、深红点缀
- 标志性风格：拉引引用、首字下沉、优雅分隔线

## 直接选择提示

如果用户已经知道自己想要的样式，可以直接从上述预设名称中选择，无需强制生成预览。

## 动画感受映射

| 感受 | 动效方向 |
|---------|------------------|
| 戏剧化 / 电影感 | 慢速淡入淡出、视差、大幅缩放 |
| 科技感 / 未来感 | 发光、粒子、网格运动、文字扰动 |
| 趣味 / 友好 | 弹性缓动、圆角形状、浮动效果 |
| 专业 / 企业感 | 微妙的 200-300ms 过渡、干净整洁的幻灯片 |
| 平静 / 极简 | 非常克制的运动、留白优先 |
| 编辑 / 杂志感 | 强烈的层级感、文字与图片交错互动 |

## CSS 陷阱：取反函数

切勿这样写：

```css
right: -clamp(28px, 3.5vw, 44px);
margin-left: -min(10vw, 100px);
```

浏览器会静默忽略它们。

应始终这样写：

```css
right: calc(-1 * clamp(28px, 3.5vw, 44px));
margin-left: calc(-1 * min(10vw, 100px));
```

## 验证尺寸

至少测试以下尺寸：
- 桌面端：`1920x1080`、`1440x900`、`1280x720`
- 平板：`1024x768`、`768x1024`
- 手机：`375x667`、`414x896`
- 横屏手机：`667x375`、`896x414`

## 反模式

避免使用：
- 白底紫色创业公司模板
- 将 Inter / Roboto / Arial 作为视觉基调，除非用户明确要求实用主义的中性风格
- 密集的要点列表、过小的字号或需要滚动的代码块
- 当抽象几何图形能更好地完成任务时，避免使用装饰性插画
