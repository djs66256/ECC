---
name: cost-aware-llm-pipeline
description: 基于任务复杂度的模型路由、预算追踪、重试逻辑和提示缓存的LLM API使用成本优化模式。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 成本感知LLM流水线 (Cost-Aware LLM Pipeline)

在保持质量的同时控制LLM API成本的模式。一种结合了模型路由、预算追踪、重试逻辑和提示缓存的可组合流水线。

## 启动条件

- 构建调用LLM API的应用程序（Claude、GPT等）
- 批量处理复杂度不同的项目
- 需要将API支出控制在预算范围内
- 在不牺牲复杂任务质量的前提下优化成本

## 核心概念

### 1. 基于任务复杂度的模型路由

自动为简单任务选择廉价模型，为复杂任务保留高价模型。

```python
MODEL_SONNET = "claude-sonnet-4-6"
MODEL_HAIKU = "claude-haiku-4-5-20251001"

_SONNET_TEXT_THRESHOLD = 10_000  # 字符数
_SONNET_ITEM_THRESHOLD = 30     # 项目数

def select_model(
    text_length: int,
    item_count: int,
    force_model: str | None = None,
) -> str:
    """基于任务复杂度选择模型。"""
    if force_model is not None:
        return force_model
    if text_length >= _SONNET_TEXT_THRESHOLD or item_count >= _SONNET_ITEM_THRESHOLD:
        return MODEL_SONNET  # 复杂任务
    return MODEL_HAIKU  # 简单任务（便宜3~4倍）
```

### 2. 不可变成本追踪

使用冻结数据类追踪累计支出。每次API调用都返回一个新的追踪器 — 不修改状态。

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
        """返回包含新记录的新追踪器（不修改self）。"""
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

### 3. 窄范围重试逻辑

仅对临时错误进行重试。认证错误或请求错误时快速失败。

```python
from anthropic import (
    APIConnectionError,
    InternalServerError,
    RateLimitError,
)

_RETRYABLE_ERRORS = (APIConnectionError, RateLimitError, InternalServerError)
_MAX_RETRIES = 3

def call_with_retry(func, *, max_retries: int = _MAX_RETRIES):
    """仅重试临时错误，其他情况立即失败。"""
    for attempt in range(max_retries):
        try:
            return func()
        except _RETRYABLE_ERRORS:
            if attempt == max_retries - 1:
                raise
            time.sleep(2 ** attempt)  # 指数退避
    # AuthenticationError、BadRequestError等 → 立即抛出异常
```

### 4. 提示缓存

缓存较长的系统提示，避免每次请求重复发送。

```python
messages = [
    {
        "role": "user",
        "content": [
            {
                "type": "text",
                "text": system_prompt,
                "cache_control": {"type": "ephemeral"},  # 缓存此项
            },
            {
                "type": "text",
                "text": user_input,  # 可变部分
            },
        ],
    }
]
```

## 组合

将所有四种技巧组合为单个流水线函数：

```python
def process(text: str, config: Config, tracker: CostTracker) -> tuple[Result, CostTracker]:
    # 1. 路由模型
    model = select_model(len(text), estimated_items, config.force_model)

    # 2. 检查预算
    if tracker.over_budget:
        raise BudgetExceededError(tracker.total_cost, tracker.budget_limit)

    # 3. 带重试 + 缓存的调用
    response = call_with_retry(lambda: client.messages.create(
        model=model,
        messages=build_cached_messages(system_prompt, text),
    ))

    # 4. 追踪成本（不可变）
    record = CostRecord(model=model, input_tokens=..., output_tokens=..., cost_usd=...)
    tracker = tracker.add(record)

    return parse_result(response), tracker
```

## 价格参考（2025~2026年）

| 模型 | 输入（$/1M tokens） | 输出（$/1M tokens） | 相对成本 |
|-------|---------------------|----------------------|---------------|
| Haiku 4.5 | $0.80 | $4.00 | 1x |
| Sonnet 4.6 | $3.00 | $15.00 | 约4x |
| Opus 4.5 | $15.00 | $75.00 | 约19x |

## 最佳实践

- **从最便宜的模型开始**，仅在满足复杂度阈值时才路由到更贵的模型
- **在批量处理前设置明确的预算限制** — 宁可提前失败也不要超支
- **记录模型选择决策**，以便根据实际数据调整阈值
- **对超过1024个token的系统提示使用提示缓存** — 同时节省成本和延迟
- **不对认证或验证错误进行重试** — 仅重试临时性失败（网络、速率限制、服务器错误）

## 应避免的反模式

- 无论复杂度如何，对所有请求都使用最昂贵的模型
- 对所有错误都进行重试（在永久性失败上浪费预算）
- 修改成本追踪的状态（导致调试和审计困难）
- 在代码库中硬编码模型名称（应使用常量或配置）
- 在重复的系统提示中忽略提示缓存

## 适用场景

- 所有调用Claude、OpenAI或类似LLM API的应用程序
- 成本会不断累积的批量处理流水线
- 需要智能路由的多模型架构
- 需要预算护栏的生产系统
