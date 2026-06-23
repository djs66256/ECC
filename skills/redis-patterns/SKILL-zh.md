---
name: redis-patterns
description: Redis 数据结构模式、缓存策略、分布式锁、限流、发布/订阅以及面向生产应用的连接管理。
metadata:
  origin: ECC
translated_from: en
translated_at: 2026-06-22
---

# Redis 模式

面向常见后端用例的 Redis (Redis) 最佳实践快速参考。

## 工作原理

Redis 是一个内存数据结构存储系统，支持字符串（String）、哈希（Hash）、列表（List）、集合（Set）、有序集合（Sorted Set）、流（Stream）等多种数据结构。单个实例上的 Redis 命令是原子性的；多步骤工作流需要 Lua 脚本、MULTI/EXEC 事务或显式同步来保证原子性。数据可通过 RDB 快照或 AOF 日志进行可选持久化。客户端通过 TCP 使用 RESP 协议进行通信；连接池对于避免每次请求的握手开销至关重要。

## 何时激活

- 为应用添加缓存
- 实现速率限制或节流（Rate Limiting / Throttling）
- 构建分布式锁或协调机制
- 设置会话或令牌存储
- 使用发布/订阅（Pub/Sub）或 Redis 流（Redis Streams）进行消息传递
- 在生产环境中配置 Redis（连接池、驱逐策略、集群）

## 数据结构速查表

| 用例 | 数据结构 | 示例键 |
|----------|-----------|-------------|
| 简单缓存 | 字符串（String） | `product:123` |
| 用户会话 | 哈希（Hash） | `session:abc` |
| 排行榜 | 有序集合（Sorted Set） | `scores:weekly` |
| 独立访客 | 集合（Set） | `visitors:2024-01-01` |
| 活动动态 | 列表（List） | `feed:user:456` |
| 事件流 | 流（Stream） | `events:orders` |
| 计数器/速率限制 | 字符串（String，INCR） | `ratelimit:user:123` |
| 布隆过滤器/HLL | 超日志（HyperLogLog） | `hll:pageviews` |

## 核心模式

### Cache-Aside（惰性加载）

```python
import redis
import json

r = redis.Redis(host='localhost', port=6379, decode_responses=True)

def get_product(product_id: int):
    cache_key = f"product:{product_id}"
    cached = r.get(cache_key)

    if cached:
        return json.loads(cached)

    product = db.query("SELECT * FROM products WHERE id = %s", product_id)
    r.setex(cache_key, 3600, json.dumps(product))  # TTL: 1 hour
    return product
```

### 写穿透缓存（Write-Through Cache）

```python
def update_product(product_id: int, data: dict):
    # Write to DB first
    db.execute("UPDATE products SET ... WHERE id = %s", product_id)

    # Immediately update cache
    cache_key = f"product:{product_id}"
    r.setex(cache_key, 3600, json.dumps(data))
```

### 缓存失效（Cache Invalidation）

```python
# Tag-based invalidation — group related keys under a set
def cache_product(product_id: int, category_id: int, data: dict):
    key = f"product:{product_id}"
    tag = f"tag:category:{category_id}"
    pipe = r.pipeline(transaction=True)
    pipe.setex(key, 3600, json.dumps(data))
    pipe.sadd(tag, key)
    pipe.expire(tag, 3600)
    pipe.execute()

def invalidate_category(category_id: int):
    tag = f"tag:category:{category_id}"
    keys = r.smembers(tag)
    if keys:
        r.delete(*keys)
    r.delete(tag)
```

### 会话存储（Session Storage）

```python
import time
import uuid

def create_session(user_id: int, ttl: int = 86400) -> str:
    session_id = str(uuid.uuid4())
    key = f"session:{session_id}"
    pipe = r.pipeline(transaction=True)
    pipe.hset(key, mapping={
        "user_id": user_id,
        "created_at": int(time.time()),
    })
    pipe.expire(key, ttl)
    pipe.execute()
    return session_id

def get_session(session_id: str) -> dict | None:
    data = r.hgetall(f"session:{session_id}")
    return data if data else None

def delete_session(session_id: str):
    r.delete(f"session:{session_id}")
```

## 速率限制（Rate Limiting）

### 固定窗口（简单）

```python
def is_rate_limited(user_id: int, limit: int = 100, window: int = 60) -> bool:
    key = f"ratelimit:{user_id}:{int(time.time()) // window}"
    pipe = r.pipeline(transaction=True)
    pipe.incr(key)
    pipe.expire(key, window)
    count, _ = pipe.execute()
    return count > limit
```

### 滑动窗口（Lua — 原子操作）

```lua
-- sliding_window.lua
local key = KEYS[1]
local now = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local limit = tonumber(ARGV[3])

redis.call('ZREMRANGEBYSCORE', key, 0, now - window)
local count = redis.call('ZCARD', key)

if count < limit then
    -- Use unique member (now + sequence) to avoid collisions within the same millisecond
    local seq_key = key .. ':seq'
    local seq = redis.call('INCR', seq_key)
    redis.call('EXPIRE', seq_key, math.ceil(window / 1000))
    redis.call('ZADD', key, now, now .. '-' .. seq)
    redis.call('EXPIRE', key, math.ceil(window / 1000))
    return 1
end
return 0
```

```python
sliding_window = r.register_script(open('sliding_window.lua').read())

def allow_request(user_id: int) -> bool:
    key = f"ratelimit:sliding:{user_id}"
    now = int(time.time() * 1000)
    return bool(sliding_window(keys=[key], args=[now, 60000, 100]))
```

## 分布式锁（Distributed Locks）

### 分布式锁（单节点 — SET NX PX）

```python
import uuid

def acquire_lock(resource: str, ttl_ms: int = 5000) -> str | None:
    lock_key = f"lock:{resource}"
    token = str(uuid.uuid4())
    acquired = r.set(lock_key, token, px=ttl_ms, nx=True)
    return token if acquired else None

def release_lock(resource: str, token: str) -> bool:
    release_script = """
    if redis.call('get', KEYS[1]) == ARGV[1] then
        return redis.call('del', KEYS[1])
    else
        return 0
    end
    """
    result = r.eval(release_script, 1, f"lock:{resource}", token)
    return bool(result)

# Usage
token = acquire_lock("order:payment:123")
if token:
    try:
        process_payment()
    finally:
        release_lock("order:payment:123", token)
```

> 对于多节点环境，请使用实现了完整 Redlock 算法的 `redlock-py` 库。

## 发布/订阅与流（Pub/Sub & Streams）

### 发布/订阅（即发即忘）

```python
# Publisher
def publish_event(channel: str, payload: dict):
    r.publish(channel, json.dumps(payload))

# Subscriber (blocking — run in separate thread/process)
def subscribe_events(channel: str):
    pubsub = r.pubsub()
    pubsub.subscribe(channel)
    for message in pubsub.listen():
        if message['type'] == 'message':
            handle(json.loads(message['data']))
```

### Redis 流（持久队列）

```python
# Producer
def emit(stream: str, event: dict):
    r.xadd(stream, event, maxlen=10000)  # Cap stream length

# Consumer group — guarantees at-least-once delivery
try:
    r.xgroup_create('events:orders', 'processor', id='0', mkstream=True)
except Exception:
    pass  # Group already exists

def consume(stream: str, group: str, consumer: str):
    while True:
        messages = r.xreadgroup(group, consumer, {stream: '>'}, count=10, block=2000)
        for _, entries in (messages or []):
            for msg_id, data in entries:
                process(data)
                r.xack(stream, group, msg_id)
```

> 当需要投递保障、消费者组或消息重放时，优先使用**流（Streams）**而非发布/订阅（Pub/Sub）。

## 键设计（Key Design）

### 命名规范

```
# Pattern: resource:id:field
user:123:profile
order:456:status
cache:product:789

# Pattern: namespace:resource:id
myapp:session:abc123
myapp:ratelimit:user:123

# Pattern: resource:date (time-bound keys)
stats:pageviews:2024-01-01
```

### TTL 策略

| 数据类型 | 建议 TTL |
|-----------|--------------|
| 用户会话 | 24 小时（`86400`） |
| API 响应缓存 | 5–15 分钟 |
| 速率限制窗口 | 匹配窗口大小 |
| 短时令牌 | 5–10 分钟 |
| 排行榜 | 1 小时–24 小时 |
| 静态/参考数据 | 1 小时–1 周 |

始终设置 TTL。没有 TTL 的键会无限累积，导致内存压力。

## 连接管理

### 连接池（Connection Pooling）

```python
from redis import ConnectionPool, Redis

pool = ConnectionPool(
    host='localhost',
    port=6379,
    db=0,
    max_connections=20,
    decode_responses=True,
    socket_connect_timeout=2,
    socket_timeout=2,
)

r = Redis(connection_pool=pool)
```

### 集群模式（Cluster Mode）

```python
from redis.cluster import RedisCluster

r = RedisCluster(
    startup_nodes=[{"host": "redis-1", "port": 6379}],
    decode_responses=True,
    skip_full_coverage_check=True,
)
```

### Sentinel（高可用）

```python
from redis.sentinel import Sentinel

sentinel = Sentinel(
    [('sentinel-1', 26379), ('sentinel-2', 26379)],
    socket_timeout=0.5,
)
master = sentinel.master_for('mymaster', decode_responses=True)
replica = sentinel.slave_for('mymaster', decode_responses=True)
```

## 驱逐策略（Eviction Policies）

| 策略 | 行为 | 适用场景 |
|--------|----------|----------|
| `noeviction` | 内存满时写入报错 | 队列/关键数据 |
| `allkeys-lru` | 驱逐最近最少使用的 | 通用缓存 |
| `volatile-lru` | 仅对带 TTL 的键执行 LRU | 混合数据存储 |
| `allkeys-lfu` | 驱逐最不常用的 | 偏斜访问模式 |
| `volatile-ttl` | 驱逐即将过期的 | 优先保留长生命周期数据 |

通过 `redis.conf` 设置：`maxmemory-policy allkeys-lru`

## 反模式（Anti-Patterns）

| 反模式 | 问题 | 解决方案 |
|---|---|---|
| 无 TTL 的键 | 内存无限增长 | 始终设置 TTL |
| 在生产中使用 `KEYS *` | 阻塞服务器（O(N)） | 使用 `SCAN` 游标 |
| 存储大对象（>100KB） | 序列化慢，内存压力 | 存储引用 + 从对象存储获取 |
| 用单个 Redis 处理所有任务 | 缓存与队列无隔离 | 使用独立数据库或实例 |
| 忽略连接池限制 | 负载下连接耗尽 | 根据工作负载调整池大小 |
| 未处理缓存未命中雪崩 | 冷启动时的惊群效应 | 使用锁或概率性提前过期 |
| 不假思索地使用 `FLUSHALL` | 清除整个实例 | 按键模式限定删除范围 |

### 缓存未命中雪崩防护（Cache Miss Stampede Prevention）

```python
import threading

_locks: dict[str, threading.Lock] = {}
_locks_mutex = threading.Lock()

def get_with_lock(key: str, fetch_fn, ttl: int = 300):
    cached = r.get(key)
    if cached:
        return json.loads(cached)

    with _locks_mutex:
        if key not in _locks:
            _locks[key] = threading.Lock()
        lock = _locks[key]
    with lock:
        cached = r.get(key)  # Re-check after acquiring lock
        if cached:
            return json.loads(cached)
        value = fetch_fn()
        r.setex(key, ttl, json.dumps(value))
        return value
```

> 注意：在多进程部署中，请使用上面"分布式锁"章节中的 `acquire_lock`/`release_lock` 替代进程内锁。

## 示例

**为 Django/Flask API 端点添加缓存：**
使用 cache-aside 模式结合 `setex`，在响应上设置 5 分钟的 TTL。以请求参数作为键。

**按用户对 API 进行速率限制：**
对低流量端点使用带有 `pipeline(transaction=True)` 的固定窗口模式；对需要精确的按用户限流场景使用滑动窗口 Lua 脚本。

**跨工作进程协调后台任务：**
使用 `acquire_lock` 并将 TTL 设置为超过预期的任务持续时间。始终在 `finally` 块中释放锁。

**向多个订阅者广播通知：**
对于即发即忘场景使用发布/订阅（Pub/Sub）。如果需要保证投递或为延迟消费者提供重放，请切换到流（Streams）。

## 快速参考

| 模式 | 适用场景 |
|---------|-------------|
| Cache-Aside（旁路缓存） | 读密集，可容忍轻微过时 |
| Write-Through（写穿透） | 需要强一致性 |
| 分布式锁（Distributed Lock） | 防止对资源的并发访问 |
| 滑动窗口速率限制（Sliding Window Rate Limit） | 精确的按用户限流 |
| Redis 流（Redis Streams） | 带消费者组的持久事件队列 |
| 发布/订阅（Pub/Sub） | 无需投递保障的广播 |
| 有序集合排行榜（Sorted Set Leaderboard） | 排名计分、分页 |
| 超日志（HyperLogLog） | 低内存下的近似唯一计数 |

## 相关内容

- Skill: `postgres-patterns` — 关系型数据库模式
- Skill: `backend-patterns` — API 和服务层模式
- Skill: `database-migrations` — 数据库模式版本管理
- Skill: `django-patterns` — Django 缓存框架集成
- Agent: `database-reviewer` — 完整的数据库审查工作流
