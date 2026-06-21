---
translated_from: TROUBLESHOOTING.md
translated_at: 2026-06-21
---

# 故障排除指南

Everything Claude Code (ECC) 插件的常见问题与解决方案。

## 目录

- [内存与上下文问题](#内存与上下文问题)
- [Agent Harness 故障](#agent-harness-故障)
- [Hook 与工作流错误](#hook-与工作流错误)
- [安装与设置](#安装与设置)
- [性能问题](#性能问题)
- [常见错误消息](#常见错误消息)
- [获取帮助](#获取帮助)

---

## 内存与上下文问题

### 上下文窗口溢出

**症状：** "Context too long" 错误或不完整的响应

**原因：**
- 上传超过 Token 限制的大文件
- 累积的对话历史
- 单次会话内多个大型工具输出

**解决方案：**
```bash
# 1. 清除对话历史并重新开始
# Claude Code: "New Chat" 或 Cmd/Ctrl+Shift+N

# 2. 分析前缩小文件大小
head -n 100 large-file.log > sample.log

# 3. 对大型输出使用流式处理
head -n 50 large-file.txt

# 4. 将任务拆分为小块
# 替代方案: "分析全部50个文件"
# 使用: "分析 src/components/ 目录中的文件"
```

### 内存持久化失败

**症状：** Agent 不记得之前的上下文或观察

**原因：**
- 持续学习 Hook 被禁用
- 观察文件损坏
- 项目检测失败

**解决方案：**
```bash
# 确认观察是否已记录
ls ~/.claude/homunculus/projects/*/observations.jsonl

# 查找当前项目的哈希 ID
python3 - <<'PY'
import json, os
registry_path = os.path.expanduser("~/.claude/homunculus/projects.json")
with open(registry_path) as f:
    registry = json.load(f)
for project_id, meta in registry.items():
    if meta.get("root") == os.getcwd():
        print(project_id)
        break
else:
    raise SystemExit("Project hash not found in ~/.claude/homunculus/projects.json")
PY

# 显示该项目最近的观察
tail -20 ~/.claude/homunculus/projects/<project-hash>/observations.jsonl

# 重新创建损坏的观察文件前先备份
mv ~/.claude/homunculus/projects/<project-hash>/observations.jsonl \
  ~/.claude/homunculus/projects/<project-hash>/observations.jsonl.bak.$(date +%Y%m%d-%H%M%S)

# 确认 Hook 是否启用
grep -r "observe" ~/.claude/settings.json
```

---

## Agent Harness 故障

### Agent 未找到

**症状：** "Agent not loaded" 或 "Unknown agent" 错误

**原因：**
- 插件未正确安装
- Agent 路径配置错误
- Marketplace 与手动安装不一致

**解决方案：**
```bash
# 确认插件安装
ls ~/.claude/plugins/cache/

# 确认 Agent 是否存在（Marketplace 安装）
ls ~/.claude/plugins/cache/*/agents/

# 手动安装时，Agent 位于以下位置:
ls ~/.claude/agents/  # 仅自定义 Agent

# 重新加载插件
# Claude Code → Settings → Extensions → Reload
```

### 工作流执行挂起

**症状：** Agent 启动但未完成

**原因：**
- Agent 逻辑中的无限循环
- 被用户输入阻塞
- 等待 API 的网络超时

**解决方案：**
```bash
# 1. 检查卡住的进程
ps aux | grep claude

# 2. 启用调试模式
export CLAUDE_DEBUG=1

# 3. 设置更短的超时时间
export CLAUDE_TIMEOUT=30

# 4. 检查网络连接
curl -I https://api.anthropic.com
```

### 工具使用错误

**症状：** "Tool execution failed" 或权限拒绝

**原因：**
- 缺少必要的依赖（npm、python 等）
- 文件权限不足
- 路径未找到

**解决方案：**
```bash
# 确认所需工具是否已安装
which node python3 npm git

# 修复 Hook 脚本的权限
chmod +x ~/.claude/plugins/cache/*/hooks/*.sh
chmod +x ~/.claude/plugins/cache/*/skills/*/hooks/*.sh

# 确认 PATH 包含必要的二进制文件
echo $PATH
```

---

## Hook 与工作流错误

### Hook 未触发

**症状：** Pre/Post Hook 未执行

**原因：**
- Hook 未在 settings.json 中注册
- Hook 语法无效
- Hook 脚本不可执行

**解决方案：**
```bash
# 确认 Hook 是否已注册
grep -A 10 '"hooks"' ~/.claude/settings.json

# 确认 Hook 文件存在且可执行
ls -la ~/.claude/plugins/cache/*/hooks/

# 手动测试 Hook
bash ~/.claude/plugins/cache/*/hooks/pre-bash.sh <<< '{"command":"echo test"}'

# 重新注册 Hook（使用插件时）
# 在 Claude Code 设置中先禁用插件，再重新启用
```

### Python/Node 版本不匹配

**症状：** "python3 not found" 或 "node: command not found"

**原因：**
- Python/Node 未安装
- PATH 未设置
- Python 版本错误（Windows）

**解决方案：**
```bash
# 安装 Python 3（如缺失）
# macOS: brew install python3
# Ubuntu: sudo apt install python3
# Windows: 从 python.org 下载

# 安装 Node.js（如缺失）
# macOS: brew install node
# Ubuntu: sudo apt install nodejs npm
# Windows: 从 nodejs.org 下载

# 确认安装
python3 --version
node --version
npm --version

# Windows: 确认 python 而非 python3 是否可用
python --version
```

### 开发服务器拦截器误判

**症状：** Hook 拦截包含 "dev" 的合法命令

**原因：**
- Here 文档内容触发模式匹配
- 参数中包含 "dev" 的非开发命令

**解决方案：**
```bash
# v1.8.0+ 已修复（PR #371）
# 将插件升级到最新版本

# 临时解决方案: 用 tmux 包装开发服务器
tmux new-session -d -s dev "npm run dev"
tmux attach -t dev

# 必要时临时禁用 Hook
# 编辑 ~/.claude/settings.json 删除 pre-bash Hook
```

---

## 安装与设置

### 插件未加载

**症状：** 安装后插件功能不可用

**原因：**
- Marketplace 缓存未更新
- Claude Code 版本不兼容
- 插件文件损坏
- 本地 Claude 设置被清除或重置

**解决方案：**
```bash
# 首先确认 ECC 关于此机器的信息
ecc list-installed
ecc doctor
ecc repair

# 仅当 doctor/repair 无法恢复缺失文件时才重新安装

# 变更前检查插件缓存
ls -la ~/.claude/plugins/cache/

# 备份插件缓存而非直接删除
mv ~/.claude/plugins/cache ~/.claude/plugins/cache.backup.$(date +%Y%m%d-%H%M%S)
mkdir -p ~/.claude/plugins/cache

# 从 Marketplace 重新安装
# Claude Code → Extensions → Everything Claude Code → Uninstall
# 然后从 Marketplace 重新安装

# 如果问题在于 Marketplace/账户访问，请另行使用 ECC Tools 的 billing/账户恢复
# 不要将重新安装作为账户恢复的替代方案

# 确认 Claude Code 版本
claude --version
# 需要 Claude Code 2.0+

# 手动安装（Marketplace 失败时）
git clone https://github.com/affaan-m/everything-claude-code.git
cp -r everything-claude-code ~/.claude/plugins/ecc
```

### 包管理器检测失败

**症状：** 使用了错误的包管理器（用 npm 代替 pnpm）

**原因：**
- 锁定文件不存在
- 未设置 CLAUDE_PACKAGE_MANAGER
- 多个锁定文件干扰检测

**解决方案：**
```bash
# 全局设置首选包管理器
export CLAUDE_PACKAGE_MANAGER=pnpm
# 添加到 ~/.bashrc 或 ~/.zshrc

# 或按项目设置
echo '{"packageManager": "pnpm"}' > .claude/package-manager.json

# 或使用 package.json 字段
npm pkg set packageManager="pnpm@8.15.0"

# 警告: 删除锁定文件可能会更改已安装依赖项的版本
# 首先提交或备份锁定文件，然后执行全新安装并重新运行 CI
# 仅在有意识地切换包管理器时执行
rm package-lock.json  # 使用 pnpm/yarn/bun 时
```

---

## 性能问题

### 响应延迟

**症状：** Agent 响应耗时超过 30 秒

**原因：**
- 大型观察文件
- 活动 Hook 过多
- API 网络延迟

**解决方案：**
```bash
# 归档而非删除大型观察
archive_dir="$HOME/.claude/homunculus/archive/$(date +%Y%m%d)"
mkdir -p "$archive_dir"
find ~/.claude/homunculus/projects -name "observations.jsonl" -size +10M -exec sh -c '
  for file do
    base=$(basename "$(dirname "$file")")
    gzip -c "$file" > "'"$archive_dir"'/${base}-observations.jsonl.gz"
    : > "$file"
  done
' sh {} +

# 临时禁用未使用的 Hook
# 编辑 ~/.claude/settings.json

# 保持活动观察文件较小
# 大型存档放置在 ~/.claude/homunculus/archive/
```

### 高 CPU 使用率

**症状：** Claude Code 消耗 100% CPU

**原因：**
- 无限观察循环
- 大目录的文件监视
- Hook 内的内存泄漏

**解决方案：**
```bash
# 检查失控进程
top -o cpu | grep claude

# 临时禁用持续学习
touch ~/.claude/homunculus/disabled

# 重启 Claude Code
# Cmd/Ctrl+Q 退出后重新启动

# 检查观察文件大小
du -sh ~/.claude/homunculus/*/
```

---

## 常见错误消息

### "EACCES: permission denied"

```bash
# 修复 Hook 权限
find ~/.claude/plugins -name "*.sh" -exec chmod +x {} \;

# 修复观察目录权限
chmod -R u+rwX,go+rX ~/.claude/homunculus
```

### "MODULE_NOT_FOUND"

```bash
# 安装插件依赖
cd ~/.claude/plugins/cache/ecc
npm install

# 或手动安装的情况
cd ~/.claude/plugins/ecc
npm install
```

### "spawn UNKNOWN"

```bash
# Windows 特有: 确认脚本使用正确的换行符
# 将 CRLF 转换为 LF
find ~/.claude/plugins -name "*.sh" -exec dos2unix {} \;

# 或安装 dos2unix
# macOS: brew install dos2unix
# Ubuntu: sudo apt install dos2unix
```

---

## 获取帮助

如果问题仍未解决：

1. **查看 GitHub Issues**: [github.com/affaan-m/everything-claude-code/issues](https://github.com/affaan-m/everything-claude-code/issues)
2. **启用调试日志**:
   ```bash
   export CLAUDE_DEBUG=1
   export CLAUDE_LOG_LEVEL=debug
   ```
3. **收集诊断信息**:
   ```bash
   claude --version
   node --version
   python3 --version
   echo $CLAUDE_PACKAGE_MANAGER
   ls -la ~/.claude/plugins/cache/
   ```
4. **创建 Issue**: 请附上调试日志、错误消息和诊断信息

---

## 相关文档

- [README.md](./README.md) - 安装与功能
- [CONTRIBUTING.md](./CONTRIBUTING.md) - 开发指南
- [docs/](./) - 详细文档
- [examples/](./examples/) - 使用示例
