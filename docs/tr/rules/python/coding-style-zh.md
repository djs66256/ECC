---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: coding-style.md
translated_at: 2026-06-22
---

# Python 编码风格

> 此文件扩展了 [common/coding-style.md](../common/coding-style.md) 中与 Python 相关的内容。

## 标准

- 遵循 **PEP 8** 约定
- 在所有函数签名中使用 **类型注解 (type annotations)**

## 不可变性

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

- 使用 **black** 进行代码格式化
- 使用 **isort** 进行导入排序
- 使用 **ruff** 进行代码检查

## 参考

关于全面的 Python 惯用语法和模式，请参考 skill: `python-patterns` 文件。
