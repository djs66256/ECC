---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: security.md
translated_at: 2026-06-21
---
# Python 安全 (Python Security)

> 此文件使用 Python 特定内容扩展了 [common/security.md](../common/security.md)。

## 机密管理 (Secret Management)

```python
import os
from dotenv import load_dotenv

load_dotenv()

api_key = os.environ["OPENAI_API_KEY"]  # 缺失时抛出 KeyError
```

## 安全扫描 (Security Scanning)

- 使用 **bandit** 进行静态安全分析：
  ```bash
  bandit -r src/
  ```

## 参考 (Reference)

查看 skill：`django-security` 了解 Django 特定安全指南（如适用）。
