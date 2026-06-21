---
name: evm-token-decimals
description: 防止跨 EVM 链的静默小数位数不一致缺陷。涵盖运行时小数位数查询、按链缓存、跨链桥接代币的精度偏移，以及面向机器人、仪表盘和 DeFi 工具的安全归一化。
origin: ECC direct-port adaptation
version: "1.0.0"
translated_from: SKILL.md
translated_at: 2026-06-21
---

# EVM Token 小数位数 (EVM Token Decimals)

静默的小数位数不一致（Silent Decimal Mismatch），是在不触发任何错误的情况下导致余额或 USD 值相差数个数量级的最简单方式之一。

## 何时使用

- 在 Python、TypeScript 或 Solidity 中读取 ERC-20 余额时
- 从链上余额计算法币价值时
- 在多个 EVM 链之间比较代币数量时
- 处理跨链桥接资产时
- 构建投资组合追踪器、机器人或聚合器时

## 工作原理

不要假设稳定币使用相同的小数位数。应在运行时查询 `decimals()`，以 `(chain_id, token_address)` 进行缓存，并在计算数值时使用小数安全的数学运算。

## 使用示例

### 在运行时查询小数位数

```python
from decimal import Decimal
from web3 import Web3

ERC20_ABI = [
    {"name": "decimals", "type": "function", "inputs": [],
     "outputs": [{"type": "uint8"}], "stateMutability": "view"},
    {"name": "balanceOf", "type": "function",
     "inputs": [{"name": "account", "type": "address"}],
     "outputs": [{"type": "uint256"}], "stateMutability": "view"},
]

def get_token_balance(w3: Web3, token_address: str, wallet: str) -> Decimal:
    contract = w3.eth.contract(
        address=Web3.to_checksum_address(token_address),
        abi=ERC20_ABI,
    )
    decimals = contract.functions.decimals().call()
    raw = contract.functions.balanceOf(Web3.to_checksum_address(wallet)).call()
    return Decimal(raw) / Decimal(10 ** decimals)
```

不要因为某代币在其他地方通常使用 6 位小数，就硬编码 `1_000_000`。

### 按链和代币进行缓存

```python
from functools import lru_cache

@lru_cache(maxsize=512)
def get_decimals(chain_id: int, token_address: str) -> int:
    w3 = get_web3_for_chain(chain_id)
    contract = w3.eth.contract(
        address=Web3.to_checksum_address(token_address),
        abi=ERC20_ABI,
    )
    return contract.functions.decimals().call()
```

### 防御性地处理特殊代币

```python
try:
    decimals = contract.functions.decimals().call()
except Exception:
    logging.warning(
        "decimals() reverted on %s (chain %s), defaulting to 18",
        token_address,
        chain_id,
    )
    decimals = 18
```

将回退值（fallback）记录到日志中以保持可见性。旧版或非标准代币仍然存在。

### 在 Solidity 中归一化到 WAD（18 位小数）

```solidity
interface IERC20Metadata {
    function decimals() external view returns (uint8);
}

function normalizeToWad(address token, uint256 amount) internal view returns (uint256) {
    uint8 d = IERC20Metadata(token).decimals();
    if (d == 18) return amount;
    if (d < 18) return amount * 10 ** (18 - d);
    return amount / 10 ** (d - 18);
}
```

### 使用 ethers 的 TypeScript

```typescript
import { Contract, formatUnits } from 'ethers';

const ERC20_ABI = [
  'function decimals() view returns (uint8)',
  'function balanceOf(address) view returns (uint256)',
];

async function getBalance(provider: any, tokenAddress: string, wallet: string): Promise<string> {
  const token = new Contract(tokenAddress, ERC20_ABI, provider);
  const [decimals, raw] = await Promise.all([
    token.decimals(),
    token.balanceOf(wallet),
  ]);
  return formatUnits(raw, decimals);
}
```

### 快速链上确认

```bash
cast call <token_address> "decimals()(uint8)" --rpc-url <rpc>
```

## 规则

- 始终在运行时查询 `decimals()`
- 按链和代币地址（而非代币符号）进行缓存
- 使用 `Decimal`、`BigInt` 或同等精确数学运算，而非 float
- 在跨链桥接或包装器（wrapper）变更后重新查询小数位数
- 在比较或价格计算之前，保持内部账目的一致归一化
