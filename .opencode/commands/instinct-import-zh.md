---
description: 从外部来源导入 instincts
agent: everything-claude-code:build
translated_from: instinct-import.md
translated_at: 2026-06-21
---

# Instinct Import 命令

从文件或 URL 导入 instincts：$ARGUMENTS

## 您的任务

将 instincts 导入 continuous-learning-v2 系统。

## 导入来源

### 文件导入
```
/instinct-import path/to/instincts.json
```

### URL 导入
```
/instinct-import https://example.com/instincts.json
```

### 团队共享导入
```
/instinct-import @teammate/instincts
```

## 导入格式

预期的 JSON 结构：

```json
{
  "instincts": [
    {
      "trigger": "[situation description]",
      "action": "[recommended action]",
      "confidence": 0.7,
      "category": "coding",
      "source": "imported"
    }
  ],
  "metadata": {
    "version": "1.0",
    "exported": "2025-01-15T10:00:00Z",
    "author": "username"
  }
}
```

## 导入流程

1. **验证格式** - 检查 JSON 结构
2. **去重** - 跳过已有的 instincts
3. **调整置信度** - 降低导入的置信度（×0.8）
4. **合并** - 添加到本地 instinct 存储
5. **报告** - 显示导入摘要

## 导入报告

```
Import Summary
==============
Source: [path or URL]
Total in file: X
Imported: Y
Skipped (duplicates): Z
Errors: W

Imported Instincts:
- [trigger] (confidence: 0.XX)
- [trigger] (confidence: 0.XX)
...
```

## 冲突解决

导入重复内容时：
- 保留置信度较高的版本
- 合并应用计数
- 更新时间戳

---

**提示**：导入后使用 `/instinct-status` 查看已导入的 instincts。
