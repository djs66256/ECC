---
description: "扩展通用规则的 Python 安全指南"
globs: ["**/*.py", "**/*.pyi"]
alwaysApply: false
translated_from: python-security.md
translated_at: 2026-06-21
---

# Python 安全 (Python Security)

> 本文档使用 Python 特定内容扩展了通用安全规则。

## 密钥管理 (Secret Management)

```python
import os
from dotenv import load_dotenv

load_dotenv()

api_key = os.environ["OPENAI_API_KEY"]  # Raises KeyError if missing
```

## 安全扫描 (Security Scanning)

- 使用 **bandit（Bandit）** 进行静态安全分析：
  ```bash
  bandit -r src/
  ```

## 参考

请参阅 `django-security` 技能以获取 Django（Django）特定的安全指南（如适用）。
