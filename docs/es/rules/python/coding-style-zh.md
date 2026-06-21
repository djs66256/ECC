---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: coding-style.md
translated_at: 2026-06-21
---

# Python 代码风格 (Python Coding Style)

> 此文件使用 Python 特定内容扩展了 [common/coding-style.md](../common/coding-style.md)。

## 标准

- 遵循 **PEP 8** 约定
- 在所有函数签名中使用**类型注解**

## 不可变性 (Immutability)

优先使用不可变数据结构：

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

- **black** 用于代码格式化
- **isort** 用于导入排序
- **ruff** 用于代码检查

## 参考

查看 skill：`python-patterns` 以获取完整的 Python 惯用语法和模式。
