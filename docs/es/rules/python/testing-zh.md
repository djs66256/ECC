---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: testing.md
translated_at: 2026-06-21
---
# Python 测试

> 此文件基于 [common/testing.md](../common/testing.md) 扩展了 Python 特定内容。

## 测试框架 (Framework)

使用 **pytest** 作为测试框架。

## 覆盖率 (Cobertura)

```bash
pytest --cov=src --cov-report=term-missing
```

## 测试组织 (Organización de Pruebas)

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

## 参考 (Referencia)

查看 skill：`python-testing` 获取详细的 pytest 和 fixtures 模式。
