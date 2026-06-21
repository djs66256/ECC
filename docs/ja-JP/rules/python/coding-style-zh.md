---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: coding-style.md
translated_at: 2026-06-21
---

# Python 编码风格 (Python Coding Style)

> 此文件以 [common/coding-style.md](../common/coding-style.md) 的通用规则为基础，并扩展了 Python 特有的内容。

## 标准

- 遵循 **PEP 8** 规范
- 所有函数签名使用**类型注解 (type annotations)**

## 不可变性

优先使用不可变数据结构:

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class User:
    name: str
    email: str

from typing import NamedTuple

class Point(NamedTuple):
    x: float
    y: float
```

## 格式化

- **black** — 代码格式化
- **isort** — 导入排序
- **ruff** — 代码检查 (linting)

## 参考

技能: 请参阅 `python-patterns` 以了解全面的 Python 惯用法和模式。
