---
name: google-workspace-ops
description: 在 Google Drive、Docs、Sheets 和 Slides 之间统一操作，将计划、跟踪表、演示文稿和共享文档纳入同一工作流。适用于用户需要查找、汇总、编辑、迁移或清理 Google Workspace 资产，而无需直接使用原始工具调用的场景。
metadata:
  origin: ECC
translated_from: google-workspace-ops/SKILL.md
translated_at: 2026-06-22
---

# Google Workspace 操作技能

本技能用于将共享文档、电子表格和演示文稿作为工作系统进行操作，而不仅仅是孤立地编辑单个文件。

## 何时使用

- 用户需要查找文档、电子表格或演示文稿并就地更新
- 整合存储在 Google Drive 中的计划、跟踪表、笔记或客户列表
- 清理或重构共享电子表格
- 导入、修复或重新格式化 Google Slides 演示文稿
- 从 Docs、Sheets 或 Slides 中生成摘要以供决策

## 推荐的工具面

以 Google Drive 作为入口，然后切换到合适的专项工具：

- Google Docs 用于文本密集型的文档
- Google Sheets 用于表格、公式和图表
- Google Slides 用于演示文稿的导入、模板迁移和清理

不要仅凭文件名猜测结构。先检查再操作。

## 工作流

### 1. 查找资产

首先使用 Drive 搜索界面定位：

- 确切的文件
- 同层级的其他资产
- 可能的重复文件
- 最近修改的版本

如果多个文档看起来相似，通过标题、所有者、修改时间或文件夹来确认。

### 2. 编辑前检查

在做出更改之前：

- 汇总当前结构
- 识别标签页、标题或幻灯片数量
- 判断任务是局部清理还是结构性调整

选择能够安全完成工作的最小工具。

### 3. 精确编辑

- 对于 Docs：使用基于索引的编辑，而非模糊重写
- 对于 Sheets：在明确的标签页和范围上操作
- 对于 Slides：区分内容编辑与视觉清理或模板迁移

如果请求的工作涉及视觉或布局调整，通过检查和验证来迭代，而不是一次盲改。

### 4. 保持工作系统整洁

当文件属于更大工作流的一部分时，还应指出：

- 重复的跟踪表
- 过时的演示文稿
- 过时文档与权威文档
- 该资产是否应归档、合并或重命名

## 输出格式

使用：

```text
ASSET
- file name
- type
- why this is the right file

CURRENT STATE
- structure summary
- key problems or blockers

ACTION
- edits made or recommended

FOLLOW-UPS
- archive / merge / duplicate cleanup / next file to update
```

## 推荐的使用场景

- "找到当前的规划文档并进行精简"
- "清理这个客户电子表格，并显示流失风险的行"
- "将这个演示文稿导入 Slides 并使其可用于展示"
- "找到当前的跟踪表，而不是过时的副本"
