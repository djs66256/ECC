# 计费市场就绪手册 (Billing Marketplace Readiness Playbook)

当发布文案 (release copy) 或路线图 (roadmap) 文本提及 ECC Tools 的计费 (billing)、市场 (Marketplace) 可用性、账户恢复 (account recovery)、套餐 (plans)、席位 (seats)、授权 (entitlements) 或订阅状态 (subscription state) 时，请使用本手册。

## 可接受路径 (Accepted Path)

1. 从 `docs/releases/2.0.0-rc.1/publication-readiness.md` 开始。
2. 检查当前仓库 (repo) 和公开列表 (listing) 界面：
   - `gh api repos/ECC-Tools/ECC-Tools`
   - `https://github.com/marketplace/ecc-tools`
3. 将每个计费或市场声明归类为：
   - `verified` (已验证)
   - `blocked` (被阻塞)
   - `remove-before-publication` (发布前删除)
4. 将路线图验收标准与现有产品声明分开。
5. 仅在证据指向一个实际 URL 或命令结果后，再更新发布文案。
6. 标签创建 (tag creation)、npm 发布 (npm publish)、插件提交 (plugin submission)、市场编辑 (marketplace edits)、订阅变更 (subscription changes) 和公告发布 (announcement posting) 需要经过审批。

## 不可接受路径 (Rejected Path)

不要因为存在路线图条目、试运行 (dry run) 通过或已知市场 URL，就声称计费已上线 (live)。路线图意图和试运行发布证据并不代表计费状态。

不要通过评估器运行 (evaluator run) 来编辑套餐限制、订阅、席位、授权或市场元数据。这些属于产品/运维人员的操作，需要有各自的审批流程。

## 验证关卡 (Validation Gates)

- `rg -n "billing|Billing|Marketplace|marketplace|subscription|seat|entitlement|plan" README.md docs/releases/2.0.0-rc.1 docs/ECC-2.0-GA-ROADMAP.md`
- `gh api repos/ECC-Tools/ECC-Tools`
- 手动在线检查 `https://github.com/marketplace/ecc-tools`
- `npx --yes markdownlint-cli docs/releases/2.0.0-rc.1/*.md docs/ECC-2.0-GA-ROADMAP.md`
- `git diff --check`

在发布文案发布之前，将相关证据记录在维护者拥有的 PR (maintainer-owned PR) 中。
