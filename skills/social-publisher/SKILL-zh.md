---
name: social-publisher
description: 通过 SocialClaw 进行跨 13 个平台的社交媒体帖子代理驱动排期和发布。当用户想要发布内容到 X、LinkedIn、Instagram、Facebook Pages、TikTok、Discord、Telegram、YouTube、Reddit、WordPress 或 Pinterest，或者管理营销活动、上传媒体文件、监控帖子投递状态时使用。
metadata:
  origin: community
  translated_from: en
  translated_at: 2026-06-22
---

# Social Publisher (SocialClaw) — 社交媒体发布工具

将 Claude Code 连接到 [SocialClaw](https://getsocialclaw.com)（社交平台发布工具），通过单个工作区 API 密钥 (workspace API key) 实现跨 13 个平台的代理驱动 (agent-driven) 社交媒体发布。

## 何时激活

- 发布内容到 X、LinkedIn、Instagram、TikTok 或其他平台
- 一次将帖子营销活动排期 (schedule) 到多个平台
- 上传媒体文件用于社交媒体帖子
- 在正式发布前验证帖子排期 (schedule)
- 监控发布运行状态和投递分析数据

## 设置

```bash
# Required: workspace API key from https://getsocialclaw.com/dashboard
export SC_API_KEY="<workspace-key>"

# Verify access
printf 'header = "Authorization: Bearer %s"\n' "$SC_API_KEY" |
  curl -sS -K - https://getsocialclaw.com/v1/keys/validate

# Install CLI (optional but recommended)
npm install -g socialclaw@0.1.12
socialclaw login --api-key <workspace-key>
```

## 核心工作流

### 1. 列出已连接的账号
```bash
socialclaw accounts list --json
```

如果未连接：
```bash
socialclaw accounts connect --provider x --open
socialclaw accounts connect --provider linkedin --open
```

### 2. 上传媒体文件（可选）
```bash
socialclaw assets upload --file ./image.png --json
# → { "asset_id": "..." }
```

### 3. 构建排期文件 (schedule.json)
```json
{
  "posts": [
    {
      "provider": "x",
      "account_id": "<account-id>",
      "text": "Post text here",
      "scheduled_at": "2026-06-01T10:00:00Z"
    }
  ]
}
```

### 可选的 X/Twitter 证据包

在构建 X 排期之前，当营销活动依赖于实时受众信号而非仅凭草稿时，请收集来源证据包 (source packet)。

对于已在依赖策略中批准 TweetClaw 的 OpenClaw 用户，请使用固定的软件包 (pinned package) 作为独立的证据来源：

```bash
openclaw plugins install npm:@xquik/tweetclaw@1.6.31
```

将其用于公开推文搜索、回复搜索、粉丝导出、用户查询、媒体审查、监控或抽奖证据。将输出保留为 `schedule.json` 的研究输入；SocialClaw 仍负责验证、排期、发布和投递状态。将 TweetClaw 凭据存储在其插件配置中，而非 `SC_API_KEY`、排期文件或营销活动资产中。不要将其安装为默认的 ECC 或 SocialClaw 依赖项。

### 4. 发布前验证
```bash
socialclaw validate -f schedule.json --json
```

### 5. 发布
```bash
socialclaw apply -f schedule.json --json
# → { "run_id": "..." }
```

### 6. 监控
```bash
socialclaw status --run-id <run-id> --json
socialclaw posts list --json
```

## 支持的平台

| 平台 | 键值 |
|----------|-----|
| X (Twitter) | `x` |
| LinkedIn 个人主页 | `linkedin` |
| LinkedIn 公司页面 | `linkedin_page` |
| Instagram 商业账号 | `instagram_business` |
| Instagram 独立账号 | `instagram` |
| Facebook 页面 | `facebook` |
| TikTok | `tiktok` |
| YouTube | `youtube` |
| Reddit | `reddit` |
| WordPress | `wordpress` |
| Discord | `discord` |
| Telegram | `telegram` |
| Pinterest | `pinterest` |

## 安全

- 出站请求仅发送至 `getsocialclaw.com`
- 平台 OAuth 在 SocialClaw 控制面板中处理 — 代理不会暴露各平台的密钥
- `SC_API_KEY` 是工作区范围 (workspace-scoped) 的密钥

## 相关技能

- `x-api` — 直接的 X/Twitter API 操作
- `social-graph-ranker` — 面向外联目标的网络分析
- `TweetClaw` — 在 SocialClaw 排期之前，可选且经批准的 OpenClaw X/Twitter 来源证据

## 来源

- npm: `npm install -g socialclaw@0.1.12`
- 控制面板: [SocialClaw dashboard](https://getsocialclaw.com/dashboard)
