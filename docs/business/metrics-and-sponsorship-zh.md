# 指标与赞助手册

本文档是赞助商通话和生态合作伙伴评审的实用指南。

## 需要追踪的内容

在每次更新中使用以下四个类别：

1. **分发** — npm 包和 GitHub App 安装量
2. **采纳** — Star 数、Fork 数、贡献者数、发布节奏
3. **产品覆盖面** — 命令/技能/Agent 以及跨平台支持
4. **可靠性** — 测试通过率和生产环境 Bug 的解决周期

## 获取实时指标

### npm 下载量

```bash
# 周下载量
curl -s https://api.npmjs.org/downloads/point/last-week/ecc-universal
curl -s https://api.npmjs.org/downloads/point/last-week/ecc-agentshield

# 最近 30 天
curl -s https://api.npmjs.org/downloads/point/last-month/ecc-universal
curl -s https://api.npmjs.org/downloads/point/last-month/ecc-agentshield
```

### GitHub 仓库采纳情况

```bash
gh api repos/affaan-m/ECC \
  --jq '{stars:.stargazers_count,forks:.forks_count,contributors_url:.contributors_url,open_issues:.open_issues_count}'
```

### GitHub 流量（需要维护者权限）

```bash
gh api repos/affaan-m/ECC/traffic/views
gh api repos/affaan-m/ECC/traffic/clones
```

### GitHub App 安装量

GitHub App 的安装量目前在 Marketplace/应用仪表盘中最为可靠。
请使用以下链接获取最新值：

- [ECC Tools Marketplace](https://github.com/marketplace/ecc-tools)

## 目前无法公开衡量的内容

- Claude 插件的安装/下载量目前尚未通过公开 API 暴露。
- 在合作伙伴沟通中，请将 npm 指标、GitHub App 安装量和仓库流量作为代理指标组合使用。

## 建议的赞助方案

以下可作为谈判起点：

- **试点合作伙伴**：`$200/月`
  - 适用于首次合作验证和简单的月度赞助更新。
- **成长合作伙伴**：`$500/月`
  - 包含路线图检查和实施反馈闭环。
- **战略合作伙伴**：`$1,000+/月`
  - 多点协作、上线支持以及更深层次的运营对齐。

## 60 秒谈话要点

可在通话中使用：

> ECC 目前的定位是一个 Agent 编排性能系统，而非配置仓库。
> 我们通过 npm 分发、GitHub App 安装量和仓库增长来追踪采纳情况。
> Claude 插件的安装量在公开数据中结构性偏低，因此我们采用混合指标模型。
> 该项目支持 Claude Code、Cursor、OpenCode 和 Codex app/CLI，具备生产级的钩子可靠性和大规模通过的测试套件。

上线社交文案片段请参见 [`social-launch-copy.md`](./social-launch-copy.md)。
