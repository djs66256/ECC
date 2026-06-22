# 所有者全局队列清理 - 2026年5月18日

本记录记载了在 `scripts/platform-audit.js` 追踪的五个 ECC 发布仓库之外，进行的实时 GitHub 队列清理操作。

## 命令

```bash
gh search prs --owner affaan-m --state open --json repository,number,title,url,author,updatedAt --limit 100
gh search issues --owner affaan-m --state open --json repository,number,title,url,updatedAt --limit 100
```

## 结果

- 清理后所有者的全局开放 PR 数量：0。
- 清理后所有者的全局开放 Issue 数量：0。
- 关闭的陈旧依赖机器人 PR (dependency-bot PR)：24 个。
- 关闭的陈旧的 legacy payments/0EM 路线图 Issue：72 个。
- 关闭的最终陈旧/自动生成/需人工审核的 PR：9 个。
- 关闭的最终的遗留/外联/占位 Issue：5 个。
- 为关闭陈旧依赖 PR 而临时解除归档、处理完毕后重新归档的仓库：
  `affaan-m/stoictradingAI`、`affaan-m/dprc-autotrader-v2`、
  `affaan-m/polycule-secure` 和 `affaan-m/pragmAItism_defAInce`。
- 最终归档仓库扫描中，临时解除归档并恢复的仓库：
  `affaan-m/dprc-autotrader-v2` 和 `affaan-m/stoictradingAI`。

## 最终 PR 处理情况

- `affaan-m/dprc-autotrader-v2#5`：关闭了陈旧的自动生成 ECC 捆绑包 (ECC bundle) PR，该 PR 检查失败，且基于依赖更新分支。
- `affaan-m/x-algorithm-score#2`：关闭了陈旧/冲突的外部功能 PR，PR 正文中包含了意外的本地 AI 工具目录。
- `affaan-m/dexploy#28`：关闭了陈旧的自动生成 ECC Skill PR，存在待处理的修改请求。
- `affaan-m/zenith#5`：关闭了陈旧的自动生成 ECC Skill PR。
- `affaan-m/zenith#4`：关闭了测试/噪音 (test/noise) PR，其差异仅添加了一条无法执行操作的脚本注释。
- `affaan-m/affaan-m#1`：关闭了陈旧/冲突的第三方 README 卡片 PR。
- `affaan-m/affaanmustafa.com#1`：关闭了陈旧的 Cloudflare Worker 名称 PR，存在待处理的修改请求。
- `affaan-m/0em-payments-dashboard#11`：关闭了陈旧/冲突的 Cloudflare Worker 名称 PR。
- `affaan-m/0em-payments-dashboard#3`：关闭了陈旧/冲突的 Cloudflare Worker 名称 PR。

## 最终 Issue 处理情况

- `affaan-m/dprc-autotrader-v2#3`：关闭了公开集成推介 (public integration pitch)，因为该仓库已归档且无相关计划。
- `affaan-m/stoictradingAI#20`：关闭了公开外联提问 (public outreach question)，因为该仓库已归档且无相关计划。
- `affaan-m/dexploy#27`：关闭了陈旧的内部 skill-creator 测试 Issue。
- `affaan-m/dexploy#25`：将有价值的部署/本地存储和 Cloudflare 发现结果保存到 Linear `ITO-62`，然后关闭了陈旧的 GitHub Issue。
- `affaan-m/telegram-mcp-ts#1`：关闭了陈旧的空占位 Issue。

## 处理说明

已关闭的依赖 PR 是陈旧的自动生成版本更新，如果仍需使用，应从当前基础分支重新生成。已关闭的自动生成 ECC 捆绑包 PR，如果对应仓库重新活跃，应从当前 ECC Tools 流程重新生成。已关闭的 legacy payments/0EM Issue 是旧的规划内容，已被 ECC Tools 的原生支付 (native-payments)、托管分析 (hosted analysis)、账单回读 (billing-readback) 以及 Linear/项目路线图通道所取代。
