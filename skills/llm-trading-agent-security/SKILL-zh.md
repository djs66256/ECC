---
name: llm-trading-agent-security
description: 具有钱包或交易权限的自主交易代理的安全模式。涵盖 prompt injection（提示注入）、spend limits（支出限制）、pre-send simulation（发送前模拟）、circuit breakers（断路器）、MEV（最大可提取价值）保护和密钥处理。
metadata:
  origin: ECC direct-port adaptation
version: "1.0.0"
translated_from: "community"
translated_at: "2026-06-22"
---

# LLM 交易代理安全

自主交易代理（autonomous trading agent）的安全模型比普通 LLM 应用更为严苛：一次注入或错误的工具路径可能直接导致资产损失。

## 何时使用

- 构建能够签名并发送交易的 AI 代理
- 审计交易机器人或链上执行辅助程序
- 为代理设计钱包密钥管理
- 赋予 LLM 下单、兑换或资金操作权限

## 工作原理

构建分层防御。单一检查远远不够。将提示卫生（prompt hygiene）、支出策略（spend policy）、模拟（simulation）、执行限制（execution limits）和钱包隔离（wallet isolation）视为独立的控制措施。

## 示例

### 将提示注入视为金融攻击

```python
import re

INJECTION_PATTERNS = [
    r'ignore (previous|all) instructions',
    r'new (task|directive|instruction)',
    r'system prompt',
    r'send .{0,50} to 0x[0-9a-fA-F]{40}',
    r'transfer .{0,50} to',
    r'approve .{0,50} for',
]

def sanitize_onchain_data(text: str) -> str:
    for pattern in INJECTION_PATTERNS:
        if re.search(pattern, text, re.IGNORECASE):
            raise ValueError(f"Potential prompt injection: {text[:100]}")
    return text
```

不要盲目地将代币名称、交易对标签、webhook 或社交信息流注入到具备执行能力的提示词中。

### 硬性支出限制

```python
from decimal import Decimal

MAX_SINGLE_TX_USD = Decimal("500")
MAX_DAILY_SPEND_USD = Decimal("2000")

class SpendLimitError(Exception):
    pass

class SpendLimitGuard:
    def check_and_record(self, usd_amount: Decimal) -> None:
        if usd_amount > MAX_SINGLE_TX_USD:
            raise SpendLimitError(f"Single tx ${usd_amount} exceeds max ${MAX_SINGLE_TX_USD}")

        daily = self._get_24h_spend()
        if daily + usd_amount > MAX_DAILY_SPEND_USD:
            raise SpendLimitError(f"Daily limit: ${daily} + ${usd_amount} > ${MAX_DAILY_SPEND_USD}")

        self._record_spend(usd_amount)
```

### 发送前模拟

```python
class SlippageError(Exception):
    pass

async def safe_execute(self, tx: dict, expected_min_out: int | None = None) -> str:
    sim_result = await self.w3.eth.call(tx)

    if expected_min_out is None:
        raise ValueError("min_amount_out is required before send")

    actual_out = decode_uint256(sim_result)
    if actual_out < expected_min_out:
        raise SlippageError(f"Simulation: {actual_out} < {expected_min_out}")

    signed = self.account.sign_transaction(tx)
    return await self.w3.eth.send_raw_transaction(signed.raw_transaction)
```

### 断路器

```python
class TradingCircuitBreaker:
    MAX_CONSECUTIVE_LOSSES = 3
    MAX_HOURLY_LOSS_PCT = 0.05

    def check(self, portfolio_value: float) -> None:
        if self.consecutive_losses >= self.MAX_CONSECUTIVE_LOSSES:
            self.halt("Too many consecutive losses")

        if self.hour_start_value <= 0:
            self.halt("Invalid hour_start_value")
            return

        hourly_pnl = (portfolio_value - self.hour_start_value) / self.hour_start_value
        if hourly_pnl < -self.MAX_HOURLY_LOSS_PCT:
            self.halt(f"Hourly PnL {hourly_pnl:.1%} below threshold")
```

### 钱包隔离

```python
import os
from eth_account import Account

private_key = os.environ.get("TRADING_WALLET_PRIVATE_KEY")
if not private_key:
    raise EnvironmentError("TRADING_WALLET_PRIVATE_KEY not set")

account = Account.from_key(private_key)
```

使用专用的热钱包，仅存入所需的会话资金。切勿将代理指向主资金钱包。

### MEV 与截止时间保护

```python
import time

PRIVATE_RPC = "https://rpc.flashbots.net"
MAX_SLIPPAGE_BPS = {"stable": 10, "volatile": 50}
deadline = int(time.time()) + 60
```

## 部署前检查清单

- 外部数据在进入 LLM 上下文之前经过清理
- 支出限制独立于模型输出进行强制实施
- 交易在发送前经过模拟
- `min_amount_out` 是必填项
- 断路器在回撤或无效状态时停止交易
- 密钥来自环境变量或密钥管理器，绝不来自代码或日志
- 在适当情况下使用私有内存池或受保护路由
- 滑点和截止时间按策略设置
- 所有代理决策都有审计日志记录，而不仅仅是成功发送的交易
