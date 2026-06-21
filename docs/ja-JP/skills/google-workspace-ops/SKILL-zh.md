---
name: google-workspace-ops
description: Google Workspace API 操作、Sheets 自动化、Gmail 集成以及文档管理。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Google Workspace 运维

本技能用于将共享文档、电子表格和演示文稿作为工作系统进行操作，而不仅仅是孤立地编辑单个文件。

## 何时使用

- 用户需要查找文档、表格或演示文稿并进行原地更新
- 整合存储在 Google Drive 中的计划、追踪表、笔记或客户列表
- 清理或重构共享电子表格
- 导入、修复或重新格式化 Google Slides 演示文稿
- 从 Docs、Sheets 或 Slides 生成摘要用于决策

## 首选工具面

以 Google Drive 为入口，然后切换至对应的专业工具：

- Google Docs 用于文本密集型文档
- Google Sheets 用于表格数据、公式和图表
- Google Slides 用于演示文稿、导入、模板迁移和清理

不要仅凭文件名猜测结构。先检查再操作。

## 工作流程

### 1. 查找资产

从 Drive 搜索界面开始定位：

- 确切的文件
- 同组资产
- 可能的重复文件
- 最近修改的版本

如果多个文档看起来相似，通过标题、所有者、修改时间或文件夹进行确认。

### 2. 编辑前检查

在做出更改之前：

- 总结当前结构
- 识别标签页、标题或幻灯片数量
- 判断任务是局部清理还是结构性改造

选择能以安全方式完成工作的最小工具。

### 3. 精确编辑

- 对于 Docs：使用基于索引的编辑，而非模糊重写
- 对于 Sheets：在明确的标签页和范围内操作
- 对于 Slides：区分内容编辑与视觉清理或模板迁移

如果请求的工作涉及视觉或布局调整，应通过检查和验证进行迭代，而非一次性盲更新。

### 4. 保持工作系统整洁

当文件属于更大工作流的一部分时，还应提示：

- 重复的追踪表
- 过时的演示文稿
- 过期文档与权威文档的区分
- 该资产是否应归档、合并或重命名

## 输出格式

使用以下格式：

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

## 良好用例

- "找到活跃的规划文档并进行精简"
- "清理此客户电子表格并显示流失风险行"
- "将此演示文稿导入 Slides 并使其可展示"
- "找到当前的追踪表，而不是过时的副本"
