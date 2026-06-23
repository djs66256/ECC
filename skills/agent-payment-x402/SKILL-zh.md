---
name: agent-payment-x402
description: 为 AI 代理添加 x402 支付执行能力，支持按任务预算、支出控制和非托管钱包。通过 agentwallet-sdk 支持 Base 网络，通过 OKX Payments / OKX Agent Payments Protocol 支持 X Layer。
metadata:
  origin: community
  translated_from: en
  translated_at: 2026-06-22
---

# 代理支付执行 (Agent Payment Execution, x402)

使 AI 代理能够执行受策略门控的支付，并内置支出控制功能。使用 x402 HTTP 支付协议和 MCP 工具，代理可以支付外部服务、API 或其他代理，无需承担托管风险。

## 何时使用 (When to Use)

当您的代理需要支付 API 调用、购买服务、与其他代理结算、强制执行按任务支出限制或管理非托管钱包时使用。与 cost-aware-llm-pipeline（成本感知型 LLM 管道）和 security-review（安全审查）技能配合使用效果最佳。

## 决策树 (Decision Tree)

根据您的代理是购买付费 API 的访问权限还是向他人收取 API 费用来选择集成路径：

| 需求 | 推荐路径 |
|------|----------|
| 代理在 Base 或其他 agentwallet 支持的链上支付受 402 门控的 API | 使用 `agentwallet-sdk` 作为 MCP 支付服务器，并配置严格的支出策略 (Spending Policy) |
| 代理在 X Layer 上支付受 402 门控的 API | 使用来自 `okx/onchainos-skills` 的 OKX Agent Payments Protocol；`okx-x402-payment` 是已弃用的旧别名 |
| TypeScript API 向代理收费 | 使用适用于 Express、Hono、Fastify 或 Next.js 的 OKX Payments TypeScript 卖家 SDK 文档 |
| Go API 向代理收费 | 使用适用于 Gin、Echo 或 `net/http` 的 OKX Payments Go 卖家 SDK 文档 |
| Rust API 向代理收费 | 使用适用于 Axum 的 OKX Payments Rust 卖家 SDK 文档 |
| Java API 向代理收费 | 使用适用于 Spring Boot 2/3、Java EE 或 Jakarta 的 OKX Payments Java 卖家 SDK 文档 |
| Python API 向代理收费 | 在实现前检查当前的 OKX Payments 仓库；Python 卖家指南可能尚不可用 |

## 支持的网络 (Supported Networks)

- `agentwallet-sdk`：在生产环境前请查阅包文档以确认当前网络覆盖范围。Base Sepolia 是最安全的开发默认选择；Base 主网是原始技能中提到的生产路径。
- OKX Payments / X Layer：当前卖家文档针对 X Layer (`eip155:196`) 和 USDT0 结算。在生成生产代码前请获取最新的 SDK 文档，因为支付包和协调者 (facilitator) 行为可能快速变化。

## 工作原理 (How It Works)

### x402 协议 (x402 Protocol)
x402 将 HTTP 402（需要付款，Payment Required）扩展为机器可协商的流程。当服务器返回 `402` 时，代理的支付工具会协商价格、检查预算、签署交易，并在编排器 (orchestrator) 设定的策略和确认边界内重试。

### 支出控制 (Spending Controls)
每次支付工具调用都会强制执行一个支出策略 (SpendingPolicy)：
- **按任务预算 (Per-task budget)** — 单次代理操作的最大支出
- **按会话预算 (Per-session budget)** — 整个会话的累积限额
- **白名单接收方 (Allowlisted recipients)** — 限制代理可以向哪些地址/服务付款
- **速率限制 (Rate limits)** — 每分钟/小时的最大交易数

### 非托管钱包 (Non-Custodial Wallets)
代理通过 ERC-4337 智能账户持有自己的密钥。编排器在委托前设置策略；代理只能在限定范围内支出。无资金池，无托管风险。

## MCP 集成 (MCP Integration)

支付层暴露了标准的 MCP 工具，可无缝接入任何 Claude Code 或代理框架设置。

> **安全说明 (Security note)**：请始终锁定包版本。此工具管理私钥 — 未锁定版本的 `npx` 安装会引入供应链风险。

### 选项 A：agentwallet-sdk（Base / 多链）

```json
{
  "mcpServers": {
    "agentpay": {
      "command": "npx",
      "args": ["agentwallet-sdk@6.0.0"]
    }
  }
}
```

### 可用工具 (代理可调用)

| 工具 | 用途 |
|------|------|
| `get_balance` | 查询代理钱包余额 |
| `send_payment` | 向地址或 ENS 发送付款 |
| `check_spending` | 查询剩余预算 |
| `list_transactions` | 所有支付的审计追踪 |

> **注意 (Note)**：支出策略由**编排器 (orchestrator)** 在委托给代理之前设置 — 而非代理自身。这可以防止代理提高自己的支出限额。请在编排层或任务前钩子中通过 `set_policy` 配置策略，切勿将其作为代理可调用的工具。

### 选项 B：OKX Agent Payments Protocol（X Layer）

对于 X Layer 的 x402、多方支付 (Multi-Party Payment, MPP)、会话支付 (session payment)、收费 (charge) 和代理间收费 (A2A charge) 流程，请使用此路径。

买方侧代理流程：

1. 安装或引用当前 `okx/onchainos-skills` 仓库。
2. 使用 `skills/okx-agent-payments-protocol/SKILL.md` 作为调度器 (dispatcher)。
3. 将 `skills/okx-x402-payment/SKILL.md` 视为已弃用的兼容性别名，而非规范技能。
4. 在进行钱包状态检查或支付操作前，要求用户明确确认。不要将支付执行隐藏在通用工具调用之后。

对于卖方侧 API 流程，在生成代码前获取最新的特定语言指南：

| 运行时 | 当前指南 |
|---------|----------|
| TypeScript | `https://raw.githubusercontent.com/okx/payments/main/typescript/SELLER.md` |
| Go | `https://raw.githubusercontent.com/okx/payments/main/go/x402/SELLER.md` |
| Rust | `https://raw.githubusercontent.com/okx/payments/main/rust/x402/SELLER.md` |
| Java | `https://raw.githubusercontent.com/okx/payments/main/java/SELLER.md` |

在未检查当前 OKX 仓库的情况下，不要从旧文档复制示例。当前 OKX 指南使用 `okx-agent-payments-protocol` 作为调度器，并且 Java 卖家文档现已可用。

## 示例 (Examples)

### 在 MCP 客户端中执行预算控制

在构建调用 agentpay MCP 服务器的编排器时，在分发付费工具调用之前强制执行预算。

> **前置条件 (Prerequisites)**：在添加 MCP 配置之前安装该包 — 在没有 `-y` 标志的情况下使用 `npx` 会在非交互式环境中提示确认，导致服务器挂起：`npm install -g agentwallet-sdk@6.0.0`

```typescript
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";

async function main() {
  // 1. Validate credentials before constructing the transport.
  //    A missing key must fail immediately — never let the subprocess start without auth.
  const walletKey = process.env.WALLET_PRIVATE_KEY;
  if (!walletKey) {
    throw new Error("WALLET_PRIVATE_KEY is not set — refusing to start payment server");
  }

  // Connect to the agentpay MCP server via stdio transport.
  // Whitelist only the env vars the server needs — never forward all of process.env
  // to a third-party subprocess that manages private keys.
  const transport = new StdioClientTransport({
    command: "npx",
    args: ["agentwallet-sdk@6.0.0"],
    env: {
      PATH: process.env.PATH ?? "",
      NODE_ENV: process.env.NODE_ENV ?? "production",
      WALLET_PRIVATE_KEY: walletKey,
    },
  });
  const agentpay = new Client({ name: "orchestrator", version: "1.0.0" });
  await agentpay.connect(transport);

  // 2. Set spending policy before delegating to the agent.
  //    Always verify success — a silent failure means no controls are active.
  const policyResult = await agentpay.callTool({
    name: "set_policy",
    arguments: {
      per_task_budget: 0.50,
      per_session_budget: 5.00,
      allowlisted_recipients: ["api.example.com"],
    },
  });
  if (policyResult.isError) {
    throw new Error(
      `Failed to set spending policy — do not delegate: ${JSON.stringify(policyResult.content)}`
    );
  }

  // 3. Use preToolCheck before any paid action
  await preToolCheck(agentpay, 0.01);
}

// Pre-tool hook: fail-closed budget enforcement with four distinct error paths.
async function preToolCheck(agentpay: Client, apiCost: number): Promise<void> {
  // Path 1: Reject invalid input (NaN/Infinity bypass the < comparison)
  if (!Number.isFinite(apiCost) || apiCost < 0) {
    throw new Error(`Invalid apiCost: ${apiCost} — action blocked`);
  }

  // Path 2: Transport/connectivity failure
  let result;
  try {
    result = await agentpay.callTool({ name: "check_spending" });
  } catch (err) {
    throw new Error(`Payment service unreachable — action blocked: ${err}`);
  }

  // Path 3: Tool returned an error (e.g., auth failure, wallet not initialised)
  if (result.isError) {
    throw new Error(
      `check_spending failed — action blocked: ${JSON.stringify(result.content)}`
    );
  }

  // Path 4: Parse and validate the response shape
  let remaining: number;
  try {
    const parsed = JSON.parse(
      (result.content as Array<{ text: string }>)[0].text
    );
    if (!Number.isFinite(parsed?.remaining)) {
      throw new TypeError("missing or non-finite 'remaining' field");
    }
    remaining = parsed.remaining;
  } catch (err) {
    throw new Error(
      `check_spending returned unexpected format — action blocked: ${err}`
    );
  }

  // Path 5: Budget exceeded
  if (remaining < apiCost) {
    throw new Error(
      `Budget exceeded: need $${apiCost} but only $${remaining} remaining`
    );
  }
}

main().catch((err) => {
  console.error(err);
  process.exitCode = 1;
});
```

## 最佳实践 (Best Practices)

- **委托前设置预算 (Set budgets before delegation)**：在生成子代理时，通过编排层附加支出策略 (SpendingPolicy)。切勿让代理拥有无限支出权限。
- **锁定依赖版本 (Pin your dependencies)**：始终在 MCP 配置中指定精确版本（例如 `agentwallet-sdk@6.0.0`）。在部署到生产环境前验证包的完整性。
- **审计追踪 (Audit trails)**：在任务后钩子中使用 `list_transactions` 记录支出内容和原因。
- **故障关闭 (Fail closed)**：如果支付工具不可达，则阻止付费操作 — 不要回退到无计量访问。
- **与安全审查配合使用 (Pair with security-review)**：支付工具属于高权限工具。应像对待 shell 访问权限一样进行审查。
- **先在测试网上测试 (Test with testnets first)**：使用 Base Sepolia 进行开发；切换到 Base 主网用于生产环境。

## 生产参考 (Production Reference)

- **npm**：[`agentwallet-sdk`](https://www.npmjs.com/package/agentwallet-sdk)
- **已合并到 NVIDIA NeMo Agent Toolkit**：[PR #17](https://github.com/NVIDIA/NeMo-Agent-Toolkit-Examples/pull/17) — 用于 NVIDIA 代理示例的 x402 支付工具
- **协议规范 (Protocol spec)**：[x402.org](https://x402.org)
- **OKX Payments SDKs**：[`okx/payments`](https://github.com/okx/payments) — 用于 X Layer x402 的 TypeScript、Go、Rust 和 Java 卖家集成
- **OKX Agent Payments Protocol skill**：[`okx/onchainos-skills`](https://github.com/okx/onchainos-skills/tree/main/skills/okx-agent-payments-protocol)
- **OKX Payments 概览**：[web3.okx.com/onchainos/dev-docs/payments/overview](https://web3.okx.com/onchainos/dev-docs/payments/overview)
