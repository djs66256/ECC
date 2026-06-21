---
name: python-patterns
description: >
  Python 特定的设计模式与最佳实践，包括协议 (Protocol)、数据类 (Dataclass)、
  上下文管理器 (Context Manager)、装饰器 (Decorator)、异步/等待 (Async/Await)、
  类型提示 (Type Hint) 和包组织。适用于 Python 代码编写时应用 Pythonic 模式。
metadata:
  origin: ECC
  globs: ["**/*.py", "**/*.pyi"]
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Python 模式 (Python Patterns)

> 本技能提供全面的 Python 模式，将通用设计原则与 Python 专属惯用法相结合。

## 协议（鸭子类型）(Protocol)

使用 `Protocol` 实现结构子类型化（带类型提示的鸭子类型）：

```python
from typing import Protocol

class Repository(Protocol):
    def find_by_id(self, id: str) -> dict | None: ...
    def save(self, entity: dict) -> dict: ...

# 任何包含这些方法的类都满足该协议
class UserRepository:
    def find_by_id(self, id: str) -> dict | None:
        # 实现
        pass

    def save(self, entity: dict) -> dict:
        # 实现
        pass

def process_entity(repo: Repository, id: str) -> None:
    entity = repo.find_by_id(id)
    # ... 处理
```

**优势：**
- 无需继承即可获得类型安全
- 灵活、低耦合的代码
- 易于测试和模拟

## 数据类作为 DTO (Dataclasses as DTOs)

使用 `dataclass` 定义数据传输对象和值对象：

```python
from dataclasses import dataclass, field
from typing import Optional

@dataclass
class CreateUserRequest:
    name: str
    email: str
    age: Optional[int] = None
    tags: list[str] = field(default_factory=list)

@dataclass(frozen=True)
class User:
    """不可变的用户实体"""
    id: str
    name: str
    email: str
```

**特性：**
- 自动生成 `__init__`、`__repr__`、`__eq__`
- `frozen=True` 实现不可变性
- `field()` 用于复杂默认值
- 类型提示用于校验

## 上下文管理器 (Context Managers)

使用上下文管理器（`with` 语句）进行资源管理：

```python
from contextlib import contextmanager
from typing import Generator

@contextmanager
def database_transaction(db) -> Generator[None, None, None]:
    """数据库事务的上下文管理器"""
    try:
        yield
        db.commit()
    except Exception:
        db.rollback()
        raise

# 使用
with database_transaction(db):
    db.execute("INSERT INTO users ...")
```

**基于类的上下文管理器：**

```python
class FileProcessor:
    def __init__(self, filename: str):
        self.filename = filename
        self.file = None

    def __enter__(self):
        self.file = open(self.filename, 'r')
        return self.file

    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.file:
            self.file.close()
        return False  # 不抑制异常
```

## 生成器 (Generators)

使用生成器实现惰性求值和内存高效迭代：

```python
def read_large_file(filename: str):
    """逐行读取大文件的生成器"""
    with open(filename, 'r') as f:
        for line in f:
            yield line.strip()

# 内存高效处理
for line in read_large_file('huge.txt'):
    process(line)
```

**生成器表达式：**

```python
# 替代列表推导式
squares = (x**2 for x in range(1000000))  # 惰性求值

# 管道模式
numbers = (x for x in range(100))
evens = (x for x in numbers if x % 2 == 0)
squares = (x**2 for x in evens)
```

## 装饰器 (Decorators)

### 函数装饰器

```python
from functools import wraps
import time

def timing(func):
    """测量执行时间的装饰器"""
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} 耗时 {end - start:.2f}秒")
        return result
    return wrapper

@timing
def slow_function():
    time.sleep(1)
```

### 类装饰器

```python
def singleton(cls):
    """将类转换为单例的装饰器"""
    instances = {}

    @wraps(cls)
    def get_instance(*args, **kwargs):
        if cls not in instances:
            instances[cls] = cls(*args, **kwargs)
        return instances[cls]

    return get_instance

@singleton
class Config:
    pass
```

## 异步/等待 (Async/Await)

### 异步函数 (Async Functions)

```python
import asyncio
from typing import List

async def fetch_user(user_id: str) -> dict:
    """用于 I/O 密集型操作的异步函数"""
    await asyncio.sleep(0.1)  # 模拟网络调用
    return {"id": user_id, "name": "Alice"}

async def fetch_all_users(user_ids: List[str]) -> List[dict]:
    """使用 asyncio.gather 实现并发执行"""
    tasks = [fetch_user(uid) for uid in user_ids]
    return await asyncio.gather(*tasks)

# 运行异步代码
asyncio.run(fetch_all_users(["1", "2", "3"]))
```

### 异步上下文管理器 (Async Context Managers)

```python
class AsyncDatabase:
    async def __aenter__(self):
        await self.connect()
        return self

    async def __aexit__(self, exc_type, exc_val, exc_tb):
        await self.disconnect()

async with AsyncDatabase() as db:
    await db.query("SELECT * FROM users")
```

## 类型提示 (Type Hints)

### 高级类型提示 (Advanced Type Hints)

```python
from typing import TypeVar, Generic, Callable, ParamSpec, Concatenate

T = TypeVar('T')
P = ParamSpec('P')

class Repository(Generic[T]):
    """通用仓储模式"""
    def __init__(self, entity_type: type[T]):
        self.entity_type = entity_type

    def find_by_id(self, id: str) -> T | None:
        # 实现
        pass

# 类型安全的装饰器
def log_call(func: Callable[P, T]) -> Callable[P, T]:
    @wraps(func)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> T:
        print(f"正在调用 {func.__name__}")
        return func(*args, **kwargs)
    return wrapper
```

### 联合类型（Python 3.10+）(Union Types)

```python
def process(value: str | int | None) -> str:
    match value:
        case str():
            return value.upper()
        case int():
            return str(value)
        case None:
            return "empty"
```

## 依赖注入 (Dependency Injection)

### 构造函数注入 (Constructor Injection)

```python
class UserService:
    def __init__(
        self,
        repository: Repository,
        logger: Logger,
        cache: Cache | None = None
    ):
        self.repository = repository
        self.logger = logger
        self.cache = cache

    def get_user(self, user_id: str) -> User | None:
        if self.cache:
            cached = self.cache.get(user_id)
            if cached:
                return cached

        user = self.repository.find_by_id(user_id)
        if user and self.cache:
            self.cache.set(user_id, user)

        return user
```

## 包组织 (Package Organization)

### 项目结构 (Project Structure)

```
project/
├── src/
│   └── mypackage/
│       ├── __init__.py
│       ├── domain/          # 业务逻辑
│       │   ├── __init__.py
│       │   └── models.py
│       ├── services/        # 应用服务
│       │   ├── __init__.py
│       │   └── user_service.py
│       └── infrastructure/  # 外部依赖
│           ├── __init__.py
│           └── database.py
├── tests/
│   ├── unit/
│   └── integration/
├── pyproject.toml
└── README.md
```

### 模块导出 (Module Exports)

```python
# __init__.py
from .models import User, Product
from .services import UserService

__all__ = ['User', 'Product', 'UserService']
```

## 错误处理 (Error Handling)

### 自定义异常 (Custom Exceptions)

```python
class DomainError(Exception):
    """领域错误的基异常"""
    pass

class UserNotFoundError(DomainError):
    """用户未找到时抛出"""
    def __init__(self, user_id: str):
        self.user_id = user_id
        super().__init__(f"用户 {user_id} 未找到")

class ValidationError(DomainError):
    """校验失败时抛出"""
    def __init__(self, field: str, message: str):
        self.field = field
        self.message = message
        super().__init__(f"{field}: {message}")
```

### 异常组（Python 3.11+）(Exception Groups)

```python
try:
    # 多个操作
    pass
except* ValueError as eg:
    # 处理所有 ValueError 实例
    for exc in eg.exceptions:
        print(f"ValueError: {exc}")
except* TypeError as eg:
    # 处理所有 TypeError 实例
    for exc in eg.exceptions:
        print(f"TypeError: {exc}")
```

## 属性装饰器 (Property Decorators)

```python
class User:
    def __init__(self, name: str):
        self._name = name
        self._email = None

    @property
    def name(self) -> str:
        """只读属性"""
        return self._name

    @property
    def email(self) -> str | None:
        return self._email

    @email.setter
    def email(self, value: str) -> None:
        if '@' not in value:
            raise ValueError("无效的邮箱地址")
        self._email = value
```

## 函数式编程 (Functional Programming)

### 高阶函数 (Higher-Order Functions)

```python
from functools import reduce
from typing import Callable, TypeVar

T = TypeVar('T')
U = TypeVar('U')

def pipe(*functions: Callable) -> Callable:
    """从左到右组合函数"""
    def inner(arg):
        return reduce(lambda x, f: f(x), functions, arg)
    return inner

# 使用
process = pipe(
    str.strip,
    str.lower,
    lambda s: s.replace(' ', '_')
)
result = process("  Hello World  ")  # "hello_world"
```

## 何时使用本技能 (When to Use This Skill)

- 设计 Python API 和包
- 实现异步/并发系统
- 组织 Python 项目结构
- 编写 Pythonic 代码
- 重构 Python 代码库
- 类型安全的 Python 开发
