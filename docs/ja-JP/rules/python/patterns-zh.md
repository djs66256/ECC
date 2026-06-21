---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: patterns.md
translated_at: 2026-06-21
---
# Python 模式 (Python Patterns)

> 此文件使用 Python 特定的内容扩展了 [common/patterns.md](../common/patterns.md)。

## Protocol（鸭子类型）

```python
from typing import Protocol

class Repository(Protocol):
    def find_by_id(self, id: str) -> dict | None: ...
    def save(self, entity: dict) -> dict: ...
```

## 作为 DTO 的 Dataclass

```python
from dataclasses import dataclass

@dataclass
class CreateUserRequest:
    name: str
    email: str
    age: int | None = None
```

## 上下文管理器与生成器

- 资源管理使用上下文管理器（`with` 语句）
- 延迟求值和内存高效的迭代使用生成器

## 参考

请参考技能 `python-patterns`，了解包括装饰器、并发处理和包结构在内的综合模式。
