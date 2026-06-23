---
name: text-animations
description: 适用于 Remotion 的排版和文字动画模式。
metadata:
  tags: 排版, 文字, 打字机, 荧光笔
translated_from: text-animations.md
translated_at: "2026-06-22"
---

## 文字动画

基于 `useCurrentFrame()`，逐字符缩减字符串以创建打字机效果。

## 打字机效果

参见 [打字机](assets/text-animations-typewriter.tsx) 了解包含闪烁光标以及首句后停顿的高级示例。

始终使用字符串切片来实现打字机效果。切勿使用逐字符透明度。

## 单词高亮

参见 [单词高亮](assets/text-animations-word-highlight.tsx) 了解单词高亮（如使用荧光笔）的动画示例。
