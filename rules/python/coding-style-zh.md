---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: coding-style.md
translated_at: 2026-06-22
---
# Python 编码风格 (Python Coding Style)

> 本文件使用 Python 特定内容扩展了 [common/coding-style.md](../common/coding-style.md)。

## 标准 (Standards)

- 遵循 **PEP 8** 规范
- 所有函数签名使用**类型注解 (type annotations)**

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

## 格式化 (Formatting)

- 使用 **black** 进行代码格式化
- 使用 **isort** 对导入进行排序
- 使用 **ruff** 进行代码检查

## 参考 (Reference)

有关全面的 Python 惯用语法和模式，请参见技能：`python-patterns`。
