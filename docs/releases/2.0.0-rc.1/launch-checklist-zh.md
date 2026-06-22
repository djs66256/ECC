# ECC v2.0.0-rc.1 发布检查清单 (Launch Checklist)

## 仓库 (Repo)

- 确认本地 `main` 分支已同步至 `origin/main`
- 确认 `docs/ECC-2.0-GA-ROADMAP.md` 反映了当前的 Linear 里程碑 (milestone)
  计划以及 Ito Markets 工作区下最新的 `ECC Platform Roadmap` 项目快照 (project snapshot)
- 确认 `docs/HERMES-SETUP.md` 文件存在
- 确认 `docs/architecture/cross-harness.md` 文件存在
- 确认此发布目录已提交 (committed)
- 确认 `preview-pack-manifest.md` 列出了公开版本 (public release)、Hermes、适配器 (adapter)、
  可观测性 (observability)、发布 (publication) 和公告 (announcement) 制品，然后再运行最终
  发布检查
- 确认 `release-name-plugin-publication-checklist-2026-05-18.md` 仍然与
  当前的 GitHub、npm、Claude、Codex、OpenCode 和计费 (billing) 界面一致
- 将私有令牌 (private tokens)、个人文档和原始工作区导出内容保留在仓库之外

## 发布面 (Release Surface)

- 确认 package、plugin、marketplace、OpenCode 和 agent 元数据保持在 `2.0.0-rc.1`
- 确认 `ecc2/Cargo.toml` 在 rc.1 阶段保持在 `0.1.0`；`ecc2/` 仍为 alpha 阶段控制平面 (control-plane) 脚手架
- 在创建任何 GitHub 版本、npm 发布、插件提交或公告帖子之前，用最新证据完成 `publication-readiness.md`
- 在所有者批准和实时 URL 回读 (live URL readbacks) 记录完成后，运行 `npm run release:approval-gate -- --format json`；它必须在任何
  发布、上传、社交或对外操作之前返回 ready true
- 在创建 GitHub 预发布 (prerelease)、发布 npm、推送 Claude 插件标签、记录
  Codex 市场路径或发布公开文案之前，重新运行版本名称/插件发布检查清单
- 在最终证据审查中包含 `publication-evidence-2026-05-17.md` 和
  `operator-readiness-dashboard-2026-05-17.md`，然后从确切的发布提交重新运行面向发布的检查
- 在一个专门的发布版本 PR 中更新发布元数据
- 运行根测试套件
- 运行 `cd ecc2 && cargo test`

## 内容 (Content)

- 从 `x-thread.md` 发布 X 推文串
- 从 `linkedin-post.md` 发布 LinkedIn 草稿
- 使用 `article-outline.md` 撰写更长的文章
- 将通过 `partner-sponsor-talks-pack.md` 处理赞助商、合作伙伴、咨询、会议、播客和 GitHub
  Discussion 的文案
- 录制一段 30-60 秒的工作证明 (proof-of-work) 短片
- 在设置 `ECC_VIDEO_SOURCE_ROOT` 和 `ECC_VIDEO_RELEASE_SUITE_ROOT` 后，运行 `npm run release:video-suite -- --format json`
   验证发布视频套件
- 保持 `video-suite-production.md` 与实际的主要发布渲染、时间线、字幕和自我评估门控一致

## 演示素材建议 (Demo Asset Suggestions)

- Hermes 与 ECC 并排展示
- 版本发布文档正在从仓库生成或审查中
- 一个从需求简报 (brief) 到帖子 (post) 再到检查清单的工作流程
- `ecc2/` 仪表盘或会话界面，带 alpha 阶段框架标识

## 信息传达 (Messaging)

使用类似以下措辞：

- "发布候选版本 (release candidate)"
- "经过清理的操作员栈 (sanitized operator stack)"
- "面向代理工作的跨框架操作系统 (cross-harness operating system for agentic work)"
- "ECC 是可复用的底座 (reusable substrate)；Hermes 是操作员壳层 (operator shell)"
- "私有/本地集成在清理后落地"

未经明确的人工批准，不得发送赞助商、合作伙伴、咨询、会议或播客的外联信息。
