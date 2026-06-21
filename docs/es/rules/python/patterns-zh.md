---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: patterns.md
translated_at: 2026-06-21
---

# Python 模式 (Python Patterns)

> 本文件以 Python 专属内容扩展了 [common/patterns.md](../common/patterns.md)。

## Protocol（鸭子类型）

```python
from typing import Protocol

class Repository(Protocol):
    def find_by_id(self, id: str) -> dict | None: ...
    def save(self, entity: dict) -> dict: ...
```

## 作为 DTO 的数据类 (Dataclasses as DTOs)

```python
from dataclasses import dataclass

@dataclass
class CreateUserRequest:
    name: str
    email: str
    age: int | None = None
```

## 上下文管理器与生成器 (Context Managers and Generators)

- 使用上下文管理器（`with` 语句）管理资源
- 使用生成器实现惰性求值（lazy evaluation）和高效内存迭代

## 参考

完整的模式列表（包括装饰器、并发和包组织）请参阅 skill: `python-patterns`。
