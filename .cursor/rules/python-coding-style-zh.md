---
description: "扩展通用规则的 Python 编码风格"
globs: ["**/*.py", "**/*.pyi"]
alwaysApply: false
translated_from: python-coding-style.md
translated_at: 2026-06-21
---
# Python 编码风格

> 本文件以 Python 特定内容扩展通用编码风格规则。

## 标准

- 遵循 **PEP 8** 约定
- 在所有函数签名上使用**类型注解（type annotations）**

## 不可变性（Immutability）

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

## 格式化（Formatting）

- **black** 用于代码格式化
- **isort** 用于导入排序
- **ruff** 用于代码检查

## 参考（Reference）

参见技能：`python-patterns` 获取全面的 Python 惯用法和模式。
