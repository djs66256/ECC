---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: patterns.md
translated_at: 2026-06-22
---

# Python 模式 (Python Patterns)

> 此文件以 Python 特定内容扩展了 [common/patterns.md](../common/patterns.md)。

## 协议 (Protocol)（鸭子类型）

```python
from typing import Protocol

class Repository(Protocol):
    def find_by_id(self, id: str) -> dict | None: ...
    def save(self, entity: dict) -> dict: ...
```

## 数据类作为 DTO

```python
from dataclasses import dataclass

@dataclass
class CreateUserRequest:
    name: str
    email: str
    age: int | None = None
```

## 上下文管理器与生成器 (Context Managers & Generators)

- 使用上下文管理器（`with` 语句）进行资源管理
- 使用生成器实现惰性求值和高效内存迭代

## 参考 (Reference)

参见技能：`python-patterns` 以获取完整模式，包括装饰器、并发和包组织。
