# 故障排除指南 (Sorun Giderme Rehberi)

Everything Claude Code (ECC) 插件的常见问题及解决方案。

## 目录 (I·indekiler)

- [内存与上下文问题](#bellek-ve-context-sorunları)
- [Agent Harness 错误](#ajan-harness-hataları)
- [Hook 与工作流错误](#hook-ve-i·ş-akışı-hataları)
- [安装与配置](#kurulum-ve-yapılandırma)
- [性能问题](#performans-sorunları)
- [常见错误消息](#yaygın-hata-mesajları)
- [获取帮助](#yardım-alma)

---

## 内存与上下文问题 (Bellek ve Context Sorunları)

### 上下文窗口溢出 (Context Window Ta·şması)

**症状：** "Context too long" 错误或响应不完整

**原因：**
- 超过 token 限制的大文件加载
- 累积的对话历史
- 单次会话中多个大型工具输出

**解决方案：**
```bash
# 1. 清理对话历史并重新开始
# Claude Code 使用方法："New Chat" 或 Cmd/Ctrl+Shift+N

# 2. 分析前缩小文件体积
head -n 100 large-file.log > sample.log

# 3. 对大输出使用流式处理
head -n 50 large-file.txt

# 4. 将任务拆分为更小的部分
# 不要使用："分析全部 50 个文件"
# 应使用："分析 src/components/ 目录中的文件"
```

### 内存持久性错误 (Bellek Kalıcılığı Hataları)

**症状：** Agent（代理）不记得之前的上下文或观察结果

**原因：**
- 连续学习 hook（钩子）被禁用
- 观察文件损坏
- 项目检测错误

**解决方案：**
```bash
# 检查观察结果是否已保存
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

# 查看该项目的最近观察结果
tail -20 ~/.claude/homunculus/projects/<project-hash>/observations.jsonl

# 重建损坏的 observations 文件前先备份
mv ~/.claude/homunculus/projects/<project-hash>/observations.jsonl \
  ~/.claude/homunculus/projects/<project-hash>/observations.jsonl.bak.$(date +%Y%m%d-%H%M%S)

# 确认 hook 已启用
grep -r "observe" ~/.claude/settings.json
```

---

## Agent Harness 错误 (Ajan Harness Hataları)

### Agent 未找到 (Ajan Bulunamadı)

**症状：** "Agent not loaded" 或 "Unknown agent" 错误

**原因：**
- 插件未正确安装
- Agent（代理）路径配置错误
- Marketplace（市场）与手动安装不兼容

**解决方案：**
```bash
# 检查插件安装
ls ~/.claude/plugins/cache/

# 确认 agent 存在（市场安装）
ls ~/.claude/plugins/cache/*/agents/

# 手动安装的 agent 应在以下位置：
ls ~/.claude/agents/  # 仅限自定义 agent

# 重新加载插件
# Claude Code → Settings → Extensions → Reload
```

### 工作流执行卡住 (İ·ş Akı·şı Yürütmesi Takılıyor)

**症状：** Agent（代理）启动但从未完成

**原因：**
- Agent 逻辑中存在无限循环
- 卡在等待用户输入
- 等待 API 时网络超时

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

### 工具使用错误 (Araç Kullanı·m Hataları)

**症状：** "Tool execution failed" 或权限被拒绝

**原因：**
- 缺少依赖项（npm, python 等）
- 文件权限不足
- 路径未找到

**解决方案：**
```bash
# 确认所需工具已安装
which node python3 npm git

# 修复 hook 脚本权限
chmod +x ~/.claude/plugins/cache/*/hooks/*.sh
chmod +x ~/.claude/plugins/cache/*/skills/*/hooks/*.sh

# 检查 PATH 是否包含所需的二进制文件
echo $PATH
```

---

## Hook 与工作流错误 (Hook ve İ·ş Akı·şı Hataları)

### Hook 不工作 (Hook'lar Çalı·şmıyor)

**症状：** Pre/post hook 不执行

**原因：**
- Hook 未在 settings.json 中注册
- Hook 语法无效
- Hook 脚本不可执行

**解决方案：**
```bash
# 检查 hook 是否已注册
grep -A 10 '"hooks"' ~/.claude/settings.json

# 确认 hook 文件存在且可执行
ls -la ~/.claude/plugins/cache/*/hooks/

# 手动测试 hook
bash ~/.claude/plugins/cache/*/hooks/pre-bash.sh <<< '{"command":"echo test"}'

# 重新注册 hook（如果使用插件）
# 在 Claude Code 设置中禁用插件并重新启用
```

### Python/Node 版本不兼容 (Python/Node Sürüm Uyumsuzlukları)

**症状：** "python3 not found" 或 "node: command not found"

**原因：**
- Python/Node 未安装
- PATH 未配置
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

# Windows：确保 python（而非 python3）可以运行
python --version
```

### Dev Server Blocker 误报 (Dev Server Blocker Yanlış Pozitifleri)

**症状：** Hook 阻止了包含 "dev" 的合法命令

**原因：**
- Heredoc 内容触发了模式匹配
- 参数中包含 "dev" 的非 dev 命令

**解决方案：**
```bash
# 此问题已在 v1.8.0+ 中修复（PR #371）
# 请将插件升级到最新版本

# 临时解决方案：将 dev 服务器包装在 tmux 中
tmux new-session -d -s dev "npm run dev"
tmux attach -t dev

# 如有需要，可临时禁用 hook
# 编辑 ~/.claude/settings.json 并移除 pre-bash hook
```

---

## 安装与配置 (Kurulum ve Yapılandırma)

### 插件无法加载 (Eklenti Yüklenmiyor)

**症状：** 安装后插件功能不可用

**原因：**
- Marketplace（市场）缓存未更新
- Claude Code 版本不兼容
- 插件文件损坏

**解决方案：**
```bash
# 在删除前检查插件缓存
ls -la ~/.claude/plugins/cache/

# 备份而非删除插件缓存
mv ~/.claude/plugins/cache ~/.claude/plugins/cache.backup.$(date +%Y%m%d-%H%M%S)
mkdir -p ~/.claude/plugins/cache

# 从 Marketplace 重新安装
# Claude Code → Extensions → Everything Claude Code → Uninstall
# 然后从 marketplace 重新安装

# 检查 Claude Code 版本
claude --version
# 需要 Claude Code 2.0+

# 手动安装（如果 marketplace 失败）
git clone https://github.com/affaan-m/everything-claude-code.git
cp -r everything-claude-code ~/.claude/plugins/ecc
```

### 包管理器检测失败 (Paket Yöneticisi Algılaması Başarısız)

**症状：** 使用了错误的包管理器（例如用 npm 代替 pnpm）

**原因：**
- lock 文件不存在
- CLAUDE_PACKAGE_MANAGER 未设置
- 多个 lock 文件干扰了检测

**解决方案：**
```bash
# 全局设置首选包管理器
export CLAUDE_PACKAGE_MANAGER=pnpm
# 添加到 ~/.bashrc 或 ~/.zshrc

# 或按项目设置
echo '{"packageManager": "pnpm"}' > .claude/package-manager.json

# 或使用 package.json 字段
npm pkg set packageManager="pnpm@8.15.0"

# 警告：移除 lock 文件可能会更改已安装的依赖版本。
# 先提交或备份 lock 文件，然后重新安装并重新运行 CI。
# 仅在有意切换包管理器时执行此操作。
rm package-lock.json  # 如果使用 pnpm/yarn/bun
```

---

## 性能问题 (Performans Sorunları)

### 响应速度慢 (Yavaş Yanıt Süreleri)

**症状：** Agent（代理）响应需要 30 秒以上

**原因：**
- 大型观察文件
- 过多活跃的 hook（钩子）
- 访问 API 的网络延迟

**解决方案：**
```bash
# 归档而非删除大型观察文件
archive_dir="$HOME/.claude/homunculus/archive/$(date +%Y%m%d)"
mkdir -p "$archive_dir"
find ~/.claude/homunculus/projects -name "observations.jsonl" -size +10M -exec sh -c '
  for file do
    base=$(basename "$(dirname "$file")")
    gzip -c "$file" > "'"$archive_dir"'/${base}-observations.jsonl.gz"
    : > "$file"
  done
' sh {} +

# 临时禁用未使用的 hook
# 编辑 ~/.claude/settings.json

# 保持活跃的观察文件较小
# 大型归档应放在 ~/.claude/homunculus/archive/ 下
```

### CPU 使用率高 (Yüksek CPU Kullanı·mı)

**症状：** Claude Code 消耗 100% CPU

**原因：**
- 无限的观察循环
- 在大型目录中监视文件
- Hook（钩子）中的内存泄漏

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

## 常见错误消息 (Yaygın Hata Mesajları)

### "EACCES: permission denied"

```bash
# 修复 hook 权限
find ~/.claude/plugins -name "*.sh" -exec chmod +x {} \;

# 修复观察目录权限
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
# Windows 特有：确保脚本使用正确的换行符
# 将 CRLF 转换为 LF
find ~/.claude/plugins -name "*.sh" -exec dos2unix {} \;

# 或安装 dos2unix
# macOS: brew install dos2unix
# Ubuntu: sudo apt install dos2unix
```

---

## 获取帮助 (Yardı·m Alma)

如果您仍遇到问题：

1. **检查 GitHub Issues**：[github.com/affaan-m/everything-claude-code/issues](https://github.com/affaan-m/everything-claude-code/issues)
2. **启用 Debug 日志**：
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
4. **提交 Issue**：请附上 debug 日志、错误消息和诊断信息

---

## 相关文档 (İ·lgili Dokümantasyon)

- [README.md](./README.md) - 安装与功能
- [CONTRIBUTING.md](./CONTRIBUTING.md) - 开发指南
- [docs/](../) - 详细文档
- [examples/](./examples/) - 使用示例
