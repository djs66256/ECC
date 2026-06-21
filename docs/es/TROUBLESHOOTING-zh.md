# 故障排除指南

Everything Claude Code (ECC) 插件的常见问题及解决方案。

## 目录

- [内存与上下文问题](#内存与上下文问题)
- [Agent Harness 故障](#agent-harness-故障)
- [Hooks 与工作流错误](#hooks-与工作流错误)
- [安装与配置](#安装与配置)
- [性能问题](#性能问题)
- [常见错误消息](#常见错误消息)
- [获取帮助](#获取帮助)

---

## 内存与上下文问题

### 上下文窗口溢出

**症状：** "Context too long" 错误或不完整的响应

**原因：**
- 大文件超出 token 限制
- 累积的对话历史
- 单个会话中多个大型工具输出

**解决方案：**
```bash
# 1. 清除对话历史并重新开始
# 使用 Claude Code："New Chat" 或 Cmd/Ctrl+Shift+N

# 2. 在分析前减小文件大小
head -n 100 large-file.log > sample.log

# 3. 对大输出使用流式处理
head -n 50 large-file.txt

# 4. 将任务拆分为更小的片段
# 不要使用："分析所有 50 个文件"
# 而使用："分析 src/components/ 目录中的文件"
```

### 内存持久化失败

**症状：** Agent 无法记住之前的上下文或观察结果

**原因：**
- continuous-learning hooks 被禁用
- 观察文件损坏
- 项目检测失败

**解决方案：**
```bash
# 检查观察结果是否正在记录
ls ~/.claude/homunculus/projects/*/observations.jsonl

# 查找当前项目的 hash id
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
    raise SystemExit("在 ~/.claude/homunculus/projects.json 中未找到项目 hash")
PY

# 查看该项目的最近观察结果
tail -20 ~/.claude/homunculus/projects/<项目-hash>/observations.jsonl

# 在重新创建前备份损坏的观察文件
mv ~/.claude/homunculus/projects/<项目-hash>/observations.jsonl \
  ~/.claude/homunculus/projects/<项目-hash>/observations.jsonl.bak.$(date +%Y%m%d-%H%M%S)

# 检查 hooks 是否已启用
grep -r "observe" ~/.claude/settings.json
```

---

## Agent Harness 故障

### Agent 未找到

**症状：** "Agent not loaded" 或 "Unknown agent" 错误

**原因：**
- 插件未正确安装
- Agent 路径配置错误
- Marketplace 安装与手动安装不兼容

**解决方案：**
```bash
# 检查插件安装
ls ~/.claude/plugins/cache/

# 确认 agent 存在（marketplace 安装）
ls ~/.claude/plugins/cache/*/agents/

# 手动安装时，agent 应位于：
ls ~/.claude/agents/  # 仅自定义 agents

# 重新加载插件
# Claude Code → Settings → Extensions → Reload
```

### 工作流挂起

**症状：** Agent 开始执行但永不结束

**原因：**
- Agent 逻辑中出现无限循环
- 阻塞等待用户输入
- 等待 API 的网络超时

**解决方案：**
```bash
# 1. 检查阻塞的进程
ps aux | grep claude

# 2. 启用调试模式
export CLAUDE_DEBUG=1

# 3. 设置更短的超时时间
export CLAUDE_TIMEOUT=30

# 4. 检查网络连接
curl -I https://api.anthropic.com
```

### 工具使用错误

**症状：** "Tool execution failed" 或权限被拒绝

**原因：**
- 缺少依赖（npm, python 等）
- 文件权限不足
- 路径未找到

**解决方案：**
```bash
# 检查所需的工具是否已安装
which node python3 npm git

# 修复 hook 脚本的权限
chmod +x ~/.claude/plugins/cache/*/hooks/*.sh
chmod +x ~/.claude/plugins/cache/*/skills/*/hooks/*.sh

# 检查 PATH 是否包含必要的二进制文件
echo $PATH
```

---

## Hooks 与工作流错误

### Hooks 未触发

**症状：** Pre/post hooks 未执行

**原因：**
- Hooks 未在 settings.json 中注册
- Hook 语法无效
- Hook 脚本不可执行

**解决方案：**
```bash
# 检查 hooks 是否已注册
grep -A 10 '"hooks"' ~/.claude/settings.json

# 确认 hook 文件存在且可执行
ls -la ~/.claude/plugins/cache/*/hooks/

# 手动测试 hook
bash ~/.claude/plugins/cache/*/hooks/pre-bash.sh <<< '{"command":"echo test"}'

# 重新注册 hooks（使用插件时）
# 在 Claude Code 配置中禁用然后重新启用插件
```

### Python/Node 版本不兼容

**症状：** "python3 not found" 或 "node: command not found"

**原因：**
- 缺少 Python/Node 安装
- PATH 未配置
- Python 版本不正确（Windows）

**解决方案：**
```bash
# 安装 Python 3（如果缺少）
# macOS: brew install python3
# Ubuntu: sudo apt install python3
# Windows: 从 python.org 下载

# 安装 Node.js（如果缺少）
# macOS: brew install node
# Ubuntu: sudo apt install nodejs npm
# Windows: 从 nodejs.org 下载

# 确认安装
python3 --version
node --version
npm --version

# Windows：确保 python（不是 python3）可用
python --version
```

### 开发服务器阻止器误报

**症状：** Hook 阻止了包含 "dev" 的合法命令

**原因：**
- Heredoc 内容触发了模式匹配
- 带有 "dev" 参数的非开发命令

**解决方案：**
```bash
# 此问题已在 v1.8.0+（PR #371）中修复
# 将插件更新到最新版本

# 替代方案：将开发服务器包装在 tmux 中
tmux new-session -d -s dev "npm run dev"
tmux attach -t dev

# 必要时临时禁用该 hook
# 编辑 ~/.claude/settings.json 并移除 pre-bash hook
```

---

## 安装与配置

### 插件无法加载

**症状：** 安装后插件功能不可用

**原因：**
- Marketplace 缓存未更新
- Claude Code 版本不兼容
- 插件文件损坏
- Claude 本地配置被删除或重置

**解决方案：**
```bash
# 首先检查 ECC 识别到的本机信息
ecc list-installed
ecc doctor
ecc repair

# 仅在 doctor/repair 无法恢复缺失文件时重新安装

# 在更改前检查插件缓存
ls -la ~/.claude/plugins/cache/

# 备份插件缓存而非删除
mv ~/.claude/plugins/cache ~/.claude/plugins/cache.backup.$(date +%Y%m%d-%H%M%S)
mkdir -p ~/.claude/plugins/cache

# 从 marketplace 重新安装
# Claude Code → Extensions → Everything Claude Code → Uninstall
# 然后从 marketplace 重新安装

# 如果问题在于 marketplace/账户访问权限，请单独使用 ECC Tools 的账户/账单恢复功能；
# 不要用重新安装替代账户恢复

# 检查 Claude Code 版本
claude --version
# 需要 Claude Code 2.0+

# 手动安装（如果 marketplace 失败）
git clone https://github.com/affaan-m/everything-claude-code.git
cp -r everything-claude-code ~/.claude/plugins/ecc
```

### 包管理器检测失败

**症状：** 使用了错误的包管理器（使用 npm 而非 pnpm）

**原因：**
- 缺少锁定文件
- 未设置 CLAUDE_PACKAGE_MANAGER
- 多个锁定文件导致检测混淆

**解决方案：**
```bash
# 全局设置首选包管理器
export CLAUDE_PACKAGE_MANAGER=pnpm
# 添加到 ~/.bashrc 或 ~/.zshrc

# 或按项目配置
echo '{"packageManager": "pnpm"}' > .claude/package-manager.json

# 或使用 package.json 中的字段
npm pkg set packageManager="pnpm@8.15.0"

# 警告：删除锁定文件可能会更改已安装的依赖版本。
# 先提交或备份锁定文件，然后执行全新安装并重新运行 CI。
# 仅当你有意切换包管理器时才执行此操作。
rm package-lock.json  # 如果使用 pnpm/yarn/bun
```

---

## 性能问题

### 响应时间缓慢

**症状：** Agent 响应超过 30 秒

**原因：**
- 大型观察文件
- 太多活跃的 hooks
- API 网络延迟

**解决方案：**
```bash
# 归档大型观察文件而非删除
archive_dir="$HOME/.claude/homunculus/archive/$(date +%Y%m%d)"
mkdir -p "$archive_dir"
find ~/.claude/homunculus/projects -name "observations.jsonl" -size +10M -exec sh -c '
  for file do
    base=$(basename "$(dirname "$file")")
    gzip -c "$file" > "'"$archive_dir"'/${base}-observations.jsonl.gz"
    : > "$file"
  done
' sh {} +

# 临时禁用未使用的 hooks
# 编辑 ~/.claude/settings.json

# 保持活跃的观察文件较小
# 大型文件应放在 ~/.claude/homunculus/archive/ 下
```

### 高 CPU 使用率

**症状：** Claude Code 占用 100% CPU

**原因：**
- 无限的观察循环
- 在大目录中监视文件
- Hooks 中的内存泄漏

**解决方案：**
```bash
# 检查失控进程
top -o cpu | grep claude

# 临时禁用持续学习
touch ~/.claude/homunculus/disabled

# 重启 Claude Code
# Cmd/Ctrl+Q 然后重新打开

# 检查观察文件大小
du -sh ~/.claude/homunculus/*/
```

---

## 常见错误消息

### "EACCES: permission denied"

```bash
# 修复 hooks 的权限
find ~/.claude/plugins -name "*.sh" -exec chmod +x {} \;

# 修复观察目录的权限
chmod -R u+rwX,go+rX ~/.claude/homunculus
```

### "MODULE_NOT_FOUND"

```bash
# 安装插件依赖
cd ~/.claude/plugins/cache/ecc
npm install

# 或手动安装
cd ~/.claude/plugins/ecc
npm install
```

### "spawn UNKNOWN"

```bash
# 特定于 Windows：确保脚本使用正确的换行符
# 将 CRLF 转换为 LF
find ~/.claude/plugins -name "*.sh" -exec dos2unix {} \;

# 或安装 dos2unix
# macOS: brew install dos2unix
# Ubuntu: sudo apt install dos2unix
```

---

## 获取帮助

如果你仍然遇到问题：

1. **查看 GitHub Issues**：[github.com/affaan-m/everything-claude-code/issues](https://github.com/affaan-m/everything-claude-code/issues)
2. **启用调试日志**：
   ```bash
   export CLAUDE_DEBUG=1
   export CLAUDE_LOG_LEVEL=debug
   ```
3. **收集诊断信息**：
   ```bash
   claude --version
   node --version
   python3 --version
   echo $CLAUDE_PACKAGE_MANAGER
   ls -la ~/.claude/plugins/cache/
   ```
4. **提交 Issue**：附上调试日志、错误消息和诊断信息

---

## 相关文档

- [README.md](README.md) - 安装与功能
- [CONTRIBUTING.md](CONTRIBUTING.md) - 开发指南
- [docs/](../../docs/) - 详细文档
- [examples/](examples/) - 使用示例
