---
description: "扩展通用规则的 Python 模式"
globs: ["**/*.py", "**/*.pyi"]
alwaysApply: false
translated_from: python-patterns.md
translated_at: 2026-06-21
---
# Python 模式（Python Patterns）

> 此文件用 Python 特定内容扩展了通用模式规则。

## 协议（Protocol (Duck Typing)）

```python
from typing import Protocol

class Repository(Protocol):
    def find_by_id(self, id: str) -> dict | None: ...
    def save(self, entity: dict) -> dict: ...
```

## 数据类作为 DTO（Dataclasses as DTOs）

```python
from dataclasses import dataclass

@dataclass
class CreateUserRequest:
    name: str
    email: str
    age: int | None = None
```

## 上下文管理器与生成器（Context Managers & Generators）

- 使用上下文管理器（`with` 语句）管理资源
- 使用生成器实现惰性求值和高效内存迭代

## 参考（Reference）

有关包括装饰器、并发和包组织在内的完整模式，请参阅技能：`python-patterns`。
