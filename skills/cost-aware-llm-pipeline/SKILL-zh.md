---
name: cost-aware-llm-pipeline
description: LLM API 用量的成本优化模式——按任务复杂度的模型路由、预算追踪、重试逻辑和提示缓存。
metadata:
  origin: ECC
translated_from: cost-aware-llm-pipeline/SKILL.md
translated_at: 2026-06-22
---

# 成本感知的 LLM 管道 (Cost-Aware LLM Pipeline)

在保证质量的前提下控制 LLM API 成本的一系列模式。将模型路由 (model routing)、预算追踪 (budget tracking)、重试逻辑 (retry logic) 和提示缓存 (prompt caching) 组合为可编排的管道。

## 何时启用

- 构建调用 LLM API (Claude、GPT 等) 的应用程序
- 处理复杂度不同的批量任务
- 需要将 API 支出控制在预算之内
- 在不牺牲复杂任务质量的前提下优化成本

## 核心概念

### 1. 按任务复杂度的模型路由 (Model Routing by Task Complexity)

自动为简单任务选择更便宜的模型，将昂贵模型保留给复杂任务。

```python
MODEL_SONNET = "claude-sonnet-4-6"
MODEL_HAIKU = "claude-haiku-4-5-20251001"

_SONNET_TEXT_THRESHOLD = 10_000  # chars
_SONNET_ITEM_THRESHOLD = 30     # items

def select_model(
    text_length: int,
    item_count: int,
    force_model: str | None = None,
) -> str:
    """Select model based on task complexity."""
    if force_model is not None:
        return force_model
    if text_length >= _SONNET_TEXT_THRESHOLD or item_count >= _SONNET_ITEM_THRESHOLD:
        return MODEL_SONNET  # Complex task
    return MODEL_HAIKU  # Simple task (3-4x cheaper)
```

### 2. 不可变成本追踪 (Immutable Cost Tracking)

使用冻结数据类 (frozen dataclass) 追踪累计支出。每次 API 调用返回一个新的追踪器——绝不改变状态。

```python
from dataclasses import dataclass

@dataclass(frozen=True, slots=True)
class CostRecord:
    model: str
    input_tokens: int
    output_tokens: int
    cost_usd: float

@dataclass(frozen=True, slots=True)
class CostTracker:
    budget_limit: float = 1.00
    records: tuple[CostRecord, ...] = ()

    def add(self, record: CostRecord) -> "CostTracker":
        """Return new tracker with added record (never mutates self)."""
        return CostTracker(
            budget_limit=self.budget_limit,
            records=(*self.records, record),
        )

    @property
    def total_cost(self) -> float:
        return sum(r.cost_usd for r in self.records)

    @property
    def over_budget(self) -> bool:
        return self.total_cost > self.budget_limit
```

### 3. 精准重试逻辑 (Narrow Retry Logic)

仅在临时错误 (transient error) 时重试。认证错误或错误的请求则快速失败。

```python
from anthropic import (
    APIConnectionError,
    InternalServerError,
    RateLimitError,
)

_RETRYABLE_ERRORS = (APIConnectionError, RateLimitError, InternalServerError)
_MAX_RETRIES = 3

def call_with_retry(func, *, max_retries: int = _MAX_RETRIES):
    """Retry only on transient errors, fail fast on others."""
    for attempt in range(max_retries):
        try:
            return func()
        except _RETRYABLE_ERRORS:
            if attempt == max_retries - 1:
                raise
            time.sleep(2 ** attempt)  # Exponential backoff
    # AuthenticationError, BadRequestError etc. → raise immediately
```

### 4. 提示缓存 (Prompt Caching)

缓存较长的系统提示词，避免每次请求都重复发送。

```python
messages = [
    {
        "role": "user",
        "content": [
            {
                "type": "text",
                "text": system_prompt,
                "cache_control": {"type": "ephemeral"},  # Cache this
            },
            {
                "type": "text",
                "text": user_input,  # Variable part
            },
        ],
    }
]
```

## 组合使用 (Composition)

将以上四种技术组合到一个管道函数中：

```python
def process(text: str, config: Config, tracker: CostTracker) -> tuple[Result, CostTracker]:
    # 1. Route model
    model = select_model(len(text), estimated_items, config.force_model)

    # 2. Check budget
    if tracker.over_budget:
        raise BudgetExceededError(tracker.total_cost, tracker.budget_limit)

    # 3. Call with retry + caching
    response = call_with_retry(lambda: client.messages.create(
        model=model,
        messages=build_cached_messages(system_prompt, text),
    ))

    # 4. Track cost (immutable)
    record = CostRecord(model=model, input_tokens=..., output_tokens=..., cost_usd=...)
    tracker = tracker.add(record)

    return parse_result(response), tracker
```

## 定价参考 (2025-2026)

| Model | Input ($/1M tokens) | Output ($/1M tokens) | Relative Cost |
|-------|---------------------|----------------------|---------------|
| Haiku 4.5 | $0.80 | $4.00 | 1x |
| Sonnet 4.6 | $3.00 | $15.00 | ~4x |
| Opus 4.5 | $15.00 | $75.00 | ~19x |

## 最佳实践

- **从最便宜的模型开始**，仅在达到复杂度阈值时才路由到昂贵模型
- **在处理批次前设定明确的预算上限**——提前失败，而非超支
- **记录模型选择决策**，以便根据实际数据调整阈值
- **对超过 1024 个 token 的系统提示词使用提示缓存**——同时节省成本和延迟
- **绝不重试认证或验证错误**——仅重试临时故障（网络问题、速率限制、服务器错误）

## 应避免的反模式

- 不论复杂度如何，对所有请求都使用最昂贵的模型
- 对所有错误都进行重试（在永久性失败上浪费预算）
- 对成本追踪状态进行可变修改（使调试和审计变得困难）
- 在代码库中硬编码模型名称（应使用常量或配置）
- 对重复的系统提示词忽略提示缓存

## 适用场景

- 任何调用 Claude、OpenAI 或类似 LLM API 的应用程序
- 成本快速累积的批量处理管道
- 需要智能路由的多模型架构
- 需要预算防护的生产系统
