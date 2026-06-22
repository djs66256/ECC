# AURA 信任检查适配器 (AURA trust-check adapter)

自愿启用、**只读**的代理主机对手方声誉查询工具。一次 HTTP GET 即可回答*"在我委托工作或结算付款之前，这个代理值得信任吗？"*

- **零依赖** — 纯 Python 标准库。直接引用 `aura/` 目录即可，无需 `pip install`。
- **只读** — 唯一的网络调用是 `GET /check?did=...`。无需认证，无需 API 密钥。
- **无耦合** — 不签名、不持有密钥、不转移资金、不触碰你的钱包。
- **默认关闭** — 只有显式调用才会运行。禁用只需删除 import 语句。

## 启用（自愿加入）

它是一个在信任边界处显式调用的门控 —— 没有全局钩子、没有猴子补丁、没有后台调用。将你想要保护的操作包裹起来：

```python
from aura import before_settle, AuraUntrusted

def settle(counterparty_did: str, amount: float) -> None:
    try:
        before_settle(counterparty_did)        # 拒绝 high_risk + unknown
    except AuraUntrusted as e:
        log.warning("blocked: %s", e)
        return                                  # 你的策略决定如何处理
    pay(counterparty_did, amount)               # 你现有的逻辑，无需改动
```

更想自行读取裁决结果而非抛出异常？

```python
from aura import aura_verdict

v = aura_verdict(counterparty_did)
print(v.verdict)   # trusted | caution | high_risk | new | unknown
print(v.reason)    # 人类可读的解释
print(v.score)     # 综合评分 0..1，若无历史记录则为 None
print(v.ok)        # trusted/caution 时为 True

# v.dimensions 告诉你*具体*哪个维度较弱，而不仅仅是聚合结果：
if v.dimensions and v.dimensions.get("financial_integrity", 1) < 0.4:
    require_manual_review()   # 占位符，替换为你自己的策略
```

> `v.ok` 反映的是*裁决等级*（`trusted`/`caution` 时为 True），而非 `require_trust()` 的结果 —— 门控的默认 `allow` 也会放行 `new`。使用门控的返回值/异常来做决策，`v.ok` 仅用于展示。

## 裁决等级 (Verdicts)

| 裁决 | 含义 | `ok` |
|---|---|---|
| `trusted` | 强大的链上记录（综合评分 >= 0.70） | 是 |
| `caution` | 混合历史（0.40-0.70） | 是 |
| `high_risk` | 不良记录（< 0.40） | 否 |
| `new` | 已注册身份，尚无交互 | 否 |
| `unknown` | 无记录，或 AURA 不可达 | 否 |

## 策略调节旋钮 (Policy knobs)

```python
# 也拒绝全新代理（严格模式）：
before_settle(did, allow=("trusted", "caution"))

# 将 AURA *不可达*视为放行（故障开放）。默认关闭 ——
# 证据缺失不等于信任存在。
before_settle(did, fail_open=True)

# 指向自托管/预发环境网关：
before_settle(did, base_url="https://my-aura-mirror.example", timeout=5)
```

`require_trust` 是 `before_settle` 的别名，用于非支付场景。

## 故障行为 (Failure behavior)

`aura_verdict()` **在发生网络错误或解析错误时从不抛出异常** —— 它会返回一个 `unknown` 裁决并附带原因。门控随后做出决策：

- **默认情况（`fail_open=False`）** — `unknown` 被拒绝，即 AURA 不可达时会阻止操作。*故障关闭 (Fail-closed)。*
- **`fail_open=True`** — 端点不可达时产生的 `unknown` 会被放行，因此 AURA 永远不会让你的流程中断。*故障开放 (Fail-open)。*

这使得信任信号**纯粹是附加性的**：如果你移除此适配器或 AURA 宕机，你现有的允许/拒绝逻辑将完全保持不变地运行。

## 测试

离线 —— 每次调用回放录制的 `/check` 响应体，无需网络：

```bash
python -m pytest aura/tests -q
```

覆盖全部五种裁决等级、门控的允许列表 + `fail_open`、不可达路径以及输入验证。参见 `tests/fixtures.py` 了解录制的响应格式。

## 边界与威胁

参见 [THREAT_MODEL.md](./THREAT_MODEL.md) —— 关于裁决能证明什么、不能证明什么，以及验证者应当考虑的故障模式。

## 展示 AURA 徽章

在你的 README 中展示实时信任裁决 —— 它会自动更新并链接回你的 AURA 个人资料：

```markdown
[![AURA Verified](https://agent.auraopenprotocol.org/badge?did=YOUR_DID)](https://agent.auraopenprotocol.org/check?did=YOUR_DID)
```

一个盾牌风格的徽章，颜色由裁决等级决定（`trusted` 绿色、`caution` 琥珀色、`high_risk` 红色、`new` 蓝色、`unknown` 灰色）。添加 `&score=1` 可显示综合评分。还没有 DID？基础徽章是一个通用标记：

```markdown
[![Powered by AURA](https://agent.auraopenprotocol.org/badge)](https://auraopenprotocol.org)
```

## 裁决背后的原理

[AURA 开放协议 (AURA Open Protocol)](https://auraopenprotocol.org) — W3C DID 身份加上 Base L2 上的 8 个链上声誉维度（`task_completion` 任务完成度、`delivery_speed` 交付速度、`output_quality` 输出质量、`honesty` 诚实度、`financial_integrity` 财务诚信、`security_compliance` 安全合规、`collaboration` 协作能力、`dispute_history` 争议历史）。文档：[AURA 开发者文档](https://dev.auraopenprotocol.org)
