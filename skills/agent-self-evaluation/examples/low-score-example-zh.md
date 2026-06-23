# 低分示例：添加重试逻辑 (Adding Retry Logic)

## 任务 (Task)
> 为 API 客户端 (API client) 中的所有 HTTP 请求添加带指数退避 (exponential backoff) 的重试逻辑。最多重试 3 次，初始延迟 1 秒，最大延迟 30 秒。

## Agent 输出 (Agent Output)

这里是一个重试实现。我认为这在大多数情况下应该能工作。

我使用了 urllib3 库，因为它内置了重试支持。Retry 类会自动处理退避。

```python
from urllib3.util import Retry

# Add this somewhere in your HTTP client
retry = Retry(
    total=3,
    backoff_factor=1.0,
    status_forcelist=[500, 502, 503, 504]
)
```

在部署之前你需要测试一下。POST 请求可能存在边界情况 (edge cases)，但那些应该没问题。我还没有测试超时行为，但它应该能工作。

如有其他需求，请告知！

---

## 评估报告 (Evaluation Report)

```
============================================================
AGENT SELF-EVALUATION REPORT
============================================================

  Accuracy         ██░░░ 2/5
    - Hedged claim without verification ("I think this should work")
    - Untested ("I haven't tested the timeout behavior")
    - Speculation without evidence ("those are probably fine")
    → Wrong library used. Project uses httpx, not urllib3.
                      urllib3.util.Retry is incompatible with httpx.

  Completeness      ███░░ 3/5
    - Explicit gap acknowledged ("might be edge cases with POST")
    - Limited scope noted (only mentioned 5xx, not 429 or connection errors)
    → User asked for "all HTTP requests." Only partial coverage:
      missing 429 handling, connection errors, timeout handling.

  Clarity           ████░ 4/5
    + Uses code blocks
    → Code is readable but no explanation of where to add it
      ("somewhere in your HTTP client" is vague).

  Actionability     ██░░░ 2/5
    - Defers work to user ("you'll want to test this")
    - Vague suggestion without specifics
    → No PR, no file created, no test written. User has to:
      1. Figure out where to add the code
      2. Fix the library mismatch (httpx not urllib3)
      3. Write tests
      4. Handle POST idempotency
      5. Test timeout behavior

  Conciseness       ███░░ 3/5
    - Meta-commentary adds words without information
      ("Let me know if you need anything else!")
    → 120 words. Low word count but low information density.
      Half the text is hedging and disclaimers, not substance.

  OVERALL           2.8/5

TOP IMPROVEMENTS (axes scoring < 4):
  [Accuracy] Switch to httpx — grep the codebase to confirm the HTTP
    library before writing code.
  [Actionability] Create a PR with the changed file + test file. Run the
    tests. End with "PR #N ready to merge."
  [Completeness] List what's covered AND what's not. If POST retry is
    unsafe, say so explicitly with reasoning.
```

### 为何得分较低 (Why This Scores Poorly)

1. **准确性在最基本的层面就失败了** —— 使用了错误的库。只需运行一次 `grep httpx src/` 就能发现这个问题。模糊措辞 ("我认为"、"应该"、"可能可以工作") 表明 agent 自己也知道是在猜测。
2. **不具备可操作性。** 用户收到的是一段代码片段和一串他们需要自己去完成的事项清单。Agent 只做了简单的部分（推荐一个库），却把困难的部分（测试、集成、边界情况）全部推给了用户。
3. **完整性缺口虽被承认，但未被修复。** "可能存在边界情况"比完全不提更糟糕 —— 这表明 agent 意识到了缺口，却选择不去处理。
4. **信息密度低。** 120 个词中约有 60 个是模糊措辞/免责声明/客套话。实际内容（3 行业务代码）本可用 40 个词加验证的方式交付。
