---
description: 导出直觉以供分享
agent: everything-claude-code:build
translated_from: instinct-export.md
translated_at: 2026-06-21
---

# 直觉导出命令 (Instinct Export Command)

导出直觉 (instincts) 以与他人分享：$ARGUMENTS

## 你的任务 (Your Task)

从 continuous-learning-v2 系统中导出直觉 (instincts)。

## 导出选项 (Export Options)

### 导出全部
```
/instinct-export
```

### 仅导出高置信度
```
/instinct-export --min-confidence 0.8
```

### 按分类导出
```
/instinct-export --category coding
```

### 导出到指定路径
```
/instinct-export --output ./my-instincts.json
```

## 导出格式 (Export Format)

```json
{
  "instincts": [
    {
      "id": "instinct-123",
      "trigger": "[situation description]",
      "action": "[recommended action]",
      "confidence": 0.85,
      "category": "coding",
      "applications": 10,
      "successes": 9,
      "source": "session-observation"
    }
  ],
  "metadata": {
    "version": "1.0",
    "exported": "2025-01-15T10:00:00Z",
    "author": "username",
    "total": 25,
    "filter": "confidence >= 0.8"
  }
}
```

## 导出报告 (Export Report)

```
Export Summary
==============
Output: ./instincts-export.json
Total instincts: X
Filtered: Y
Exported: Z

Categories:
- coding: N
- testing: N
- security: N
- git: N

Top Instincts (by confidence):
1. [trigger] (0.XX)
2. [trigger] (0.XX)
3. [trigger] (0.XX)
```

## 分享 (Sharing)

导出后：
- 直接分享 JSON 文件
- 上传到团队仓库
- 发布到直觉注册中心 (instinct registry)

---

**提示**：导出高置信度 (confidence >0.8) 的直觉 (instincts) 以获得更高质量的分享。
