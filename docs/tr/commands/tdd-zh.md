---
description: 强制执行测试驱动开发 (Test-Driven Development, TDD) 工作流。先设计接口 (Interface)，再创建测试，最后实现最简代码。确保 80%+ 的代码覆盖率。
translated_from: tdd.md
translated_at: 2026-06-22
---

# TDD 命令

此命令调用 **tdd-guide** agent 来强制执行测试驱动开发 (Test-Driven Development, TDD) 方法论。

## 此命令的功能

1. **设计接口 (Interface)** - 先定义类型/接口
2. **先创建测试** - 编写会失败的测试（RED 阶段）
3. **实现最简代码** - 编写足以通过测试的代码（GREEN 阶段）
4. **重构 (Refactor)** - 在保持测试通过的前提下改进代码（REFACTOR 阶段）
5. **验证覆盖率** - 确保 80%+ 的测试覆盖率

## 何时使用

请在以下情况下使用 `/tdd` 命令：
- 实现新功能时
- 添加新函数/组件时
- 修复错误时（先编写能复现错误的测试）
- 重构现有代码时
- 构建关键业务逻辑时

## 工作原理

tdd-guide agent 将执行以下步骤：

1. 为输入/输出**定义接口**
2. **编写会失败的测试**（因为代码尚不存在）
3. **运行测试**并验证它们因正确原因而失败
4. 为通过测试**编写最简实现**
5. **运行测试**并验证它们通过
6. 在保持测试通过的前提下**重构**代码
7. **检查覆盖率**，如果低于 80% 则添加更多测试

## TDD 循环

```
RED → GREEN → REFACTOR → 重复

RED:     编写一个会失败的测试
GREEN:   编写最简代码使其通过
REFACTOR: 改进代码，保持测试通过
重复:     下一个功能/场景
```

## 使用示例

```
用户: /tdd 我需要一个计算市场流动性分数的函数

Agent (tdd-guide):
# TDD 会话：市场流动性分数计算器

## 第 1 步：定义接口 (SCAFFOLD)

```typescript
// lib/liquidity.ts
export interface MarketData {
  totalVolume: number
  bidAskSpread: number
  activeTraders: number
  lastTradeTime: Date
}

export function calculateLiquidityScore(market: MarketData): number {
  // TODO: 实现
  throw new Error('Not implemented')
}
```

## 第 2 步：编写会失败的测试 (RED)

```typescript
// lib/liquidity.test.ts
import { calculateLiquidityScore } from './liquidity'

describe('calculateLiquidityScore', () => {
  it('对于流动性高的市场应返回高分', () => {
    const market = {
      totalVolume: 100000,
      bidAskSpread: 0.01,
      activeTraders: 500,
      lastTradeTime: new Date()
    }

    const score = calculateLiquidityScore(market)

    expect(score).toBeGreaterThan(80)
    expect(score).toBeLessThanOrEqual(100)
  })

  it('对于流动性低的市场应返回低分', () => {
    const market = {
      totalVolume: 100,
      bidAskSpread: 0.5,
      activeTraders: 2,
      lastTradeTime: new Date(Date.now() - 86400000) // 1 天前
    }

    const score = calculateLiquidityScore(market)

    expect(score).toBeLessThan(30)
    expect(score).toBeGreaterThanOrEqual(0)
  })

  it('应处理边界情况：零交易量', () => {
    const market = {
      totalVolume: 0,
      bidAskSpread: 0,
      activeTraders: 0,
      lastTradeTime: new Date()
    }

    const score = calculateLiquidityScore(market)

    expect(score).toBe(0)
  })
})
```

## 第 3 步：运行测试 - 验证失败

```bash
npm test lib/liquidity.test.ts

FAIL lib/liquidity.test.ts
  ✕ should return high score for liquid market (2 ms)
    Error: Not implemented

1 test failed, 0 passed
```

PASS: 测试按预期失败，准备实现。

## 第 4 步：实现最简代码 (GREEN)

```typescript
// lib/liquidity.ts
export function calculateLiquidityScore(market: MarketData): number {
  // 处理零交易量的边界情况
  if (market.totalVolume === 0) {
    return 0
  }

  // 计算各组件分数（0-100 分制）
  const volumeScore = Math.min(market.totalVolume / 1000, 100)
  const spreadScore = Math.max(100 - (market.bidAskSpread * 1000), 0)
  const traderScore = Math.min(market.activeTraders / 10, 100)

  // 最近活动加分
  const hoursSinceLastTrade = (Date.now() - market.lastTradeTime.getTime()) / (1000 * 60 * 60)
  const recencyScore = Math.max(100 - (hoursSinceLastTrade * 10), 0)

  // 加权平均
  const score = (
    volumeScore * 0.4 +
    spreadScore * 0.3 +
    traderScore * 0.2 +
    recencyScore * 0.1
  )

  return Math.min(Math.max(score, 0), 100) // 限制在 0-100 之间
}
```

## 第 5 步：运行测试 - 验证通过

```bash
npm test lib/liquidity.test.ts

PASS lib/liquidity.test.ts
  ✓ should return high score for liquid market (3 ms)
  ✓ should return low score for illiquid market (2 ms)
  ✓ should handle edge case: zero volume (1 ms)

3 tests passed
```

PASS: 所有测试通过！

## 第 6 步：重构 (REFACTOR)

```typescript
// lib/liquidity.ts - 使用常量和更好的可读性进行重构
const WEIGHTS = {
  VOLUME: 0.4,
  SPREAD: 0.3,
  TRADERS: 0.2,
  RECENCY: 0.1,
} as const

const SCALE_FACTORS = {
  VOLUME: 1000,
  SPREAD: 1000,
  TRADERS: 10,
  RECENCY_PENALTY: 10,
} as const

function clamp(value: number, min: number, max: number): number {
  return Math.min(Math.max(value, min), max)
}

export function calculateLiquidityScore(market: MarketData): number {
  if (market.totalVolume === 0) return 0

  const volumeScore = Math.min(market.totalVolume / SCALE_FACTORS.VOLUME, 100)
  const spreadScore = clamp(100 - (market.bidAskSpread * SCALE_FACTORS.SPREAD), 0, 100)
  const traderScore = Math.min(market.activeTraders / SCALE_FACTORS.TRADERS, 100)

  const hoursSinceLastTrade = (Date.now() - market.lastTradeTime.getTime()) / (1000 * 60 * 60)
  const recencyScore = clamp(100 - (hoursSinceLastTrade * SCALE_FACTORS.RECENCY_PENALTY), 0, 100)

  const weightedScore =
    volumeScore * WEIGHTS.VOLUME +
    spreadScore * WEIGHTS.SPREAD +
    traderScore * WEIGHTS.TRADERS +
    recencyScore * WEIGHTS.RECENCY

  return clamp(weightedScore, 0, 100)
}
```

## 第 7 步：验证测试仍然通过

```bash
npm test lib/liquidity.test.ts

PASS lib/liquidity.test.ts
  ✓ should return high score for liquid market (3 ms)
  ✓ should return low score for illiquid market (2 ms)
  ✓ should handle edge case: zero volume (1 ms)

3 tests passed
```

PASS: 重构完成，测试仍然通过！

## 第 8 步：检查覆盖率

```bash
npm test -- --coverage lib/liquidity.test.ts

File           | % Stmts | % Branch | % Funcs | % Lines
---------------|---------|----------|---------|--------
liquidity.ts   |   100   |   100    |   100   |   100

Coverage: 100% PASS: (目标: 80%)
```

PASS: TDD 会话完成！
```

## TDD 最佳实践

**应该做的 (DO):**
- PASS: 在任何实现之前编写测试
- PASS: 运行测试并在实现前验证它们失败
- PASS: 编写最简代码以通过测试
- PASS: 测试通过后进行重构
- PASS: 添加边界情况和错误场景
- PASS: 目标覆盖率达到 80%+（关键代码达到 100%）

**不应该做的 (DON'T):**
- FAIL: 不要在测试之前编写实现
- FAIL: 不要每次更改后跳过运行测试
- FAIL: 不要一次性编写太多代码
- FAIL: 不要忽略失败的测试
- FAIL: 不要测试实现细节（应测试行为）
- FAIL: 不要过度使用 mock（优先使用集成测试）

## 应包含的测试类型

**单元测试 (Unit Tests)**（函数级别）:
- 正常路径场景 (Happy path)
- 边界情况（空值、null、最大值）
- 错误条件
- 边界值

**集成测试 (Integration Tests)**（组件级别）:
- API 端点 (Endpoint)
- 数据库操作
- 外部服务调用
- 带 Hook 的 React 组件

**端到端测试 (E2E Tests)**（使用 `/e2e` 命令）:
- 关键用户流程
- 多步骤过程
- 全栈集成

## 覆盖率要求

- **最低 80%** 覆盖所有代码
- **需要 100%** 覆盖：
  - 金融计算
  - 身份验证逻辑
  - 安全关键代码
  - 核心业务逻辑

## 重要说明

**强制要求**: 测试必须在实现之前编写。TDD 循环：

1. **RED** - 编写会失败的测试
2. **GREEN** - 实现代码使其通过
3. **REFACTOR** - 改进代码

绝不跳过 RED 阶段。绝不要在编写测试之前编写代码。

## 与其他命令的集成

- 先使用 `/plan` 理解要构建的内容
- 使用 `/tdd` 通过测试驱动实现
- 如果出现构建错误，使用 `/build-fix`
- 使用 `/code-review` 审查实现
- 使用 `/test-coverage` 验证覆盖率

## 相关 Agent

此命令调用由 ECC 提供的 `tdd-guide` agent。

相关的 `tdd-workflow` skill 也随 ECC 一起提供。

对于手动安装，源文件位于：
- `agents/tdd-guide.md`
- `skills/tdd-workflow/SKILL.md`
