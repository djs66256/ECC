---
name: cost-tracking
description: 从本地 ECC 成本跟踪器指标日志中跟踪和报告 Claude Code 的令牌用量、支出和预算。当用户询问成本、支出、用量、令牌、预算或按模型、会话、日期划分的成本明细时使用。
metadata:
  origin: community
translated_from: cost-tracking/SKILL.md
translated_at: 2026-06-22
---

# 成本跟踪 (Cost Tracking)

使用此技能从 ECC 的 `stop:cost-tracker` 钩子写入的指标日志中分析 Claude Code 成本和用量历史。

## 数据存放位置 (Where the data lives)

跟踪器在每个会话结束时将一个 JSON 对象追加到
`~/.claude/metrics/costs.jsonl`。每一行是该会话的**累积快照 (cumulative snapshot)**，
因此要计算总支出，需要取每个 `session_id` 的**最新行**，
然后跨会话求和——对每一行求和会造成重复计算。

行结构 (Row schema):

| 字段 (Field) | 含义 (Meaning) |
| --- | --- |
| `timestamp` | 快照的 ISO 时间戳 |
| `session_id` | Claude Code 会话标识符 |
| `transcript_path` | 会话记录 (transcript) 的路径 |
| `model` | 使用的模型 |
| `input_tokens` / `output_tokens` | 令牌数量 (Token counts) |
| `cache_write_tokens` / `cache_read_tokens` | 提示缓存 (Prompt-cache) 的令牌数量 |
| `estimated_cost_usd` | 该会话预先计算的累计成本（美元） |

优先使用 `estimated_cost_usd` 而非手动计算定价——模型和缓存
价格会变化，而跟踪器是权威数据源。

## 何时使用 (When to Use)

- 用户询问"我花了多少钱？"、"这个会话花了多少钱？"或
  "我的令牌用量是多少？"
- 用户提到预算、支出限额、超额或成本控制。
- 用户希望按模型、会话或日期查看成本明细，或导出 CSV。

## 工作原理 (How It Works)

首先验证日志文件是否存在（使用 `node`，而非 `sqlite3`——跟踪器写入的是
JSONL 格式，而 `node` 跨平台兼容）：

```bash
node -e 'const fs=require("fs"),os=require("os"),p=require("path");const f=p.join(os.homedir(),".claude","metrics","costs.jsonl");console.log(fs.existsSync(f)?"cost log found":"cost log not found: "+f)'
```

如果日志文件缺失，不要编造用量数据。告知用户成本
跟踪会在启用 `stop:cost-tracker` 钩子的第一个会话结束后才开始填充数据。

## 示例——摘要、按模型划分、最近 7 天 (Example — summary, by model, last 7 days)

```bash
node -e '
const fs=require("fs"),os=require("os"),path=require("path");
const f=path.join(os.homedir(),".claude","metrics","costs.jsonl");
if(!fs.existsSync(f)){console.log("cost log not found: "+f);process.exit(0);}
const rows=fs.readFileSync(f,"utf8").split(/\r?\n/).filter(Boolean).map(l=>{try{return JSON.parse(l)}catch{return null}}).filter(Boolean);
const bySession=new Map();
for(const r of rows){const k=r.session_id||r.transcript_path||r.timestamp;const p=bySession.get(k);if(!p||String(r.timestamp)>String(p.timestamp))bySession.set(k,r);}
const latest=[...bySession.values()];
const cost=r=>Number(r.estimated_cost_usd)||0, day=r=>String(r.timestamp||"").slice(0,10), sum=a=>a.reduce((s,r)=>s+cost(r),0), f4=n=>"$"+n.toFixed(4);
const today=new Date().toISOString().slice(0,10), yest=new Date(Date.now()-864e5).toISOString().slice(0,10);
console.log("today: "+f4(sum(latest.filter(r=>day(r)===today)))+" | yesterday: "+f4(sum(latest.filter(r=>day(r)===yest)))+" | total: "+f4(sum(latest))+" ("+latest.length+" sessions)");
const m=new Map();for(const r of latest){const k=r.model||"(unknown)";m.set(k,(m.get(k)||0)+cost(r));}
console.log("by model:");[...m.entries()].sort((a,b)=>b[1]-a[1]).forEach(([k,v])=>console.log("  "+f4(v)+"  "+k));
'
```

如需深入分析会话详情或导出 CSV，遍历相同的 `latest` 集合（或 CSV 的原始行），
打印所需的字段即可。

## 报告指南 (Reporting Guidance)

在呈现成本数据时，应包括今日支出 vs 昨日支出、所有会话的总和、
按模型划分的明细以及会话数量。低于 1 美元的金额保留
四位小数，较大金额保留两位小数。

## 反模式 (Anti-Patterns)

- 不要对所有行求和——它们是按会话累积的；必须先归约到每个 `session_id` 的最新行。
- 当 `estimated_cost_usd` 存在时，不要从原始令牌数量估算成本。
- 不要假设日志文件一定存在而不进行检查。
- 不要在面向用户的回答中硬编码当前的模型定价。
- 不要推荐安装未经审查的钩子或可执行任意代码的插件。

## 相关 (Related)

- `/cost-report` - 基于同一指标日志的命令式报告。
- `cost-aware-llm-pipeline` - 模型路由和预算设计模式。
- `token-budget-advisor` - 上下文和令牌预算规划。
- `strategic-compact` - 上下文压缩以减少重复令牌支出。
