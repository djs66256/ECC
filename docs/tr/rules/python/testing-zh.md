---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: testing.md
translated_at: 2026-06-22
---

# Python 测试 (Python Testing)

> 本文档使用 Python 专属内容扩展了 [common/testing.md](../common/testing.md)。

## 框架 (Framework)

使用 **pytest** 作为测试框架。

## 覆盖率 (Coverage)

```bash
pytest --cov=src --cov-report=term-missing
```

## 测试组织 (Test Organization)

使用 `pytest.mark` 进行测试分类：

```python
import pytest

@pytest.mark.unit
def test_calculate_total():
    ...

@pytest.mark.integration
def test_database_connection():
    ...
```

## 参考 (Reference)

有关详细的 pytest 模式 (patterns) 和夹具 (fixtures)，请参阅 skill：`python-testing` 文件。
