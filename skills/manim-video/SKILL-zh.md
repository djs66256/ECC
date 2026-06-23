---
name: manim-video
description: 为技术概念、图表、系统架构图和产品操作演示制作可复用的 Manim（数学动画引擎）解释视频，必要时可交接给更广泛的 ECC 视频工作流。当用户想要清晰的动画解释而非通用口播脚本时启用。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# Manim 视频

在动效、结构和清晰度比写实感更重要的技术解释场景中使用 Manim。

## 何时激活

- 用户需要技术解释动画
- 概念涉及图表、工作流、架构、指标变化趋势或系统架构图
- 用户需要为 X 平台或落地页制作简短的产品或发布解释视频
- 视觉风格应追求精确而非通用的电影感

## 工具要求

- `manim` CLI（命令行界面）用于场景（scene）渲染（render）
- `ffmpeg` 用于后期处理（按需）
- `video-editing` 用于最终合成或润色
- `remotion-video-creation` 用于最终成品需要合成界面、字幕（captions）或额外动效层时

## 默认输出

- 16:9 短版 MP4（视频格式）
- 一张缩略图（thumbnail）或海报帧画面（poster frame）
- storyboard（故事板）及场景规划

## 工作流

1. 用一句话定义核心视觉 thesis（主题论点）。
2. 将概念拆解为 3 到 6 个场景（scene）。
3. 确定每个场景要证明什么。
4. 在编写 Manim 代码之前写出场景大纲。
5. 先渲染最小的可运行版本。
6. 渲染成功后，再调整排版（typography）、间距、色彩和节奏（pacing）。
7. 仅在确实增值时才交接给更广泛的视频工作流。

## 场景规划规则

- 每个场景应证明一个要点
- 避免过度拥挤的图表
- 优先使用渐进式展示（progressive reveal），而非全屏堆砌
- 用动效解释状态变化，而不是为了让画面不闲着
- 标题卡片应简短且有信息量

## 网络图默认

针对社交图谱（social-graph）和网络优化（network-optimization）解释视频：

- 先展示当前图，再展示优化后的图
- 区分低信号（low-signal）关注杂波与高信号（high-signal）桥梁
- 高亮热路径（warm-path）节点和目标聚类簇（target clusters）
- 如有可能，添加一个最终场景，展示本 skill 所依据的自我改进谱系（self-improvement lineage）

## 渲染约定

- 默认使用 16:9 横屏，除非用户要求竖屏
- 从低质量的 smoke test（冒烟测试）渲染开始
- 仅在构图和时间节奏稳定后才提升质量
- 导出一张在社交媒体尺寸下可读的干净缩略图（thumbnail）

## 可复用模板

以 [assets/network_graph_scene.py](assets/network_graph_scene.py) 作为网络图解释视频的起点。

冒烟测试示例：

```bash
manim -ql assets/network_graph_scene.py NetworkGraphExplainer
```

## 输出格式

返回：

- 核心视觉 thesis（主题论点）
- storyboard（故事板）
- 场景大纲
- 渲染计划
- 后续润色建议

## 相关技能

- `video-editing` 用于最终润色
- `remotion-video-creation` 用于大量动效的后期处理或合成
- `content-engine` 当动画是更广泛发布活动的一部分时
