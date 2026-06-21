---
description: 更新代码映射以支持代码库导航
agent: everything-claude-code:doc-updater
subtask: true
translated_from: update-codemaps.md
translated_at: 2026-06-21
---

# 更新代码映射命令

更新代码映射以反映当前代码库结构：$ARGUMENTS

## 你的任务

在 `docs/CODEMAPS/` 目录中生成或更新代码映射：

1. **分析代码库结构**
2. **生成组件映射**
3. **记录关系**
4. **更新导航指南**

## 代码映射类型

### 架构映射

```
docs/CODEMAPS/ARCHITECTURE.md
```
- 高层系统概览
- 组件关系
- 数据流图

### 模块映射

```
docs/CODEMAPS/MODULES.md
```
- 模块描述
- 公共 API
- 依赖项

### 文件映射

```
docs/CODEMAPS/FILES.md
```
- 目录结构
- 文件用途
- 关键文件

## 代码映射格式

### [模块名称]

**用途**：[简要描述]

**位置**：`src/[path]/`

**关键文件**：
- `file1.ts` - [用途]
- `file2.ts` - [用途]

**依赖项**：
- [模块 A]
- [模块 B]

**导出项**：
- `functionName()` - [描述]
- `ClassName` - [描述]

**使用示例**：
```typescript
import { functionName } from '@/module'
```

## 生成流程

1. 扫描目录结构
2. 解析导入/导出
3. 构建依赖关系图
4. 生成 Markdown 映射
5. 验证链接

---

**提示**：在添加新模块或进行重大重构时，请更新代码映射。
