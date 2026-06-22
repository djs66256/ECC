---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: patterns.md
translated_at: 2026-06-22
---

# Python 模式 (Patterns)

> 此文件扩展了 [common/patterns.md](../common/patterns.md)，增加了 Python 特定的内容。

## Protocol（鸭子类型，Duck Typing）

```python
from typing import Protocol

class Repository(Protocol):
    def find_by_id(self, id: str) -> dict | None: ...
    def save(self, entity: dict) -> dict: ...
```

## 以 Dataclass 作为 DTO

```python
from dataclasses import dataclass

@dataclass
class CreateUserRequest:
    name: str
    email: str
    age: int | None = None
```

## 上下文管理器 (Context Manager) 与生成器 (Generator)

- 使用上下文管理器（`with` 语句）管理资源
- 使用生成器实现惰性求值（Lazy Evaluation）和内存高效的迭代

## 参考

关于修饰器（Decorator）、并发（Concurrency）和包组织（Package Organization）等更多模式，请参阅 skill：`python-patterns` 文件。
