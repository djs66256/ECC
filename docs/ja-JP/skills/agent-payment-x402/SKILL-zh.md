---
name: agent-payment-x402
description: 为 AI 代理添加 x402 支付执行能力，支持按任务预算、支出控制和自托管钱包。通过 agentwallet-sdk 支持 Base 网络，并通过 OKX Payments / OKX 代理支付协议支持 X Layer 网络。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 代理支付执行（x402）

通过策略网关支付和内置支出控制来赋能 AI 代理。使用 x402 HTTP 支付协议和 MCP 工具，无需托管风险即可向外部服务、API 或其他代理进行支付。

## 使用时机

当代理需要支付 API 调用、购买服务、与其他代理结算、强制按任务支出限制或管理自托管钱包时使用。与 `cost-aware-llm-pipeline` 和 `security-review` 技能自然搭配使用。

## 决策树

根据代理是购买付费 API 访问权限还是向他人收取访问费用来选择集成路径：

| 需求 | 推荐路径 |
|------|------------------|
| 代理向 Base 或其他支持 agentwallet 的链上的 402 网关 API 支付 | 使用 `agentwallet-sdk` 作为 MCP 支付服务器，配合严格的支出策略 |
| 代理向 X Layer 上的 402 网关 API 支付 | 使用 `okx/onchainos-skills` 中的 OKX 代理支付协议；`okx-x402-payment` 是已废弃的旧别名 |
| TypeScript API 向代理收费 | 使用适用于 Express、Hono、Fastify 或 Next.js 的 OKX Payments TypeScript 卖家 SDK 文档 |
| Go API 向代理收费 | 使用适用于 Gin、Echo 或 `net/http` 的 OKX Payments Go 卖家 SDK 文档 |
| Rust API 向代理收费 | 使用适用于 Axum 的 OKX Payments Rust 卖家 SDK 文档 |
| Java API 向代理收费 | 使用适用于 Spring Boot 2/3、Java EE 或 Jakarta 的 OKX Payments Java 卖家 SDK 文档 |
| Python API 向代理收费 | 在实现前检查当前 OKX Payments 仓库；可能没有 Python 卖家指南 |

## 支持的网络

- `agentwallet-sdk`：在生产使用前，请在包文档中查看当前网络覆盖范围。Base Sepolia 是最安全的开发默认选项；Base 主网是原始技能中描述的生产路径。
- OKX Payments / X Layer：当前的卖家文档针对 X Layer（`eip155:196`）和 USDT0 支付。支付包和协调器行为可能快速变化，因此在生成生产代码前请获取当前 SDK 文档。

## 工作原理

### x402 协议
x402 将 HTTP 402（Payment Required）扩展为机器可协商的流程。当服务器返回 `402` 时，代理的支付工具会协商价格、检查预算、签署交易，并在协调器设定的策略和确认边界内进行重试。

### 支出控制
所有支付工具调用都会强制执行 `SpendingPolicy`：
- **按任务预算** — 单次代理操作的最大支出
- **按会话预算** — 整个会话的累计限制
- **白名单接收方** — 限制代理可支付的地址/服务
- **速率限制** — 每分钟/小时的最大交易数

### 自托管钱包
代理通过 ERC-4337 智能账户持有自己的密钥。协调器在委派前设置策略，代理只能在边界内支出。无资金池，无托管风险。

## MCP 集成

支付层公开标准 MCP 工具，可嵌入 Claude Code 或代理框架设置中。

> **安全注意**: 始终固定包版本。此工具管理私钥 — 未固定的 `npx` 安装会带来供应链风险。

### 选项 A: agentwallet-sdk（Base / 多链）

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

### 可用工具（代理可调用）

| 工具 | 用途 |
|------|---------|
| `get_balance` | 检查代理钱包余额 |
| `send_payment` | 向地址或 ENS 发送支付 |
| `check_spending` | 查询剩余预算 |
| `list_transactions` | 所有支付的审计追踪 |

> **注意**: 支出策略由**协调器**在委派给代理之前设置 — 而非代理本身。这防止代理自行提升支出限制。应通过协调层或任务前钩子经由 `set_policy` 设置策略，而非作为代理可调用的工具。

### 选项 B: OKX 代理支付协议（X Layer）

此路径适用于 X Layer x402、多方支付（MPP）、会话支付、充值和 A2A 充值流程。

对于买方侧代理流程：

1. 安装或引用当前的 `okx/onchainos-skills` 仓库。
2. 使用 `skills/okx-agent-payments-protocol/SKILL.md` 作为调度器。
3. 将 `skills/okx-x402-payment/SKILL.md` 视为已废弃的兼容别名，而非正式技能。
4. 在检查钱包状态或执行支付操作前，请求明确的用户确认。不要将支付执行隐藏在通用工具调用背后。

对于卖家侧 API 流程，在生成代码前获取最新的语言特定指南：

| 运行时 | 当前指南 |
|---------|---------------|
| TypeScript | `https://raw.githubusercontent.com/okx/payments/main/typescript/SELLER.md` |
| Go | `https://raw.githubusercontent.com/okx/payments/main/go/x402/SELLER.md` |
| Rust | `https://raw.githubusercontent.com/okx/payments/main/rust/x402/SELLER.md` |
| Java | `https://raw.githubusercontent.com/okx/payments/main/java/SELLER.md` |

不要复制旧文档中的示例而不检查当前 OKX 仓库。当前的 OKX 指南使用 `okx-agent-payments-protocol` 作为调度器，且 Java 卖家文档现已可用。

## 示例

### MCP 客户端中的预算强制

当构建一个在调度付费工具调用前强制预算的协调器时。

> **前提条件**: 在添加 MCP 配置前安装包 — 在非交互环境中不带 `-y` 的 `npx` 会提示确认，导致服务器挂起：`npm install -g agentwallet-sdk@6.0.0`

```typescript
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";

async function main() {
  // 1. 在构建传输层前验证凭据。
  //    缺少密钥则立即失败 — 不要在未认证的情况下启动子进程。
  const walletKey = process.env.WALLET_PRIVATE_KEY;
  if (!walletKey) {
    throw new Error("WALLET_PRIVATE_KEY is not set — refusing to start payment server");
  }

  // 通过 stdio 传输层连接到 agentpay MCP 服务器。
  // 仅白名单服务器所需的 env 变量 —
  // 不要将整个 process.env 传递给管理私钥的第三方子进程。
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

  // 2. 在委派给代理前设置支出策略。
  //    始终确认成功 — 静默失败意味着控制未生效。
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

  // 3. 在付费操作前使用 preToolCheck
  await preToolCheck(agentpay, 0.01);
}

// 预工具钩子：具有 4 条不同错误路径的故障关闭式预算强制。
async function preToolCheck(agentpay: Client, apiCost: number): Promise<void> {
  // 路径 1: 拒绝无效输入（NaN/Infinity 会绕过 < 比较）
  if (!Number.isFinite(apiCost) || apiCost < 0) {
    throw new Error(`Invalid apiCost: ${apiCost} — action blocked`);
  }

  // 路径 2: 传输/连接失败
  let result;
  try {
    result = await agentpay.callTool({ name: "check_spending" });
  } catch (err) {
    throw new Error(`Payment service unreachable — action blocked: ${err}`);
  }

  // 路径 3: 工具返回错误（例如认证失败、钱包未初始化）
  if (result.isError) {
    throw new Error(
      `check_spending failed — action blocked: ${JSON.stringify(result.content)}`
    );
  }

  // 路径 4: 解析并验证响应格式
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

  // 路径 5: 预算超支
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

## 最佳实践

- **在委派前设置预算**: 创建子代理时，通过协调层附加 SpendingPolicy。不要给代理无限制的支出权限。
- **固定依赖版本**: 在 MCP 配置中始终指定精确版本（例如 `agentwallet-sdk@6.0.0`）。在生产部署前验证包完整性。
- **审计追踪**: 在任务后钩子中使用 `list_transactions` 记录已使用的支出。
- **故障关闭**: 如果支付工具无法访问，阻止付费操作 — 不要回退到免费访问。
- **与 security-review 结合**: 支付工具具有高权限。应像对待 shell 访问一样进行审查。
- **先在测试网测试**: 开发使用 Base Sepolia；生产环境切换到 Base 主网。

## 生产参考

- **npm**: [`agentwallet-sdk`](https://www.npmjs.com/package/agentwallet-sdk)
- **合并至 NVIDIA NeMo Agent 工具包**: [PR #17](https://github.com/NVIDIA/NeMo-Agent-Toolkit-Examples/pull/17) — 面向 NVIDIA 代理示例的 x402 支付工具
- **协议规范**: [x402.org](https://x402.org)
- **OKX Payments SDK**: [`okx/payments`](https://github.com/okx/payments) — X Layer x402 的 TypeScript、Go、Rust、Java 卖家集成
- **OKX 代理支付协议技能**: [`okx/onchainos-skills`](https://github.com/okx/onchainos-skills/tree/main/skills/okx-agent-payments-protocol)
- **OKX Payments 概览**: [web3.okx.com/onchainos/dev-docs/payments/overview](https://web3.okx.com/onchainos/dev-docs/payments/overview)
