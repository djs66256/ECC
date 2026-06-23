---
name: regex-vs-llm-structured-text
description: 在解析结构化文本时选择正则表达式与LLM的决策框架——从正则表达式开始，仅对低置信度边缘情况使用LLM。
metadata:
  origin: ECC
translated_from: en
translated_at: 2026-06-22
---

# 正则表达式 vs LLM：结构化文本解析

一个用于解析结构化文本（测验、表单、发票、文档）的实用决策框架。核心洞见：正则表达式 (Regex) 可以低成本、确定性地处理95-98%的情况，将昂贵的LLM调用保留给剩余的边缘情况。

## 何时激活

- 解析具有重复模式的结构化文本（问题、表单、表格）
- 在正则表达式与LLM之间做出文本提取的决策
- 构建结合两种方法的混合流水线
- 优化文本处理中的成本与准确性平衡

## 决策框架

```
Is the text format consistent and repeating?
├── Yes (>90% follows a pattern) → Start with Regex
│   ├── Regex handles 95%+ → Done, no LLM needed
│   └── Regex handles <95% → Add LLM for edge cases only
└── No (free-form, highly variable) → Use LLM directly
```

## 架构模式

```
Source Text
    │
    ▼
[Regex Parser] ─── Extracts structure (95-98% accuracy)
    │
    ▼
[Text Cleaner] ─── Removes noise (markers, page numbers, artifacts)
    │
    ▼
[Confidence Scorer] ─── Flags low-confidence extractions
    │
    ├── High confidence (≥0.95) → Direct output
    │
    └── Low confidence (<0.95) → [LLM Validator] → Output
```

## 实现

### 1. 正则解析器（处理大部分情况）

```python
import re
from dataclasses import dataclass

@dataclass(frozen=True)
class ParsedItem:
    id: str
    text: str
    choices: tuple[str, ...]
    answer: str
    confidence: float = 1.0

def parse_structured_text(content: str) -> list[ParsedItem]:
    """Parse structured text using regex patterns."""
    pattern = re.compile(
        r"(?P<id>\d+)\.\s*(?P<text>.+?)\n"
        r"(?P<choices>(?:[A-D]\..+?\n)+)"
        r"Answer:\s*(?P<answer>[A-D])",
        re.MULTILINE | re.DOTALL,
    )
    items = []
    for match in pattern.finditer(content):
        choices = tuple(
            c.strip() for c in re.findall(r"[A-D]\.\s*(.+)", match.group("choices"))
        )
        items.append(ParsedItem(
            id=match.group("id"),
            text=match.group("text").strip(),
            choices=choices,
            answer=match.group("answer"),
        ))
    return items
```

### 2. 置信度评分

标记可能需要LLM审查的项目：

```python
@dataclass(frozen=True)
class ConfidenceFlag:
    item_id: str
    score: float
    reasons: tuple[str, ...]

def score_confidence(item: ParsedItem) -> ConfidenceFlag:
    """Score extraction confidence and flag issues."""
    reasons = []
    score = 1.0

    if len(item.choices) < 3:
        reasons.append("few_choices")
        score -= 0.3

    if not item.answer:
        reasons.append("missing_answer")
        score -= 0.5

    if len(item.text) < 10:
        reasons.append("short_text")
        score -= 0.2

    return ConfidenceFlag(
        item_id=item.id,
        score=max(0.0, score),
        reasons=tuple(reasons),
    )

def identify_low_confidence(
    items: list[ParsedItem],
    threshold: float = 0.95,
) -> list[ConfidenceFlag]:
    """Return items below confidence threshold."""
    flags = [score_confidence(item) for item in items]
    return [f for f in flags if f.score < threshold]
```

### 3. LLM 验证器（仅处理边缘情况）

```python
def validate_with_llm(
    item: ParsedItem,
    original_text: str,
    client,
) -> ParsedItem:
    """Use LLM to fix low-confidence extractions."""
    response = client.messages.create(
        model="claude-haiku-4-5-20251001",  # Cheapest model for validation
        max_tokens=500,
        messages=[{
            "role": "user",
            "content": (
                f"Extract the question, choices, and answer from this text.\n\n"
                f"Text: {original_text}\n\n"
                f"Current extraction: {item}\n\n"
                f"Return corrected JSON if needed, or 'CORRECT' if accurate."
            ),
        }],
    )
    # Parse LLM response and return corrected item...
    return corrected_item
```

### 4. 混合流水线

```python
def process_document(
    content: str,
    *,
    llm_client=None,
    confidence_threshold: float = 0.95,
) -> list[ParsedItem]:
    """Full pipeline: regex -> confidence check -> LLM for edge cases."""
    # Step 1: Regex extraction (handles 95-98%)
    items = parse_structured_text(content)

    # Step 2: Confidence scoring
    low_confidence = identify_low_confidence(items, confidence_threshold)

    if not low_confidence or llm_client is None:
        return items

    # Step 3: LLM validation (only for flagged items)
    low_conf_ids = {f.item_id for f in low_confidence}
    result = []
    for item in items:
        if item.id in low_conf_ids:
            result.append(validate_with_llm(item, content, llm_client))
        else:
            result.append(item)

    return result
```

## 实际指标

来自一个生产环境的测验解析流水线（410个项目）：

| 指标 | 数值 |
|------|------|
| 正则表达式成功率 | 98.0% |
| 低置信度项目数 | 8 (2.0%) |
| LLM调用次数 | ~5 |
| 相比全LLM方案的成本节约 | ~95% |
| 测试覆盖率 | 93% |

## 最佳实践

- **从正则表达式开始** — 即使不完美的正则表达式也能为你提供一个改进的基线
- **使用置信度评分** 以编程方式识别需要LLM帮助的内容
- **使用最便宜的LLM** 进行验证（Haiku级别的模型即可满足需求）
- **绝不修改** 已解析的项目 — 从清理/验证步骤返回新实例
- **TDD非常适合解析器** — 先为已知模式编写测试，再处理边缘情况
- **记录指标**（正则表达式成功率、LLM调用次数）以跟踪流水线健康状况

## 应避免的反模式

- 在正则表达式可以处理95%+情况时将全部文本发送给LLM（昂贵且缓慢）
- 对自由格式、高度可变的文本使用正则表达式（LLM更擅长此场景）
- 跳过置信度评分，寄希望于正则表达式"直接可用"
- 在清理/验证步骤中修改已解析的对象
- 不测试边缘情况（畸形输入、缺失字段、编码问题）

## 适用场景

- 测验/考试题目解析
- 表单数据提取
- 发票/收据处理
- 文档结构解析（标题、章节、表格）
- 任何具有重复模式且成本重要的结构化文本
