---
name: defi-amm-security
description: Solidity AMM 合约、流动性池和交换流程的安全检查清单。涵盖重入攻击、CEI 顺序、捐赠攻击或通胀攻击、预言机操纵、滑点、管理员控制和整数数学。
metadata:
  origin: ECC direct-port adaptation
version: "1.0.0"
translated_from: SKILL.md
translated_at: 2026-06-22
---

# DeFi AMM 安全（Security）

针对 Solidity AMM 合约、LP 金库和交换函数的常见漏洞模式及强化实现。

## 何时使用

- 编写或审计 Solidity AMM 或流动性池（liquidity-pool）合约时
- 实现持有代币余额的交换（swap）、存入（deposit）、提取（withdraw）、铸造（mint）或销毁（burn）流程时
- 审查任何在份额或储备计算中使用 `token.balanceOf(address(this))` 的合约时
- 向 DeFi 协议添加手续费设置（fee setters）、暂停器（pausers）、预言机更新（oracle updates）或其他管理功能时

## 工作原理

将此作为清单加模式库使用。根据以下类别审查每个用户入口点，优先使用强化示例而非自定义变体。

## 执行安全

本技能中的 shell 命令是本地审计示例。仅在可信的检出副本或一次性沙箱中运行，不要将不可信的合约名称、路径、RPC URL、私钥或用户提供的标志拼接到 shell 命令中。在安装工具或运行可能消耗大量本地或付费资源的长时间模糊测试（fuzzing）/静态分析（static-analysis）任务前，请先询问。

切勿在命令示例、日志或报告中包含机密信息、私钥、助记词、API 令牌或主网签名凭证。

## 示例

### 重入攻击（Reentrancy）：强制 CEI 顺序

存在漏洞的写法：

```solidity
function withdraw(uint256 amount) external {
    require(balances[msg.sender] >= amount);
    token.transfer(msg.sender, amount);
    balances[msg.sender] -= amount;
}
```

安全写法：

```solidity
import {ReentrancyGuard} from "@openzeppelin/contracts/utils/ReentrancyGuard.sol";
import {SafeERC20} from "@openzeppelin/contracts/token/ERC20/utils/SafeERC20.sol";

using SafeERC20 for IERC20;

function withdraw(uint256 amount) external nonReentrant {
    require(balances[msg.sender] >= amount, "Insufficient");
    balances[msg.sender] -= amount;
    token.safeTransfer(msg.sender, amount);
}
```

当存在经过加固的库时，不要自行编写防护代码。

### 捐赠攻击或通胀攻击（Donation / Inflation Attacks）

直接在份额计算中使用 `token.balanceOf(address(this))` 会让攻击者通过预期路径之外的方式向合约发送代币来操控分母。

```solidity
// Vulnerable
function deposit(uint256 assets) external returns (uint256 shares) {
    shares = (assets * totalShares) / token.balanceOf(address(this));
}
```

```solidity
// Safe
uint256 private _totalAssets;

function deposit(uint256 assets) external nonReentrant returns (uint256 shares) {
    uint256 balBefore = token.balanceOf(address(this));
    token.safeTransferFrom(msg.sender, address(this), assets);
    uint256 received = token.balanceOf(address(this)) - balBefore;

    shares = totalShares == 0 ? received : (received * totalShares) / _totalAssets;
    _totalAssets += received;
    totalShares += shares;
}
```

跟踪内部会计记录，测量实际收到的代币数量。

### 预言机操纵（Oracle Manipulation）

现货价格可通过闪电贷（flash-loan）操纵。建议使用 TWAP（时间加权平均价格，Time-Weighted Average Price）。

```solidity
uint32[] memory secondsAgos = new uint32[](2);
secondsAgos[0] = 1800;
secondsAgos[1] = 0;
(int56[] memory tickCumulatives,) = IUniswapV3Pool(pool).observe(secondsAgos);
int24 twapTick = int24(
    (tickCumulatives[1] - tickCumulatives[0]) / int56(uint56(30 minutes))
);
uint160 sqrtPriceX96 = TickMath.getSqrtRatioAtTick(twapTick);
```

### 滑点保护（Slippage Protection）

每个交换路径都需要调用者提供滑点参数和截止时间（deadline）。

```solidity
function swap(
    uint256 amountIn,
    uint256 amountOutMin,
    uint256 deadline
) external returns (uint256 amountOut) {
    require(block.timestamp <= deadline, "Expired");
    amountOut = _calculateOut(amountIn);
    require(amountOut >= amountOutMin, "Slippage exceeded");
    _executeSwap(amountIn, amountOut);
}
```

### 安全的储备计算（Safe Reserve Math）

```solidity
import {FullMath} from "@uniswap/v3-core/contracts/libraries/FullMath.sol";

uint256 result = FullMath.mulDiv(a, b, c);
```

对于大型储备计算，当存在溢出风险时，避免使用简单的 `a * b / c` 写法。

### 管理员控制（Admin Controls）

```solidity
import {Ownable2Step} from "@openzeppelin/contracts/access/Ownable2Step.sol";

contract MyAMM is Ownable2Step {
    function setFee(uint256 fee) external onlyOwner { ... }
    function pause() external onlyOwner { ... }
}
```

建议使用明确接受（explicit acceptance）方式进行所有权转移，并对每个特权路径设置访问控制。

## 安全检查清单

- 暴露给重入攻击的入口点使用 `nonReentrant`
- 遵循 CEI（检查-效果-交互，Checks-Effects-Interactions）顺序
- 份额计算不依赖原始的 `balanceOf(address(this))`
- ERC-20 转账使用 `SafeERC20`
- 存入操作测量实际收到的代币
- 预言机读取使用 TWAP 或其他抗操纵的数据源
- 交换操作要求提供 `amountOutMin` 和 `deadline`
- 对溢出敏感的储备计算使用安全的原语，如 `mulDiv`
- 管理函数受访问控制保护
- 存在紧急暂停功能并经过测试
- 在上线前运行静态分析和模糊测试

## 审计工具

```bash
pip install slither-analyzer
slither . --exclude-dependencies

echidna-test . --contract YourAMM --config echidna.yaml

forge test --fuzz-runs 10000
```
