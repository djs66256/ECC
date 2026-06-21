---
paths:
  - "**/*.py"
  - "**/*.pyi"
translated_from: security.md
translated_at: 2026-06-21
---
# Python 安全性

> 此文件通过 Python 特有的内容扩展了 [common/security.md](../common/security.md)。

## 秘密管理

```python
import os
from dotenv import load_dotenv

load_dotenv()

api_key = os.environ["OPENAI_API_KEY"]  # 未設定の場合 KeyError を発生
```

## 安全扫描

- 使用 **bandit** 执行静态安全分析:
  ```bash
  bandit -r src/
  ```

## 参考

技能 (Skill): 请参考 `django-security` 获取 Django 特有的安全指南（如适用）。
