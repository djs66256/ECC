---
name: python-testing
description: 使用 pytest、TDD 方法论、fixtures、mocking、参数化及覆盖率要求的 Python 测试策略。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Python 测试模式 (Python Testing Patterns)

使用 pytest、TDD (Test-Driven Development) 方法论和最佳实践的完整 Python 应用测试策略。

## 何时使用 (When to Use)

- 编写新的 Python 代码（遵循 TDD：红、绿、重构）
- 为 Python 项目设计测试套件
- 审查 Python 测试覆盖率
- 配置测试基础设施

## 测试核心哲学 (Testing Philosophy)

### 测试驱动开发 (TDD, Test-Driven Development)

始终遵循 TDD 周期：

1. **红 (RED)**：为期望行为编写一个会失败的测试
2. **绿 (GREEN)**：编写让测试通过的最少代码
3. **重构 (REFACTOR)**：在保持测试通过的前提下改进代码

```python
# 步骤 1：编写失败的测试（红）
def test_add_numbers():
    result = add(2, 3)
    assert result == 5

# 步骤 2：编写最小实现（绿）
def add(a, b):
    return a + b

# 步骤 3：必要时重构（重构）
```

### 覆盖率要求 (Coverage Requirements)

- **目标**：80%+ 代码覆盖率
- **关键路径**：要求 100% 覆盖率
- 使用 `pytest --cov` 衡量覆盖率

```bash
pytest --cov=mypackage --cov-report=term-missing --cov-report=html
```

## pytest 基础 (pytest Fundamentals)

### 基本测试结构

```python
import pytest

def test_addition():
    """测试基本加法"""
    assert 2 + 2 == 4

def test_string_uppercase():
    """测试大写转换"""
    text = "hello"
    assert text.upper() == "HELLO"

def test_list_append():
    """测试列表追加"""
    items = [1, 2, 3]
    items.append(4)
    assert 4 in items
    assert len(items) == 4
```

### 断言 (Assertions)

```python
# 相等性
assert result == expected

# 不相等
assert result != unexpected

# 真值性
assert result  # 真值
assert not result  # 假值
assert result is True  # 精确为 True
assert result is False  # 精确为 False
assert result is None  # 精确为 None

# 成员关系
assert item in collection
assert item not in collection

# 比较
assert result > 0
assert 0 <= result <= 100

# 类型检查
assert isinstance(result, str)

# 异常测试（推荐方法）
with pytest.raises(ValueError):
    raise ValueError("error message")

# 验证异常消息
with pytest.raises(ValueError, match="invalid input"):
    raise ValueError("invalid input provided")
```

## Fixtures

### Fixture 基本用法

```python
import pytest

@pytest.fixture
def sample_data():
    """提供示例数据的 Fixture"""
    return {"name": "Alice", "age": 30}

def test_sample_data(sample_data):
    """使用 Fixture 进行测试"""
    assert sample_data["name"] == "Alice"
    assert sample_data["age"] == 30
```

### 带 Setup/Teardown 的 Fixture

```python
@pytest.fixture
def database():
    """带 setup 和 teardown 的 Fixture"""
    # Setup
    db = Database(":memory:")
    db.create_tables()
    db.insert_test_data()

    yield db  # 提供给测试使用

    # Teardown
    db.close()

def test_database_query(database):
    """测试数据库操作"""
    result = database.query("SELECT * FROM users")
    assert len(result) > 0
```

### Fixture 作用域 (Fixture Scopes)

```python
# 函数作用域（默认）- 每个测试执行一次
@pytest.fixture
def temp_file():
    with open("temp.txt", "w") as f:
        yield f
    os.remove("temp.txt")

# 模块作用域 - 每个模块执行一次
@pytest.fixture(scope="module")
def module_db():
    db = Database(":memory:")
    db.create_tables()
    yield db
    db.close()

# 会话作用域 - 每个测试会话执行一次
@pytest.fixture(scope="session")
def shared_resource():
    resource = ExpensiveResource()
    yield resource
    resource.cleanup()
```

### 参数化 Fixture

```python
@pytest.fixture(params=[1, 2, 3])
def number(request):
    """参数化 Fixture"""
    return request.param

def test_numbers(number):
    """该测试会执行 3 次，每个参数一次"""
    assert number > 0
```

### 自动使用 Fixtures (Autouse Fixtures)

```python
@pytest.fixture(autouse=True)
def reset_config():
    """每次测试前自动执行"""
    Config.reset()
    yield
    Config.cleanup()

def test_without_fixture_call():
    # reset_config 会自动执行
    assert Config.get_setting("debug") is False
```

### Conftest.py 用于共享 Fixtures

```python
# tests/conftest.py
import pytest

@pytest.fixture
def client():
    """所有测试共享的 Fixture"""
    app = create_app(testing=True)
    with app.test_client() as client:
        yield client

@pytest.fixture
def auth_headers(client):
    """为 API 测试生成认证头"""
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
    """该测试使用不同的输入执行 3 次"""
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
    """使用多个输入测试加法"""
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
    """使用可读 ID 测试电子邮件验证"""
    assert is_valid_email(input) is expected
```

## 标记与测试选择 (Markers and Test Selection)

### 自定义标记 (Custom Markers)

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
# 仅运行快速测试
pytest -m "not slow"

# 仅运行集成测试
pytest -m integration

# 运行集成测试或慢速测试
pytest -m "integration or slow"
```

### 在 pytest.ini 中配置 Markers

```ini
[pytest]
markers =
    slow: marks tests as slow
    integration: marks tests as integration tests
    unit: marks tests as unit tests
```

## Mocking 和 Patching

### 函数 Mocking

```python
from unittest.mock import patch, Mock

@patch("mypackage.external_api_call")
def test_with_mock(api_call_mock):
    """测试带有 mock 外部 API 的情况"""
    api_call_mock.return_value = {"status": "success"}

    result = my_function()

    api_call_mock.assert_called_once()
    assert result["status"] == "success"
```

### 异常 Mocking

```python
@patch("mypackage.api_call")
def test_api_error_handling(api_call_mock):
    """测试带有 mock 异常的錯誤处理"""
    api_call_mock.side_effect = ConnectionError("Network error")

    with pytest.raises(ConnectionError):
        api_call()

    api_call_mock.assert_called_once()
```

### 上下文管理器 Mocking

```python
@patch("builtins.open", new_callable=mock_open)
def test_file_reading(mock_file):
    """测试使用 mock open 的文件读取"""
    mock_file.return_value.read.return_value = "file content"

    result = read_file("test.txt")

    mock_file.assert_called_once_with("test.txt", "r")
    assert result == "file content"
```

### 使用 Autospec

```python
@patch("mypackage.DBConnection", autospec=True)
def test_autospec(db_mock):
    """使用 autospec 测试以检测 API 误用"""
    db = db_mock.return_value
    db.query("SELECT * FROM users")

    db_mock.assert_called_once()
```

### 属性 Mock (Mocking Properties)

```python
@pytest.fixture
def mock_config():
    """创建带有属性的 Mock"""
    config = Mock()
    type(config).debug = PropertyMock(return_value=True)
    type(config).api_key = PropertyMock(return_value="test-key")
    return config
```

## 异步代码测试 (Testing Async Code)

### 使用 pytest-asyncio 进行异步测试

```python
import pytest

@pytest.mark.asyncio
async def test_async_function():
    """测试异步函数"""
    result = await async_add(2, 3)
    assert result == 5
```

### 异步 Fixture

```python
@pytest.fixture
async def async_client():
    """提供异步测试客户端的异步 Fixture"""
    app = create_app()
    async with app.test_client() as client:
        yield client
```

## 异常测试 (Testing Exceptions)

### 测试预期异常

```python
def test_divide_by_zero():
    """测试除以零会抛出 ZeroDivisionError"""
    with pytest.raises(ZeroDivisionError):
        divide(10, 0)

def test_custom_exception():
    """测试带有消息的自定义异常"""
    with pytest.raises(ValueError, match="invalid input"):
        validate_input("invalid")
```

## 使用 tmp_path 进行测试

```python
def test_with_tmp_path(tmp_path):
    """使用 pytest 的临时路径 Fixture 进行测试"""
    test_file = tmp_path / "test.txt"
    test_file.write_text("hello world")

    result = process_file(str(test_file))
    assert result == "hello world"
    # tmp_path 会自动清理
```

## 测试组织 (Test Organization)

### 目录结构

```
tests/
├── conftest.py                 # 共享 Fixtures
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

### 测试类

```python
class TestUserService:
    """在类中分组相关测试"""

    @pytest.fixture(autouse=True)
    def setup(self):
        """该类中每个测试前执行 Setup"""
        self.service = UserService()

    def test_create_user(self):
        """测试创建用户"""
        user = self.service.create_user("Alice")
        assert user.name == "Alice"

    def test_delete_user(self):
        """测试删除用户"""
        user = User(id=1, name="Bob")
        self.service.delete_user(user)
        assert not self.service.user_exists(1)
```

## 最佳实践 (Best Practices)

### 应该做的 (DO)

- **遵循 TDD**：在代码之前编写测试（红-绿-重构）
- **一次只测一件事**：每个测试应验证单一行为
- **使用描述性名称**：`test_user_login_with_invalid_credentials_fails`
- **使用 Fixtures**：通过 Fixtures 消除重复代码
- **Mock 外部依赖**：不依赖外部服务
- **测试边界情况**：空输入、None 值、边界条件
- **目标 80%+ 覆盖率**：重点关注关键路径
- **保持测试快速**：使用 markers 分隔慢速测试

### 不应该做的 (DON'T)

- **不要测试实现**：测试行为，而非内部实现
- **不要在测试中使用复杂条件**：保持测试简单
- **不要忽略测试失败**：所有测试必须通过
- **不要测试第三方代码**：相信库本身是正常的
- **不要在测试之间共享状态**：测试必须相互独立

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

## 运行测试 (Running Tests)

```bash
# 运行所有测试
pytest

# 运行特定文件
pytest tests/test_utils.py

# 运行特定测试
pytest tests/test_utils.py::test_function

# 运行并输出详细信息
pytest -v

# 运行并生成覆盖率报告
pytest --cov=mypackage --cov-report=html

# 仅运行快速测试
pytest -m "not slow"

# 运行到第一个失败时停止
pytest -x

# 运行上次失败的测试
pytest --lf

# 按模式运行测试
pytest -k "test_user"

# 在失败时启动调试器
pytest --pdb
```

**记住**：测试也是代码。保持测试代码干净、可读和可维护。好的测试能发现错误；卓越的测试能预防错误。
