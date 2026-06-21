---
name: dmux-workflows
description: 协调多个AI代理（Agent）与任务聚合工作流。在多个工作单元（Worker）间分配任务、处理错误、合并结果。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# dmux 工作流

用于协调多个代理（Agent）与任务聚合处理。

## 使用时机

- 并行执行多个任务
- 协调大规模工作流
- 在代理（Agent）之间分配任务
- 错误处理与重试
- 结果的合并与整合

## 架构

```
Input Task
    ↓
[Dispatcher]
    ↓
├─ Worker 1 → Task A
├─ Worker 2 → Task B
├─ Worker 3 → Task C
    ↓
[Result Merger]
    ↓
Unified Output
```

## 实现

### 1. 任务定义

```python
tasks = [
    Task(id=1, work="process data A"),
    Task(id=2, work="process data B"),
    Task(id=3, work="process data C"),
]
```

### 2. 分发 (Dispatch)

```python
dispatcher.run_parallel(tasks, workers=3)
```

### 3. 结果 (Results)

```python
results = dispatcher.get_results()
merged = merge_results(results)
```

## 最佳实践

- [ ] 适当设置任务粒度
- [ ] 错误处理
- [ ] 日志记录
- [ ] 监控
- [ ] 超时管理

详细信息请参阅文档。
