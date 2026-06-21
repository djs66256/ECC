---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: testing.md
translated_at: 2026-06-21
---
# Python 测试

> 此文件使用 Python 专属内容扩展自 [common/testing.md](../common/testing.md)。

## 框架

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

请参考 `python-testing` 技能 (Skill) 以了解详细的 pytest 模式和夹具 (fixture)。
