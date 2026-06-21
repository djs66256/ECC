---
name: frontend-slides
description: 创建精美、动画丰富的 HTML 演示文稿，可从零开始制作或通过转换 PowerPoint 文件生成。当用户想要构建演示文稿、将 PPT/PPTX 转换为网页、或为演讲/路演创建幻灯片时使用。帮助非设计师通过视觉探索而非抽象选择来发现他们的审美偏好。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 前端幻灯片 (Frontend Slides)

创建零依赖、动画丰富的 HTML 演示文稿，完全在浏览器中运行。

灵感来自 [zarazhangrui](https://github.com/zarazhangrui) 作品中展示的视觉探索方法。

## 何时激活 (When to Activate)

- 创建演讲幻灯片、路演幻灯片、工作坊幻灯片或内部演示文稿
- 将 `.ppt` 或 `.pptx` 幻灯片转换为 HTML 演示文稿
- 改进现有 HTML 演示文稿的布局、动效或排版
- 与尚不清楚自己设计偏好的用户一起探索演示文稿风格

## 不可妥协的原则 (Non-Negotiables)

1. **零依赖 (Zero dependencies)**：默认使用单个自包含的 HTML 文件，内联 CSS 和 JS。
2. **视口适配是强制要求 (Viewport fit is mandatory)**：每一张幻灯片必须适配在一个视口内，无内部滚动。
3. **展示，而非告知 (Show, don't tell)**：使用视觉预览代替抽象的风格问卷。
4. **独特的设计 (Distinctive design)**：避免通用的紫色渐变、白底 Inter 字体、模板化风格的幻灯片。
5. **生产质量 (Production quality)**：代码保持注释、可访问、响应式且高性能。

在生成之前，请阅读 `STYLE_PRESETS.md` 以了解视口安全的 CSS 基础、密度限制、预设目录及 CSS 注意事项。

## 工作流 (Workflow)

### 1. 检测模式 (Detect Mode)

选择一条路径：
- **新建演示文稿 (New presentation)**：用户有主题、笔记或完整草稿
- **PPT 转换 (PPT conversion)**：用户有 `.ppt` 或 `.pptx` 文件
- **增强 (Enhancement)**：用户已有 HTML 幻灯片并希望改进

### 2. 探索内容 (Discover Content)

仅询问最必要的信息：
- 用途：路演、教学、会议演讲、内部更新
- 长度：短篇 (5-10)、中篇 (10-20)、长篇 (20+)
- 内容状态：完稿、粗略笔记、仅有主题

如果用户已有内容，请要求他们在开始样式设计之前粘贴过来。

### 3. 探索风格 (Discover Style)

默认采用视觉探索方式。

如果用户已经知道想要的预设，跳过预览直接使用。

否则：
1. 询问幻灯片应营造什么感觉：令人印象深刻、充满活力、专注、鼓舞人心。
2. 在 `.ecc-design/slide-previews/` 目录下生成 **3 个单页幻灯片预览文件**。
3. 每个预览必须自包含，清晰展示排版/色彩/动效，且幻灯片内容控制在约 100 行以内。
4. 询问用户保留哪个预览，或希望混合哪些元素。

在将情绪映射为风格时，请使用 `STYLE_PRESETS.md` 中的预设指南。

### 4. 构建演示文稿 (Build the Presentation)

输出以下之一：
- `presentation.html`
- `[presentation-name].html`

仅当幻灯片包含提取的或用户提供的图片时，才使用 `assets/` 文件夹。

必需结构：
- 语义化的幻灯片分区
- 来自 `STYLE_PRESETS.md` 的视口安全 CSS 基础
- 用于主题值的 CSS 自定义属性
- 用于键盘、滚轮和触摸导航的演示文稿控制器类
- 用于进场动画的 Intersection Observer
- 支持 `prefers-reduced-motion`

### 5. 强制视口适配 (Enforce Viewport Fit)

将其视为硬性门槛。

规则：
- 每个 `.slide` 必须使用 `height: 100vh; height: 100dvh; overflow: hidden;`
- 所有字体和间距必须使用 `clamp()` 进行缩放
- 当内容无法容纳时，拆分为多张幻灯片
- 绝不要通过将文字缩小到不可读的大小来解决溢出问题
- 绝不允许在幻灯片内部出现滚动条

请使用 `STYLE_PRESETS.md` 中的密度限制和必需 CSS 块。

### 6. 验证 (Validate)

在以下尺寸下检查完成的幻灯片：
- 1920x1080
- 1280x720
- 768x1024
- 375x667
- 667x375

如果浏览器自动化工具可用，请使用它来验证没有幻灯片溢出以及键盘导航正常工作。

### 7. 交付 (Deliver)

交接时：
- 删除临时预览文件，除非用户希望保留它们
- 在适当时使用平台对应的打开器打开幻灯片
- 总结文件路径、所用预设、幻灯片数量以及简易的主题自定义要点

使用当前操作系统对应的正确打开器：
- macOS：`open file.html`
- Linux：`xdg-open file.html`
- Windows：`start "" file.html`

## PPT / PPTX 转换 (PPT / PPTX Conversion)

对于 PowerPoint 转换：
1. 优先使用 `python3` 配合 `python-pptx` 来提取文本、图片和备注。
2. 如果 `python-pptx` 不可用，询问是否安装它，或退回到手动/导出工作流。
3. 保留幻灯片顺序、演讲者备注和提取的素材。
4. 提取后，运行与新建演示文稿相同的风格选择工作流。

保持转换跨平台兼容。当 Python 可以完成任务时，不要依赖仅限 macOS 的工具。

## 实现要求 (Implementation Requirements)

### HTML / CSS

- 使用内联 CSS 和 JS，除非用户明确希望使用多文件项目。
- 字体可以来自 Google Fonts 或 Fontshare。
- 偏好氛围感背景、强层级排版和清晰的视觉方向。
- 使用抽象形状、渐变、网格、噪点和几何图形，而非插画。

### JavaScript

需包含：
- 键盘导航
- 触摸 / 滑动导航
- 鼠标滚轮导航
- 进度指示器或幻灯片索引
- 进入时触发的动画触发器

### 无障碍 (Accessibility)

- 使用语义化结构（`main`、`section`、`nav`）
- 保持对比度可读
- 支持仅键盘导航
- 尊重 `prefers-reduced-motion`

## 内容密度限制 (Content Density Limits)

除非用户明确要求更密集的幻灯片且可读性仍然成立，否则使用以下上限：

| 幻灯片类型 | 限制 |
|------------|------|
| 标题页 | 1 个标题 + 1 个副标题 + 可选标语 |
| 内容页 | 1 个标题 + 4-6 条要点或 2 个短段落 |
| 功能网格 | 最多 6 张卡片 |
| 代码页 | 最多 8-10 行 |
| 引用页 | 1 条引用 + 出处 |
| 图片页 | 1 张图片，受视口约束 |

## 反模式 (Anti-Patterns)

- 没有视觉身份的通用启动渐变
- 非刻意编辑风格下使用系统字体
- 长篇大论的要点堆砌
- 需要滚动的代码块
- 在矮屏上会断裂的固定高度内容框
- 无效的否定 CSS 函数，如 `-clamp(...)`

## 相关 ECC 技能 (Related ECC Skills)

- `frontend-patterns`：用于幻灯片周边组件和交互模式
- `liquid-glass-design`：当演示文稿有意借鉴 Apple 玻璃美学时
- `e2e-testing`：如需对最终幻灯片进行自动化浏览器验证

## 交付清单 (Deliverable Checklist)

- 演示文稿可在浏览器中从本地文件运行
- 每张幻灯片都能适配视口且无需滚动
- 风格独特且有意图
- 动画有意义而非喧宾夺主
- 尊重减少动效设置 (reduced motion)
- 在交接时解释文件路径和自定义要点
