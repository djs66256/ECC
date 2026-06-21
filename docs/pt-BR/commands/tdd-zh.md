---
description: 强制执行测试驱动开发流程。先定义接口结构，先生成测试，再实现最简代码以通过测试。确保代码覆盖率超过 80%。
translated_from: tdd.md
translated_at: 2026-06-21
---

# TDD 命令

此命令调用 **tdd-guide** agent 以强制执行测试驱动开发方法论。

## 此命令的功能

1. **定义接口结构** - 先定义类型/接口
2. **先生成测试** - 编写会失败的测试（RED）
3. **实现最简代码** - 仅编写足够通过测试的代码（GREEN）
4. **重构** - 改进代码，同时保持测试通过（REFACTOR）
5. **检查覆盖率** - 确保测试覆盖率达 80% 以上

## 何时使用

在以下情况使用 `/tdd`：
- 实现新功能
- 添加新函数/组件
- 修复 bug（先编写能复现 bug 的测试）
- 重构现有代码
- 构建关键业务逻辑

## 工作原理

tdd-guide agent 将：

1. **定义接口** 用于输入/输出
2. **编写将会 FAIL 的测试**（因为代码尚不存在）
3. **运行测试** 并验证失败原因正确
4. **编写最简实现** 使测试通过
5. **运行测试** 并验证通过
6. **重构** 代码，同时保持测试通过
7. **检查覆盖率**，如低于 80% 则补充测试

## TDD 循环

```
RED → GREEN → REFACTOR → REPEAT

RED:      Write a failing test
GREEN:    Write minimal code to pass
REFACTOR: Improve code, keep tests passing
REPEAT:   Next feature/scenario
```

## 使用示例

```
Usuário: /tdd Preciso de uma função para calcular a pontuação de liquidez do mercado

Agent (tdd-guide):
# Sessão TDD: Calculadora de Pontuação de Liquidez de Mercado

## Etapa 1: Definir Interface (SCAFFOLD)

```typescript
// lib/liquidity.ts
export interface MarketData {
  totalVolume: number
  bidAskSpread: number
  activeTraders: number
  lastTradeTime: Date
}

export function calculateLiquidityScore(market: MarketData): number {
  // TODO: Implementation
  throw new Error('Not implemented')
}
```

## Etapa 2: Escreva o teste com falha (VERMELHO)

```typescript
// lib/liquidity.test.ts
import { calculateLiquidityScore } from './liquidity'

describe('calculateLiquidityScore', () => {
  it('should return high score for liquid market', () => {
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

  it('should return low score for illiquid market', () => {
    const market = {
      totalVolume: 100,
      bidAskSpread: 0.5,
      activeTraders: 2,
      lastTradeTime: new Date(Date.now() - 86400000) // 1 day ago
    }

    const score = calculateLiquidityScore(market)

    expect(score).toBeLessThan(30)
    expect(score).toBeGreaterThanOrEqual(0)
  })

  it('should handle edge case: zero volume', () => {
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

## Etapa 3: Executar testes - Verificar FALHA

```bash
npm test lib/liquidity.test.ts

FAIL lib/liquidity.test.ts
  ✕ should return high score for liquid market (2 ms)
    Error: Not implemented

1 test failed, 0 passed
```

PASS: Os testes falharam conforme o esperado. Pronto para implementação.

## Etapa 4: Implementar o código mínimo (VERDE)

```typescript
// lib/liquidity.ts
export function calculateLiquidityScore(market: MarketData): number {
  // Handle zero volume edge case
  if (market.totalVolume === 0) {
    return 0
  }

  // Calculate component scores (0-100 scale)
  const volumeScore = Math.min(market.totalVolume / 1000, 100)
  const spreadScore = Math.max(100 - (market.bidAskSpread * 1000), 0)
  const traderScore = Math.min(market.activeTraders / 10, 100)

  // Recent activity bonus
  const hoursSinceLastTrade = (Date.now() - market.lastTradeTime.getTime()) / (1000 * 60 * 60)
  const recencyScore = Math.max(100 - (hoursSinceLastTrade * 10), 0)

  // Weighted average
  const score = (
    volumeScore * 0.4 +
    spreadScore * 0.3 +
    traderScore * 0.2 +
    recencyScore * 0.1
  )

  return Math.min(Math.max(score, 0), 100) // Clamp to 0-100
}
```

## Etapa 5: Executar testes - Verificar se foi aprovado

```bash
npm test lib/liquidity.test.ts

PASS lib/liquidity.test.ts
  ✓ should return high score for liquid market (3 ms)
  ✓ should return low score for illiquid market (2 ms)
  ✓ should handle edge case: zero volume (1 ms)

3 tests passed
```

PASS: Todos os testes passando

## Etapa 6: Refatorar (MELHORAR)

```typescript
// lib/liquidity.ts - Refatorado com constantes e melhor legibilidade.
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

## Etapa 7: Verificar se os testes ainda são aprovados

```bash
npm test lib/liquidity.test.ts

PASS lib/liquidity.test.ts
  ✓ should return high score for liquid market (3 ms)
  ✓ should return low score for illiquid market (2 ms)
  ✓ should handle edge case: zero volume (1 ms)

3 tests passed
```

PASS: Refatoração concluída, testes ainda passando!

## Etapa 8: Verificar a cobertura

```bash
npm test -- --coverage lib/liquidity.test.ts

File           | % Stmts | % Branch | % Funcs | % Lines
---------------|---------|----------|---------|--------
liquidity.ts   |   100   |   100    |   100   |   100

Coverage: 100% PASS: (Target: 80%)
```

PASS: TDD sessão completa!
```

## TDD 最佳实践

**应该：**
- PASS: 先编写测试，再实现代码
- PASS: 运行测试并确认测试 FAIL，然后再实现
- PASS: 编写最简代码使测试通过
- PASS: 仅在测试通过后进行重构
- PASS: 添加边界情况和错误场景
- PASS: 目标覆盖率达 80% 以上（关键代码达 100%）

**不应：**
- FAIL: 在测试之前编写实现
- FAIL: 每次更改后跳过测试运行
- FAIL: 一次性编写过多代码
- FAIL: 忽略失败的测试
- FAIL: 测试实现细节（应测试行为）
- FAIL: 对所有内容进行 mock（优先使用集成测试）

## 应包含的测试类型

**单元测试**（函数级别）：
- Happy path 场景
- 边界情况（空值、null、最大值）
- 错误条件
- 边界值

**集成测试**（组件级别）：
- API 端点
- 数据库操作
- 外部服务调用
- 带 hooks 的 React 组件

**E2E 测试**（使用 `/e2e` 命令）：
- 关键用户流程
- 多步骤流程
- 全栈集成

## 覆盖率要求

- **最低 80%** 覆盖所有代码
- **100% 必须** 针对：
  - 金融计算
  - 认证逻辑
  - 关键安全代码
  - 核心业务逻辑

## 重要说明

**强制要求**：测试必须在实现之前编写。TDD 循环如下：

1. **RED** - 编写会失败的测试
2. **GREEN** - 实现代码使测试通过
3. **REFACTOR** - 改进代码

切勿跳过 RED 阶段。切勿在测试之前编写代码。

## 与其他命令的集成

- 先使用 `/plan` 了解要构建的内容
- 使用 `/tdd` 通过测试驱动实现
- 如果出现构建错误，使用 `/build-fix`
- 使用 `/code-review` 审查实现
- 使用 `/test-coverage` 检查覆盖率

## 相关 Agent

此命令调用 ECC 提供的 `tdd-guide` agent。

相关的 `tdd-workflow` skill 也随 ECC 一起分发。

手动安装时，源文件位于：
- `agents/tdd-guide.md`
- `skills/tdd-workflow/SKILL.md`
