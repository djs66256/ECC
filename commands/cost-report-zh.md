---
description: 从 ECC 成本追踪指标的日志中生成本地 Claude Code 成本报告。
argument-hint: [csv]
translated_from: cost-report.md
translated_at: 2026-06-21
---

# 成本报告 (Cost Report)

按天、模型和会话汇总本地 Claude Code 的支出，数据来源于 ECC 的
`stop:cost-tracker` 钩子所写入的指标日志。

## 数据存放位置

追踪器在每次会话停止时向 `~/.claude/metrics/costs.jsonl` 追加一个 JSON 对象。
每一行是该会话的**累积快照**，因此报告会取每个 `session_id` 的**最新行**并对
各会话求和（如果对所有行求和，会导致重复计数）。

行结构：
`{ timestamp, session_id, transcript_path, model, input_tokens, output_tokens, cache_write_tokens, cache_read_tokens, estimated_cost_usd }`

## 此命令的功能

1. 检查 `~/.claude/metrics/costs.jsonl` 是否存在。如果不存在，则告知用户追踪器
   尚未设置（启用 `stop:cost-tracker` 钩子后，首个会话结束后会生成该文件）。
2. 将各行缩减为每个会话的最新快照，并进行聚合。
3. 展示简洁报告，或当参数为 `csv` 时导出最近行。

使用 `node` 而非 `sqlite3`/`jq`，以确保在 macOS、Linux 和 Windows 上表现一致。

## 报告 (Report)

```bash
node -e '
const fs=require("fs"),os=require("os"),path=require("path");
const f=path.join(os.homedir(),".claude","metrics","costs.jsonl");
if(!fs.existsSync(f)){console.log("Cost tracker not set up: "+f+" not found. Enable the stop:cost-tracker hook and finish a session first.");process.exit(0);}
const rows=fs.readFileSync(f,"utf8").split(/\r?\n/).filter(Boolean).map(l=>{try{return JSON.parse(l)}catch{return null}}).filter(Boolean);
const bySession=new Map();
for(const r of rows){const k=r.session_id||r.transcript_path||r.timestamp;const p=bySession.get(k);if(!p||String(r.timestamp)>String(p.timestamp))bySession.set(k,r);}
const latest=[...bySession.values()];
const cost=r=>Number(r.estimated_cost_usd)||0;
const day=r=>String(r.timestamp||"").slice(0,10);
const today=new Date().toISOString().slice(0,10);
const d=new Date(Date.now()-864e5).toISOString().slice(0,10);
const sum=a=>a.reduce((s,r)=>s+cost(r),0);
const f4=n=>"$"+n.toFixed(4);
console.log("=== Cost summary ===");
console.log("today:     "+f4(sum(latest.filter(r=>day(r)===today))));
console.log("yesterday: "+f4(sum(latest.filter(r=>day(r)===d))));
console.log("total:     "+f4(sum(latest))+"  ("+latest.length+" sessions)");
const by=(key)=>{const m=new Map();for(const r of latest){const k=key(r)||"(unknown)";m.set(k,(m.get(k)||0)+cost(r));}return [...m.entries()].sort((a,b)=>b[1]-a[1]);};
console.log("\n=== By model ===");for(const [k,v] of by(r=>r.model))console.log(f4(v).padStart(12)+"  "+k);
console.log("\n=== Last 7 days ===");
const days=new Map();for(const r of latest){const k=day(r);days.set(k,(days.get(k)||0)+cost(r));}
[...days.entries()].sort((a,b)=>b[0]<a[0]?-1:1).slice(0,7).forEach(([k,v])=>console.log(k+"  "+f4(v)));
'
```

## CSV 导出 (`/cost-report csv`)

```bash
node -e '
const fs=require("fs"),os=require("os"),path=require("path");
const f=path.join(os.homedir(),".claude","metrics","costs.jsonl");
if(!fs.existsSync(f)){console.error("no data");process.exit(0);}
const rows=fs.readFileSync(f,"utf8").split(/\r?\n/).filter(Boolean).map(l=>{try{return JSON.parse(l)}catch{return null}}).filter(Boolean).slice(-100);
console.log("timestamp,session_id,model,input_tokens,output_tokens,cache_write_tokens,cache_read_tokens,estimated_cost_usd");
for(const r of rows)console.log([r.timestamp,r.session_id,r.model,r.input_tokens,r.output_tokens,r.cache_write_tokens,r.cache_read_tokens,r.estimated_cost_usd].join(","));
'
```

## 报告格式 (Report format)

1. 摘要：今日、昨日、总计、会话数量。
2. 按模型：按总成本排序的模型排名。
3. 最近七天：日期和成本。

依赖追踪器写入的预先计算好的 `estimated_cost_usd` 值；不要在此处根据原始
token 数量重新估算价格。
