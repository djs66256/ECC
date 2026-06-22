---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: testing.md
translated_at: 2026-06-22
---

# Python 测试

> 本文在 [common/testing.md](../common/testing.md) 的基础上，补充了 Python 特有的内容。

## 测试框架

使用 **pytest** 作为测试框架。

## 覆盖率

```bash
pytest --cov=src --cov-report=term-missing
```

## 测试组织

使用 `pytest.mark` 对测试进行分类：

```python
import pytest

@pytest.mark.unit
def test_calculate_total():
    ...

@pytest.mark.integration
def test_database_connection():
    ...
```

## 参考

有关详细的 pytest 模式和夹具，请参阅 skill：`python-testing`。
