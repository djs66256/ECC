---
name: x-api
description: 用于推文发布、线程、时间线读取、搜索和分析的 X/Twitter API 集成。涵盖 OAuth 认证模式、速率限制、平台原生内容发布。当用户希望通过编程方式与 X 进行交互时使用。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# X API

用于发布、读取、搜索和分析而通过编程方式与 X（Twitter）进行交互。

## 适用场景

* 用户希望通过编程方式发布推文或线程
* 读取 X 的时间线、提及或用户数据
* 在 X 上搜索内容、趋势或对话
* 构建 X 集成或机器人 (bot)
* 分析与互动追踪
* 用户提到"发布到 X"、"发推文"、"X API"或"Twitter API"

## 认证

### OAuth 2.0 Bearer 令牌（仅应用）

最佳用途：以读取为主的操作、搜索、公开数据。

```bash
# Environment setup
export X_BEARER_TOKEN="your-bearer-token"
```

```python
import os
import requests

bearer = os.environ["X_BEARER_TOKEN"]
headers = {"Authorization": f"Bearer {bearer}"}

# Search recent tweets
resp = requests.get(
    "https://api.x.com/2/tweets/search/recent",
    headers=headers,
    params={"query": "claude code", "max_results": 10}
)
tweets = resp.json()
```

### OAuth 1.0a（用户上下文）

用于以下场景：发布推文、账户管理、私信 (DM)。

```bash
# Environment setup — source before use
export X_API_KEY="your-api-key"
export X_API_SECRET="your-api-secret"
export X_ACCESS_TOKEN="your-access-token"
export X_ACCESS_SECRET="your-access-secret"
```

```python
import os
from requests_oauthlib import OAuth1Session

oauth = OAuth1Session(
    os.environ["X_API_KEY"],
    client_secret=os.environ["X_API_SECRET"],
    resource_owner_key=os.environ["X_ACCESS_TOKEN"],
    resource_owner_secret=os.environ["X_ACCESS_SECRET"],
)
```

## 核心操作

### 发布单条推文

```python
resp = oauth.post(
    "https://api.x.com/2/tweets",
    json={"text": "Hello from Claude Code"}
)
resp.raise_for_status()
tweet_id = resp.json()["data"]["id"]
```

### 发布线程

```python
def post_thread(oauth, tweets: list[str]) -> list[str]:
    ids = []
    reply_to = None
    for text in tweets:
        payload = {"text": text}
        if reply_to:
            payload["reply"] = {"in_reply_to_tweet_id": reply_to}
        resp = oauth.post("https://api.x.com/2/tweets", json=payload)
        tweet_id = resp.json()["data"]["id"]
        ids.append(tweet_id)
        reply_to = tweet_id
    return ids
```

### 读取用户时间线

```python
resp = requests.get(
    f"https://api.x.com/2/users/{user_id}/tweets",
    headers=headers,
    params={
        "max_results": 10,
        "tweet.fields": "created_at,public_metrics",
    }
)
```

### 搜索推文

```python
resp = requests.get(
    "https://api.x.com/2/tweets/search/recent",
    headers=headers,
    params={
        "query": "from:affaanmustafa -is:retweet",
        "max_results": 10,
        "tweet.fields": "public_metrics,created_at",
    }
)
```

### 根据用户名获取用户

```python
resp = requests.get(
    "https://api.x.com/2/users/by/username/affaanmustafa",
    headers=headers,
    params={"user.fields": "public_metrics,description,created_at"}
)
```

### 上传媒体并发布

```python
# Media upload uses v1.1 endpoint

# Step 1: Upload media
media_resp = oauth.post(
    "https://upload.twitter.com/1.1/media/upload.json",
    files={"media": open("image.png", "rb")}
)
media_id = media_resp.json()["media_id_string"]

# Step 2: Post with media
resp = oauth.post(
    "https://api.x.com/2/tweets",
    json={"text": "Check this out", "media": {"media_ids": [media_id]}}
)
```

## 速率限制

X API 的速率限制因端点、认证方法和账户层级而异，并随时间变化。请始终：

* 在做出硬编码假设之前，先查阅当前的 X 开发者文档
* 在运行时读取 `x-rate-limit-remaining` 和 `x-rate-limit-reset` 响应头
* 不依赖代码中的静态表格，而是自动进行退避

```python
import time

remaining = int(resp.headers.get("x-rate-limit-remaining", 0))
if remaining < 5:
    reset = int(resp.headers.get("x-rate-limit-reset", 0))
    wait = max(0, reset - int(time.time()))
    print(f"Rate limit approaching. Resets in {wait}s")
```

## 错误处理

```python
resp = oauth.post("https://api.x.com/2/tweets", json={"text": content})
if resp.status_code == 201:
    return resp.json()["data"]["id"]
elif resp.status_code == 429:
    reset = int(resp.headers["x-rate-limit-reset"])
    raise Exception(f"Rate limited. Resets at {reset}")
elif resp.status_code == 403:
    raise Exception(f"Forbidden: {resp.json().get('detail', 'check permissions')}")
else:
    raise Exception(f"X API error {resp.status_code}: {resp.text}")
```

## 安全注意事项

* **不要硬编码令牌。** 使用环境变量或 `.env` 文件。
* **不要提交 `.env` 文件。** 将其添加到 `.gitignore`。
* **令牌泄露后立即轮换。** 在 developer.x.com 上重新生成。
* **如果不需要写入权限，请使用只读令牌。**
* **安全保管 OAuth 密钥 (OAuth secret)** — 不要将其保存在源代码或日志中。

## 与内容引擎集成

使用 `content-engine` 技能生成平台原生内容，并通过 X API 发布：

1. 使用内容引擎生成内容（X 平台格式）
2. 验证长度（每条推文 280 个字符）
3. 使用上述模式通过 X API 发布
4. 通过 public_metrics 追踪互动情况

## 相关技能

* `content-engine` — 为 X 生成平台原生内容
* `crosspost` — 在 X、LinkedIn 及其他平台分发内容
