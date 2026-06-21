---
name: defi-amm-security
description: DeFi 自动做市商（AMM）智能合约安全审计模式。涵盖闪电贷（Flash Loan）、滑点（Slippage）、夹心攻击（Sandwich Attack）、价格操纵（Price Manipulation）、重入攻击（Reentrancy Attack）、不精确的整数运算。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# DeFi AMM 安全

自动做市商（AMM）智能合约的安全模式与审计检查清单。

## 使用时机

- 审查 Uniswap、Curve、Balancer 等 AMM 合约
- 在 swap 函数、mint、burn 逻辑中检测安全问题
- 识别闪电贷、价格操纵漏洞
- 测试 DeFi 协议的经济安全性

## 常见漏洞

### 1. 闪电贷攻击

攻击那些假设在同一区块内偿还贷款的合约。

### 2. 滑点不足

用户遭受意外的不利价格变动。

### 3. 重入攻击

外部调用后的状态检查。

### 4. 价格操纵

对链上价格参考的信任不足。

## 安全检查清单

- [ ] 所有价格参考均从预言机获取
- [ ] 已考虑闪电贷（不信任价格）
- [ ] 已实现滑点保护
- [ ] 使用检查-效果-交互模式（Checks-Effects-Interactions Pattern）
- [ ] 重入保护（带互斥锁/检查）
- [ ] 整数溢出/下溢处理
- [ ] 访问控制与角色分离

详细信息请参阅文档。
