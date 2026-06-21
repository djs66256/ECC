---
description: 关于PEP 8合规、类型提示、安全性和Python惯用用法的全面Python代码审查。调用python-reviewer代理。
translated_from: python-review.md
translated_at: 2026-06-21
---

# Python Code Review

此命令调用 **python-reviewer** 代理，进行针对Python的全面代码审查。

## 此命令的功能

1. **识别Python变更**：通过 `git diff` 检测变更的 `.py` 文件
2. **执行静态分析**：运行 `ruff`、`mypy`、`pylint`、`black --check`
3. **安全扫描**：检查SQL注入、命令注入、不安全的反序列化
4. **类型安全性审查**：分析类型提示和mypy错误
5. **Pythonic代码检查**：确保代码遵循PEP 8和Python最佳实践
6. **生成报告**：按严重级别分类问题

## 使用时机

在以下情况下使用 `/python-review`：
- 创建或修改了Python代码之后
- 在提交Python变更之前
- 审查包含Python代码的拉取请求时
- 接手新的Python代码库时
- 学习Pythonic模式和惯用用法时

## 审查类别

### CRITICAL（必须修复）
- SQL/命令注入漏洞
- 不安全的eval/exec使用
- Pickle的不安全反序列化
- 硬编码的凭据
- YAML的不安全加载
- 隐藏错误的裸except子句

### HIGH（建议修复）
- 公开函数缺少类型提示
- 可变默认参数
- 静默吞没异常
- 未对资源使用上下文管理器
- 使用C风格循环而非推导式
- 使用type()而非isinstance()
- 无锁的竞态条件

### MEDIUM（考虑修复）
- PEP 8格式违规
- 公开函数缺少docstring
- 使用print语句而非logging
- 低效的字符串操作
- 未使用命名常量的魔法数字
- 未使用f-string进行格式化
- 不必要的列表创建

## 执行的自动检查

```bash
# 类型检查
mypy .

# 代码检查与格式化
ruff check .
black --check .
isort --check-only .

# 安全扫描
bandit -r .

# 依赖审计
pip-audit
safety check

# 测试
pytest --cov=app --cov-report=term-missing
```

## 使用示例

```text
User: /python-review

Agent:
# Python代码审查报告

## 审查的文件
- app/routes/user.py (已变更)
- app/services/auth.py (已变更)

## 静态分析结果
✓ ruff: 无问题
✓ mypy: 无错误
WARNING: black: 2个文件需要重新格式化
✓ bandit: 无安全问题

## 发现的问题

[CRITICAL] SQL注入漏洞
文件: app/routes/user.py:42
问题: 用户输入直接插入到SQL查询中
```python
query = f"SELECT * FROM users WHERE id = {user_id}"  # 错误
```
修复: 使用参数化查询
```python
query = "SELECT * FROM users WHERE id = %s"  # 正确
cursor.execute(query, (user_id,))
```

[HIGH] 可变默认参数
文件: app/services/auth.py:18
问题: 可变默认参数导致共享状态
```python
def process_items(items=[]):  # 错误
    items.append("new")
    return items
```
修复: 使用None作为默认值
```python
def process_items(items=None):  # 正确
    if items is None:
        items = []
    items.append("new")
    return items
```

[MEDIUM] 缺少类型提示
文件: app/services/auth.py:25
问题: 缺少类型注解的公开函数
```python
def get_user(user_id):  # 错误
    return db.find(user_id)
```
修复: 添加类型提示
```python
def get_user(user_id: str) -> Optional[User]:  # 正确
    return db.find(user_id)
```

[MEDIUM] 未使用上下文管理器
文件: app/routes/user.py:55
问题: 异常发生时文件不会被关闭
```python
f = open("config.json")  # 错误
data = f.read()
f.close()
```
修复: 使用上下文管理器
```python
with open("config.json") as f:  # 正确
    data = f.read()
```

## 摘要
- CRITICAL: 1
- HIGH: 1
- MEDIUM: 2

建议: FAIL: 在CRITICAL问题修复前阻止合并

## 需要格式化
运行: `black app/routes/user.py app/services/auth.py`
```

## 批准标准

| 状态 | 条件 |
|--------|-----------|
| PASS: 批准 | 无CRITICAL或HIGH问题 |
| WARNING: 警告 | 仅有MEDIUM问题（谨慎合并） |
| FAIL: 阻止 | 发现CRITICAL或HIGH问题 |

## 与其他命令的集成

- 首先使用 `/python-test` 确认测试通过
- 对于非特定于Python的问题，使用 `/code-review`
- 在提交前使用 `/python-review`
- 静态分析工具失败时使用 `/build-fix`

## 框架特定的审查

### Django项目
审查者检查以下内容：
- N+1查询问题（使用 `select_related` 和 `prefetch_related`）
- 模型变更缺少迁移
- 在ORM可用的情况下使用原生SQL
- 多步骤操作中缺少 `transaction.atomic()`

### FastAPI项目
审查者检查以下内容：
- CORS配置错误
- 用于请求验证的Pydantic模型
- 响应模型的准确性
- 正确使用async/await
- 依赖注入模式

### Flask项目
审查者检查以下内容：
- 上下文管理（app上下文、request上下文）
- 适当的错误处理
- Blueprint组织
- 配置管理

## 相关

- Agent: `agents/python-reviewer.md`
- Skills: `skills/python-patterns/`, `skills/python-testing/`

## 常见修复

### 添加类型提示
```python
# 修改前
def calculate(x, y):
    return x + y

# 修改后
from typing import Union

def calculate(x: Union[int, float], y: Union[int, float]) -> Union[int, float]:
    return x + y
```

### 使用上下文管理器
```python
# 修改前
f = open("file.txt")
data = f.read()
f.close()

# 修改后
with open("file.txt") as f:
    data = f.read()
```

### 使用列表推导式
```python
# 修改前
result = []
for item in items:
    if item.active:
        result.append(item.name)

# 修改后
result = [item.name for item in items if item.active]
```

### 修复可变默认参数
```python
# 修改前
def append(value, items=[]):
    items.append(value)
    return items

# 修改后
def append(value, items=None):
    if items is None:
        items = []
    items.append(value)
    return items
```

### 使用f-string（Python 3.6+）
```python
# 修改前
name = "Alice"
greeting = "Hello, " + name + "!"
greeting2 = "Hello, {}".format(name)

# 修改后
greeting = f"Hello, {name}!"
```

### 修复循环内的字符串拼接
```python
# 修改前
result = ""
for item in items:
    result += str(item)

# 修改后
result = "".join(str(item) for item in items)
```

## Python版本兼容性

审查者会在代码使用新的Python版本特性时进行提示：

| 特性 | 最低Python版本 |
|---------|----------------|
| 类型提示 | 3.5+ |
| f-string | 3.6+ |
| 海象运算符 (`:=`) | 3.8+ |
| 仅位置参数 | 3.8+ |
| Match语句 | 3.10+ |
| 类型联合 (`x | None`) | 3.10+ |

请确认项目的 `pyproject.toml` 或 `setup.py` 指定了正确的最低Python版本。
