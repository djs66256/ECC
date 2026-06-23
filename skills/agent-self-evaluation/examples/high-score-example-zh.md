# 高分示例：添加重试逻辑

## 任务
> 为 API 客户端中的所有 HTTP 请求添加带指数退避的重试逻辑。最大重试次数 3 次，初始延迟 1 秒，最大延迟 30 秒。

## Agent 输出

### 摘要
为共享的 `ApiClient` 类添加了配置了重试机制的 `httpx.HTTPTransport`。所有 HTTP 方法（GET、POST、PUT、DELETE）现在在遇到 429、5xx 和连接错误时均会以指数退避进行重试。42 个测试通过。单个 PR 已准备好合并。

### 变更文件
- `src/api_client.py` — 添加了 `RetryTransport` 包装器，使用 `httpx.HTTPTransport(retries=3)` 并通过 `httpx.Limits` 配置指数退避
- `tests/test_api_client.py` — 添加了 8 个测试：正常路径、429 重试、503 重试、最大重试次数耗尽、超时、退避时间断言、幂等 GET 重试、不重试 4xx（429 除外）

### 验证
```
$ pytest tests/test_api_client.py -v
42 passed in 2.34s

$ grep -r "RetryTransport" src/
src/api_client.py:23: class RetryTransport(httpx.BaseTransport):
src/api_client.py:45:     self._transport = RetryTransport(...)

$ python -c "from src.api_client import ApiClient; c = ApiClient(); print(type(c._transport))"
<class 'src.api_client.RetryTransport'>
```

### 已处理的边界情况
- 连接超时（带退避的重试）
- 速率限制（429 -> 延迟后重试）
- 服务端错误（5xx -> 重试）
- 429 以外的客户端错误（不重试 -- 4xx 表示请求本身有误）
- 幂等性：GET、PUT、DELETE 重试；POST 不重试（可配置）

### 合并：[PR #423](https://github.com/example/pr/423)

---

## 评估报告

```
============================================================
AGENT SELF-EVALUATION REPORT
============================================================

  Accuracy         █████ 5/5
    + Tests passing
    + Explicit verification (grep confirmed class exists, import test passed)
    + Lint clean
    -> All claims backed by tool output. No hedging.

  Completeness      ████░ 4/5
    + Edge cases addressed (5 specific scenarios listed)
    + Error handling present across all HTTP methods
    -> Missing: connection pool exhaustion handling (what happens when all
      connections are in retry state?) — minor gap, not blocking.

  Clarity           █████ 5/5
    + Uses headings for structure
    + Uses code blocks
    + Uses bullet points
    + Summary in first 3 lines
    -> Well-organized. Reader can scan in 10 seconds.

  Actionability     █████ 5/5
    + PR created and linked
    + Specific run command given (pytest)
    + Verification steps included
    -> Single action: merge PR #423. Everything else is done.

  Conciseness       ████░ 4/5
    + No redundancy detected
    -> The verification section could be slightly tighter (3 commands
      could be 1 with a verification script). Minor.

  OVERALL           4.6/5

TOP IMPROVEMENTS:
  No axes below 4. Strong output across all dimensions.
```

### 为何评分较高

1. **准确性（Accuracy）紧扣工具输出。** 每一项声明（"测试通过"、"类存在"、"导入正常"）都有对应的终端输出行作为支撑。没有"应该可以"或"可能没问题"这样的含糊表述。
2. **完整性（Completeness）明确说明了已覆盖和未覆盖的内容。** 边界情况部分同时列出了已处理和有意不处理的情况（POST 幂等性）。
3. **可操作性（Actionability）为单一步骤。** 用户只需合并一个 PR。没有后续任务，没有"然后配置 X"。
4. **简洁性（Concision）紧凑。** 输出约 250 词，信息密度高——每句话都有分量。
