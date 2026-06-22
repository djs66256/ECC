---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: security.md
translated_at: 2026-06-22
---
# Python 安全

> 本文档使用 Python 特有内容扩展了 [common/security.md](../common/security.md)。

## 密钥管理 (Secret Management)

```python
import os
from dotenv import load_dotenv

load_dotenv()

api_key = os.environ["OPENAI_API_KEY"]  # Eksikse KeyError hatası verir
```

## 安全扫描 (Security Scanning)

- 使用 **bandit** 进行静态安全分析 (Static Security Analysis)：
  ```bash
  bandit -r src/
  ```

## 参考 (References)

关于 Django 特有的安全规则（如适用），请参阅 skill：`django-security` 文件。
