---
inclusion: fileMatch
fileMatchPattern: "*.py"
description: 扩展通用规则的 Python 模式
translated_from: python-patterns.md
translated_at: 2026-06-21
---

# Python 模式 (Python Patterns)

> 本文件以 Python 特定内容扩展了通用模式规则。

## 协议（鸭子类型，Protocol / Duck Typing）

```python
from typing import Protocol

class Repository(Protocol):
    def find_by_id(self, id: str) -> dict | None: ...
    def save(self, entity: dict) -> dict: ...
```

## 数据类作为 DTO (Dataclasses as DTOs)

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
- 使用生成器实现惰性求值和内存高效的迭代

## 参考 (Reference)

请参阅技能：`python-patterns` 以获取全面模式，包括装饰器、并发和包组织。
