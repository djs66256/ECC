---
name: frontend-slides
description: 从零创建或通过转换 PowerPoint 文件制作精美的、动画丰富的 HTML 演示文稿。当用户想要构建演示文稿、将 PPT/PPTX 转换为网页或为演讲/提案创建幻灯片时使用。帮助非设计师通过视觉探索而非抽象选择来发现自己的审美偏好。
metadata:
  origin: ECC
translated_from: frontend-slides/SKILL.md
translated_at: 2026-06-22
---

# 前端幻灯片 (Frontend Slides)

创建零依赖、动画丰富的 HTML 演示文稿，完全在浏览器中运行。

灵感来源于 zarazhangrui 作品中所展示的视觉探索方法（致谢：@zarazhangrui）。

## 何时激活 (When to Activate)

- 创建演讲文稿、提案文稿、工作坊文稿或内部演示
- 将 `.ppt` 或 `.pptx` 幻灯片转换为 HTML 演示文稿
- 改进现有 HTML 演示文稿的布局、动效或排版
- 为尚不清楚自己设计偏好的用户探索演示文稿风格

## 硬性要求 (Non-Negotiables)

1. **零依赖 (Zero dependencies)**：默认生成单个自包含 HTML 文件，内联 CSS 和 JS。
2. **视口适配是强制要求 (Viewport fit is mandatory)**：每张幻灯片必须适配在一个视口内，无内部滚动。
3. **展示而非说明 (Show, don't tell)**：使用视觉预览代替抽象的风格问卷。
4. **独特的设计 (Distinctive design)**：避免通用的紫色渐变、白色背景 Inter 字体、模板化的演示文稿。
5. **生产质量 (Production quality)**：代码需有注释、可访问、响应式且高性能。

在生成之前，请阅读 `STYLE_PRESETS.md` 了解视口安全的 CSS 基础、密度限制、预设目录和 CSS 陷阱。

## 工作流 (Workflow)

### 1. 检测模式 (Detect Mode)

选择一条路径：
- **新建演示文稿 (New presentation)**：用户有主题、笔记或完整草稿
- **PPT 转换 (PPT conversion)**：用户有 `.ppt` 或 `.pptx`
- **增强 (Enhancement)**：用户已有 HTML 幻灯片并希望改进

### 2. 了解内容 (Discover Content)

仅询问最必要的信息：
- 目的：提案、教学、会议演讲、内部更新
- 长度：短（5-10 张）、中（10-20 张）、长（20 张以上）
- 内容状态：已完成文稿、粗略笔记、仅有主题

如果用户已有内容，请他们在设置风格之前粘贴过来。

### 3. 发现风格 (Discover Style)

默认为视觉探索。

如果用户已经知道想要的预设，跳过预览直接使用。

否则：
1. 询问演示文稿应传达什么感觉：印象深刻、充满活力、专注、受到启发。
2. 生成 **3 个单页幻灯片预览文件**，存放在 `.ecc-design/slide-previews/` 目录中。
3. 每个预览必须自包含，清晰展示排版/色彩/动效，幻灯片内容保持在约 100 行以内。
4. 询问用户保留哪个预览，或希望混合哪些元素。

使用 `STYLE_PRESETS.md` 中的预设指南将情绪映射到风格。

### 4. 构建演示文稿 (Build the Presentation)

输出以下之一：
- `presentation.html`
- `[presentation-name].html`

仅当演示文稿包含提取的或用户提供的图片时，才使用 `assets/` 文件夹。

必需结构：
- 语义化的幻灯片区域 (semantic slide sections)
- 来自 `STYLE_PRESETS.md` 的视口安全 CSS 基础
- 用于主题值的 CSS 自定义属性 (CSS custom properties)
- 用于键盘、滚轮和触摸导航的演示文稿控制器类
- 用于入场动画的交叉观察器 (Intersection Observer)
- 减少动效支持 (reduced-motion support)

### 5. 强制视口适配 (Enforce Viewport Fit)

将此视为硬性关卡。

规则：
- 每个 `.slide` 必须使用 `height: 100vh; height: 100dvh; overflow: hidden;`
- 所有字体和间距必须使用 `clamp()` 进行缩放
- 当内容无法容纳时，拆分为多张幻灯片
- 绝不要通过将文字缩小到不可读的大小来解决溢出问题
- 绝不允许在幻灯片内出现滚动条

使用 `STYLE_PRESETS.md` 中的密度限制和强制性 CSS 块。

### 6. 验证 (Validate)

在以下尺寸下检查完成的演示文稿：
- 1920x1080
- 1280x720
- 768x1024
- 375x667
- 667x375

如果浏览器自动化可用，使用它来验证没有幻灯片溢出，且键盘导航正常工作。

### 7. 交付 (Deliver)

在交接时：
- 删除临时预览文件，除非用户希望保留
- 在适当时使用平台对应的打开程序打开演示文稿
- 汇总文件路径、使用的预设、幻灯片数量以及简单的主题自定义方式

使用当前操作系统对应的打开程序：
- macOS：`open file.html`
- Linux：`xdg-open file.html`
- Windows：`start "" file.html`

## PPT / PPTX 转换 (PPT / PPTX Conversion)

对于 PowerPoint 转换：
1. 优先使用带有 `python-pptx` 的 `python3` 来提取文本、图片和备注。
2. 如果 `python-pptx` 不可用，询问是否安装，或回退到手动/基于导出的工作流。
3. 保留幻灯片顺序、演讲者备注和提取的资源。
4. 提取后，执行与新建演示文稿相同的风格选择工作流。

保持转换过程跨平台。当 Python 可以完成工作时，不依赖 macOS 专属工具。

## 实现要求 (Implementation Requirements)

### HTML / CSS

- 使用内联 CSS 和 JS，除非用户明确要求多文件项目。
- 字体可来自 Google Fonts 或 Fontshare。
- 首选氛围感背景、强大的字体层级和清晰的视觉方向。
- 使用抽象形状、渐变、网格、噪点和几何图形，而非插图。

### JavaScript

需包含：
- 键盘导航 (keyboard navigation)
- 触摸/滑动导航 (touch/swipe navigation)
- 鼠标滚轮导航 (mouse wheel navigation)
- 进度指示器或幻灯片索引
- 入场触发动画 (reveal-on-enter animation triggers)

### 无障碍 (Accessibility)

- 使用语义化结构（`main`、`section`、`nav`）
- 保持对比度可读
- 支持纯键盘导航
- 尊重 `prefers-reduced-motion`

## 内容密度限制 (Content Density Limits)

使用以下最大值，除非用户明确要求更密集的幻灯片且可读性仍然保持：

| 幻灯片类型 | 限制 |
|------------|------|
| 标题 (Title) | 1 个标题 + 1 个副标题 + 可选标语 |
| 内容 (Content) | 1 个标题 + 4-6 条要点或 2 个短段落 |
| 功能网格 (Feature grid) | 最多 6 张卡片 |
| 代码 (Code) | 最多 8-10 行 |
| 引用 (Quote) | 1 条引用 + 出处 |
| 图片 (Image) | 1 张图片，受视口限制 |

## 反模式 (Anti-Patterns)

- 没有视觉识别特征的通用创业公司渐变
- 使用系统字体（system-font）的演示文稿，除非有意为之的编辑风格
- 冗长的项目符号列表墙
- 需要滚动才能看全的代码块
- 在短屏设备上会断裂的固定高度内容框
- 无效的取反 CSS 函数，如 `-clamp(...)`

## 相关 ECC 技能 (Related ECC Skills)

- `frontend-patterns`：用于演示文稿中的组件和交互模式
- `liquid-glass-design`：当演示文稿有意借鉴 Apple 玻璃美学时使用
- `e2e-testing`：如需对最终演示文稿进行自动化浏览器验证时使用

## 交付检查清单 (Deliverable Checklist)

- 演示文稿可从本地文件在浏览器中运行
- 每张幻灯片都适配视口，无需滚动
- 风格独特且有明确意图
- 动画有意义而非嘈杂
- 尊重减少动效设置
- 在交接时说明文件路径和自定义方式
