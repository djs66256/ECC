---
name: python-testing
description: 使用 pytest、TDD (Test-Driven Development) 方法论、fixture、mocking、参数化 (parametrization) 和覆盖率 (coverage) 需求的 Python 测试策略。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Python 测试模式 (Python Test Patterns)

使用 pytest、TDD (Test-Driven Development) 方法论和最佳实践为 Python 应用程序提供全面的测试策略。

## 何时使用 (When to Use)

- 编写新 Python 代码时（遵循 TDD：红、绿、重构 (red, green, refactor)）
- 为 Python 项目设计测试套件 (test suite) 时
- 审查 Python 测试覆盖率 (test coverage) 时
- 搭建测试基础设施时

## 基本测试理念 (Core Testing Philosophy)

### 测试驱动开发 (Test-Driven Development, TDD)

始终遵循 TDD 循环：

1. **RED (红)**：为期望的行为编写一个失败的测试
2. **GREEN (绿)**：编写最简代码使测试通过
3. **REFACTOR (重构)**：保持测试通过的同时改进代码

```python
# 步骤 1: 编写失败的测试 (RED)
def test_add_numbers():
    result = add(2, 3)
    assert result == 5

# 步骤 2: 编写最简实现 (GREEN)
def add(a, b):
    return a + b

# 步骤 3: 必要时重构 (REFACTOR)
```

### 覆盖率要求 (Coverage Requirements)

- **目标**：80%+ 代码覆盖率
- **关键路径**：需要 100% 覆盖率
- 使用 `pytest --cov` 衡量覆盖率

```bash
pytest --cov=mypackage --cov-report=term-missing --cov-report=html
```

## pytest 基础 (pytest Fundamentals)

### 基本测试结构 (Basic Test Structure)

```python
import pytest

def test_addition():
    """基本加法测试。"""
    assert 2 + 2 == 4

def test_string_uppercase():
    """字符串大写测试。"""
    text = "hello"
    assert text.upper() == "HELLO"

def test_list_append():
    """列表追加测试。"""
    items = [1, 2, 3]
    items.append(4)
    assert 4 in items
    assert len(items) == 4
```

### 断言 (Assertions)

```python
# 相等性
assert result == expected

# 不等性
assert result != unexpected

# 真值
assert result  # Truthy
assert not result  # Falsy
assert result is True  # 严格为 True
assert result is False  # 严格为 False
assert result is None  # 严格为 None

# 成员关系
assert item in collection
assert item not in collection

# 比较
assert result > 0
assert 0 <= result <= 100

# 类型检查
assert isinstance(result, str)

# 异常测试 (推荐方式)
with pytest.raises(ValueError):
    raise ValueError("error message")

# 检查异常消息
with pytest.raises(ValueError, match="invalid input"):
    raise ValueError("invalid input provided")

# 检查异常属性
with pytest.raises(ValueError) as exc_info:
    raise ValueError("error message")
assert str(exc_info.value) == "error message"
```

## Fixture

### 基本 Fixture 使用 (Basic Fixture Usage)

```python
import pytest

@pytest.fixture
def sample_data():
    """提供示例数据的 fixture。"""
    return {"name": "Alice", "age": 30}

def test_sample_data(sample_data):
    """使用 fixture 的测试。"""
    assert sample_data["name"] == "Alice"
    assert sample_data["age"] == 30
```

### 带 Setup/Teardown 的 Fixture

```python
@pytest.fixture
def database():
    """带 setup 和 teardown 的 fixture。"""
    # Setup
    db = Database(":memory:")
    db.create_tables()
    db.insert_test_data()

    yield db  # 提供给测试

    # Teardown
    db.close()

def test_database_query(database):
    """测试数据库操作。"""
    result = database.query("SELECT * FROM users")
    assert len(result) > 0
```

### Fixture 作用域 (Fixture Scopes)

```python
# Function scope (默认) - 每个测试运行一次
@pytest.fixture
def temp_file():
    with open("temp.txt", "w") as f:
        yield f
    os.remove("temp.txt")

# Module scope - 每个模块运行一次
@pytest.fixture(scope="module")
def module_db():
    db = Database(":memory:")
    db.create_tables()
    yield db
    db.close()

# Session scope - 每个测试会话运行一次
@pytest.fixture(scope="session")
def shared_resource():
    resource = ExpensiveResource()
    yield resource
    resource.cleanup()
```

### 参数化 Fixture (Parameterized Fixtures)

```python
@pytest.fixture(params=[1, 2, 3])
def number(request):
    """参数化 fixture。"""
    return request.param

def test_numbers(number):
    """测试对每个参数运行 3 次。"""
    assert number > 0
```

### 使用多个 Fixture

```python
@pytest.fixture
def user():
    return User(id=1, name="Alice")

@pytest.fixture
def admin():
    return User(id=2, name="Admin", role="admin")

def test_user_admin_interaction(user, admin):
    """使用多个 fixture 的测试。"""
    assert admin.can_manage(user)
```

### Autouse Fixture

```python
@pytest.fixture(autouse=True)
def reset_config():
    """每次测试前自动运行。"""
    Config.reset()
    yield
    Config.cleanup()

def test_without_fixture_call():
    # reset_config 会自动运行
    assert Config.get_setting("debug") is False
```

### 用于共享 Fixture 的 Conftest.py

```python
# tests/conftest.py
import pytest

@pytest.fixture
def client():
    """所有测试共享的 fixture。"""
    app = create_app(testing=True)
    with app.test_client() as client:
        yield client

@pytest.fixture
def auth_headers(client):
    """为 API 测试创建认证头。"""
    response = client.post("/api/login", json={
        "username": "test",
        "password": "test"
    })
    token = response.json["token"]
    return {"Authorization": f"Bearer {token}"}
```

## 参数化 (Parametrization)

### 基本参数化

```python
@pytest.mark.parametrize("input,expected", [
    ("hello", "HELLO"),
    ("world", "WORLD"),
    ("PyThOn", "PYTHON"),
])
def test_uppercase(input, expected):
    """测试对不同输入运行 3 次。"""
    assert input.upper() == expected
```

### 多个参数

```python
@pytest.mark.parametrize("a,b,expected", [
    (2, 3, 5),
    (0, 0, 0),
    (-1, 1, 0),
    (100, 200, 300),
])
def test_add(a, b, expected):
    """使用多个输入的加法测试。"""
    assert add(a, b) == expected
```

### 带 ID 的参数化

```python
@pytest.mark.parametrize("input,expected", [
    ("valid@email.com", True),
    ("invalid", False),
    ("@no-domain.com", False),
], ids=["valid-email", "missing-at", "missing-domain"])
def test_email_validation(input, expected):
    """使用可读测试 ID 的电子邮件验证测试。"""
    assert is_valid_email(input) is expected
```

### 参数化 Fixture

```python
@pytest.fixture(params=["sqlite", "postgresql", "mysql"])
def db(request):
    """针对多个数据库后端的测试。"""
    if request.param == "sqlite":
        return Database(":memory:")
    elif request.param == "postgresql":
        return Database("postgresql://localhost/test")
    elif request.param == "mysql":
        return Database("mysql://localhost/test")

def test_database_operations(db):
    """测试对每个数据库运行 3 次。"""
    result = db.query("SELECT 1")
    assert result is not None
```

## 标记 (Markers) 和测试选择

### 自定义标记

```python
# 标记慢速测试
@pytest.mark.slow
def test_slow_operation():
    time.sleep(5)

# 标记集成测试
@pytest.mark.integration
def test_api_integration():
    response = requests.get("https://api.example.com")
    assert response.status_code == 200

# 标记单元测试
@pytest.mark.unit
def test_unit_logic():
    assert calculate(2, 3) == 5
```

### 运行特定测试

```bash
# 只运行快速测试
pytest -m "not slow"

# 只运行集成测试
pytest -m integration

# 运行集成测试或慢速测试
pytest -m "integration or slow"

# 运行标记为单元但不慢的测试
pytest -m "unit and not slow"
```

### 在 pytest.ini 中配置标记

```ini
[pytest]
markers =
    slow: marks tests as slow
    integration: marks tests as integration tests
    unit: marks tests as unit tests
    django: marks tests as requiring Django
```

## Mocking 和 Patching (Mocking and Patching)

### 函数 Mocking

```python
from unittest.mock import patch, Mock

@patch("mypackage.external_api_call")
def test_with_mock(api_call_mock):
    """使用 mock 的外部 API 进行测试。"""
    api_call_mock.return_value = {"status": "success"}

    result = my_function()

    api_call_mock.assert_called_once()
    assert result["status"] == "success"
```

### 返回值 Mocking

```python
@patch("mypackage.Database.connect")
def test_database_connection(connect_mock):
    """使用 mock 的数据库连接进行测试。"""
    connect_mock.return_value = MockConnection()

    db = Database()
    db.connect()

    connect_mock.assert_called_once_with("localhost")
```

### 异常 Mocking

```python
@patch("mypackage.api_call")
def test_api_error_handling(api_call_mock):
    """使用 mock 的异常进行错误处理测试。"""
    api_call_mock.side_effect = ConnectionError("Network error")

    with pytest.raises(ConnectionError):
        api_call()

    api_call_mock.assert_called_once()
```

### 上下文管理器 (Context Manager) Mocking

```python
@patch("builtins.open", new_callable=mock_open)
def test_file_reading(mock_file):
    """使用 mock 的 open 进行文件读取测试。"""
    mock_file.return_value.read.return_value = "file content"

    result = read_file("test.txt")

    mock_file.assert_called_once_with("test.txt", "r")
    assert result == "file content"
```

### 使用 Autospec

```python
@patch("mypackage.DBConnection", autospec=True)
def test_autospec(db_mock):
    """使用 autospec 测试以捕获 API 误用。"""
    db = db_mock.return_value
    db.query("SELECT * FROM users")

    # 如果 DBConnection 没有 query 方法，此测试将失败
    db_mock.assert_called_once()
```

### Mock 类实例 (Mock Class Instances)

```python
class TestUserService:
    @patch("mypackage.UserRepository")
    def test_create_user(self, repo_mock):
        """使用 mock 的仓库进行用户创建测试。"""
        repo_mock.return_value.save.return_value = User(id=1, name="Alice")

        service = UserService(repo_mock.return_value)
        user = service.create_user(name="Alice")

        assert user.name == "Alice"
        repo_mock.return_value.save.assert_called_once()
```

### Mock Property

```python
@pytest.fixture
def mock_config():
    """创建带属性的 mock 对象。"""
    config = Mock()
    type(config).debug = PropertyMock(return_value=True)
    type(config).api_key = PropertyMock(return_value="test-key")
    return config

def test_with_mock_config(mock_config):
    """使用 mock 的配置属性进行测试。"""
    assert mock_config.debug is True
    assert mock_config.api_key == "test-key"
```

## 测试异步代码 (Testing Async Code)

### 使用 pytest-asyncio 进行异步测试

```python
import pytest

@pytest.mark.asyncio
async def test_async_function():
    """异步函数测试。"""
    result = await async_add(2, 3)
    assert result == 5

@pytest.mark.asyncio
async def test_async_with_fixture(async_client):
    """使用异步 fixture 进行异步测试。"""
    response = await async_client.get("/api/users")
    assert response.status_code == 200
```

### 异步 Fixture

```python
@pytest.fixture
async def async_client():
    """提供异步测试客户端的异步 fixture。"""
    app = create_app()
    async with app.test_client() as client:
        yield client

@pytest.mark.asyncio
async def test_api_endpoint(async_client):
    """使用异步 fixture 的测试。"""
    response = await async_client.get("/api/data")
    assert response.status_code == 200
```

### Mock 异步函数

```python
@pytest.mark.asyncio
@patch("mypackage.async_api_call")
async def test_async_mock(api_call_mock):
    """使用 mock 的异步函数测试。"""
    api_call_mock.return_value = {"status": "ok"}

    result = await my_async_function()

    api_call_mock.assert_awaited_once()
    assert result["status"] == "ok"
```

## 测试异常 (Testing Exceptions)

### 测试预期的异常

```python
def test_divide_by_zero():
    """测试除以零会引发 ZeroDivisionError。"""
    with pytest.raises(ZeroDivisionError):
        divide(10, 0)

def test_custom_exception():
    """测试带消息的自定义异常。"""
    with pytest.raises(ValueError, match="invalid input"):
        validate_input("invalid")
```

### 测试异常属性

```python
def test_exception_with_details():
    """测试带有自定义属性的异常。"""
    with pytest.raises(CustomError) as exc_info:
        raise CustomError("error", code=400)

    assert exc_info.value.code == 400
    assert "error" in str(exc_info.value)
```

## 测试副作用 (Testing Side Effects)

### 测试文件操作

```python
import tempfile
import os

def test_file_processing():
    """使用临时文件进行文件处理测试。"""
    with tempfile.NamedTemporaryFile(mode='w', delete=False, suffix='.txt') as f:
        f.write("test content")
        temp_path = f.name

    try:
        result = process_file(temp_path)
        assert result == "processed: test content"
    finally:
        os.unlink(temp_path)
```

### 使用 pytest 的 tmp_path Fixture 进行测试

```python
def test_with_tmp_path(tmp_path):
    """使用 pytest 内置的临时路径 fixture 进行测试。"""
    test_file = tmp_path / "test.txt"
    test_file.write_text("hello world")

    result = process_file(str(test_file))
    assert result == "hello world"
    # tmp_path 自动清理
```

### 使用 tmpdir Fixture 进行测试

```python
def test_with_tmpdir(tmpdir):
    """使用 pytest 的 tmpdir fixture 进行测试。"""
    test_file = tmpdir.join("test.txt")
    test_file.write("data")

    result = process_file(str(test_file))
    assert result == "data"
```

## 测试组织 (Test Organization)

### 目录结构

```
tests/
├── conftest.py                 # 共享的 fixture
├── __init__.py
├── unit/                       # 单元测试
│   ├── __init__.py
│   ├── test_models.py
│   ├── test_utils.py
│   └── test_services.py
├── integration/                # 集成测试
│   ├── __init__.py
│   ├── test_api.py
│   └── test_database.py
└── e2e/                        # 端到端测试
    ├── __init__.py
    └── test_user_flow.py
```

### 测试类 (Test Classes)

```python
class TestUserService:
    """将相关测试分组到一个类中。"""

    @pytest.fixture(autouse=True)
    def setup(self):
        """在该类中每个测试之前运行的 setup。"""
        self.service = UserService()

    def test_create_user(self):
        """用户创建测试。"""
        user = self.service.create_user("Alice")
        assert user.name == "Alice"

    def test_delete_user(self):
        """用户删除测试。"""
        user = User(id=1, name="Bob")
        self.service.delete_user(user)
        assert not self.service.user_exists(1)
```

## 最佳实践 (Best Practices)

### 应该做 (DO)

- **遵循 TDD**：先写测试再写代码 (红-绿-重构)
- **一次测试一件事**：每个测试应验证单一行为
- **使用描述性命名**：`test_user_login_with_invalid_credentials_fails`
- **使用 Fixture**：用 fixture 消除重复
- **Mock 外部依赖**：不依赖外部服务
- **测试边界情况**：空输入、None 值、边界条件
- **追求 80%+ 覆盖率**：重点关注关键路径
- **保持测试快速**：使用标记 (marker) 分离慢速测试

### 不应该做 (DO NOT)

- **不要测试实现**：测试行为而非内部结构
- **不要在测试中使用复杂条件**：保持测试简单
- **不要忽略测试失败**：所有测试必须通过
- **不要测试第三方代码**：信任库的正常运行
- **不要在测试之间共享状态**：测试必须独立
- **不要在测试中捕获异常**：使用 `pytest.raises`
- **不要使用打印语句**：使用断言 (assertion) 和 pytest 输出
- **不要编写过于脆弱的测试**：避免过度具体的 mock

## 常见模式 (Common Patterns)

### 测试 API 端点 (FastAPI/Flask)

```python
@pytest.fixture
def client():
    app = create_app(testing=True)
    return app.test_client()

def test_get_user(client):
    response = client.get("/api/users/1")
    assert response.status_code == 200
    assert response.json["id"] == 1

def test_create_user(client):
    response = client.post("/api/users", json={
        "name": "Alice",
        "email": "alice@example.com"
    })
    assert response.status_code == 201
    assert response.json["name"] == "Alice"
```

### 测试数据库操作

```python
@pytest.fixture
def db_session():
    """创建测试数据库会话。"""
    session = Session(bind=engine)
    session.begin_nested()
    yield session
    session.rollback()
    session.close()

def test_create_user(db_session):
    user = User(name="Alice", email="alice@example.com")
    db_session.add(user)
    db_session.commit()

    retrieved = db_session.query(User).filter_by(name="Alice").first()
    assert retrieved.email == "alice@example.com"
```

### 测试类方法

```python
class TestCalculator:
    @pytest.fixture
    def calculator(self):
        return Calculator()

    def test_add(self, calculator):
        assert calculator.add(2, 3) == 5

    def test_divide_by_zero(self, calculator):
        with pytest.raises(ZeroDivisionError):
            calculator.divide(10, 0)
```

## pytest 配置 (pytest Configuration)

### pytest.ini

```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts =
    --strict-markers
    --disable-warnings
    --cov=mypackage
    --cov-report=term-missing
    --cov-report=html
markers =
    slow: marks tests as slow
    integration: marks tests as integration tests
    unit: marks tests as unit tests
```

### pyproject.toml

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]
addopts = [
    "--strict-markers",
    "--cov=mypackage",
    "--cov-report=term-missing",
    "--cov-report=html",
]
markers = [
    "slow: marks tests as slow",
    "integration: marks tests as integration tests",
    "unit: marks tests as unit tests",
]
```

## 运行测试 (Running Tests)

```bash
# 运行所有测试
pytest

# 运行特定文件
pytest tests/test_utils.py

# 运行特定测试
pytest tests/test_utils.py::test_function

# 带详细输出运行
pytest -v

# 带覆盖率运行
pytest --cov=mypackage --cov-report=html

# 只运行快速测试
pytest -m "not slow"

# 运行到第一个失败为止
pytest -x

# 运行到 N 个失败为止
pytest --maxfail=3

# 运行上次失败的测试
pytest --lf

# 按模式运行测试
pytest -k "test_user"

# 出错时带调试器运行
pytest --pdb
```

## 快速参考 (Quick Reference)

| 模式 | 用途 |
|-------|----------|
| `pytest.raises()` | 测试预期的异常 |
| `@pytest.fixture()` | 创建可复用的测试 fixture |
| `@pytest.mark.parametrize()` | 使用多个输入运行测试 |
| `@pytest.mark.slow` | 标记慢速测试 |
| `pytest -m "not slow"` | 跳过慢速测试 |
| `@patch()` | Mock 函数和类 |
| `tmp_path` fixture | 自动临时目录 |
| `pytest --cov` | 生成覆盖率报告 |
| `assert` | 简单可读的断言 |

**记住**：测试也是代码。保持整洁、可读和易于维护。好的测试能捕获 bug；优秀的测试能预防 bug。
