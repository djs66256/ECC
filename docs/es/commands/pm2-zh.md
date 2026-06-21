---
description: 分析项目并为检测到的前端、后端或数据库服务生成 PM2 服务命令。
translated_from: pm2.md
translated_at: 2026-06-21
---

# PM2 初始化 (PM2 Init)

自动分析项目并生成 PM2 服务命令。

**命令 (Comando)**: `$ARGUMENTS`

---

## 工作流程 (Flujo de Trabajo)

1. 检查 PM2（若缺失，通过 `npm install -g pm2` 安装）
2. 扫描项目以识别服务（前端/后端/数据库）
3. 生成配置文件和单个命令文件

---

## 服务检测 (Detección de Servicios)

| 类型 | 检测方式 | 默认端口 |
|------|----------|---------|
| Vite | vite.config.* | 5173 |
| Next.js | next.config.* | 3000 |
| Nuxt | nuxt.config.* | 3000 |
| CRA | package.json 中的 react-scripts | 3000 |
| Express/Node | server/backend/api 目录 + package.json | 3000 |
| FastAPI/Flask | requirements.txt / pyproject.toml | 8000 |
| Go | go.mod / main.go | 8080 |

**端口检测优先级 (Prioridad de Detección de Puerto)**: 用户指定 > .env > 配置文件 > 脚本参数 > 默认端口

---

## 生成的文件 (Archivos Generados)

```
project/
├── ecosystem.config.cjs              # PM2 配置
├── {backend}/start.cjs               # Python 包装脚本（如适用）
└── .claude/
    ├── commands/
    │   ├── pm2-all.md                # 启动全部 + 监控
    │   ├── pm2-all-stop.md           # 停止全部
    │   ├── pm2-all-restart.md        # 重启全部
    │   ├── pm2-{puerto}.md           # 启动单个 + 日志
    │   ├── pm2-{puerto}-stop.md      # 停止单个
    │   ├── pm2-{puerto}-restart.md   # 重启单个
    │   ├── pm2-logs.md               # 查看所有日志
    │   └── pm2-status.md             # 查看状态
    └── scripts/
        ├── pm2-logs-{puerto}.ps1     # 单个服务日志
        └── pm2-monit.ps1             # PM2 监控器
```

---

## Windows 配置（重要）(Configuración Windows - IMPORTANTE)

### ecosystem.config.cjs

**必须使用 `.cjs` 扩展名**

```javascript
module.exports = {
  apps: [
    // Node.js (Vite/Next/Nuxt)
    {
      name: 'project-3000',
      cwd: './packages/web',
      script: 'node_modules/vite/bin/vite.js',
      args: '--port 3000',
      interpreter: 'C:/Program Files/nodejs/node.exe',
      env: { NODE_ENV: 'development' }
    }
  ]
}
```

---

## 关键规则 (Reglas Clave)

1. **配置文件**: `ecosystem.config.cjs`（而非 .js）
2. **Node.js**: 直接指定二进制路径 + 解释器
3. **Python**: Node.js 包装脚本 + `windowsHide: true`
4. **打开新窗口**: `start wt.exe -d "{ruta}" pwsh -NoExit -c "comando"`
5. **最小内容**: 每个命令文件仅有 1-2 行描述 + bash 代码块
6. **直接执行**: 无需 AI 解析，只需执行 bash 命令

---

## 初始化后摘要 (Resumen Post-Init)

生成所有文件后：

```
## PM2 初始化完成 (PM2 Init Completado)

**服务 (Servicios):**

| 端口 | 名称 | 类型 |
|--------|--------|------|
| {puerto} | {nombre} | {tipo} |

**Claude 命令 (Comandos Claude):** /pm2-all, /pm2-all-stop, /pm2-{puerto}, /pm2-{puerto}-stop, /pm2-logs, /pm2-status

**终端命令 (Comandos de Terminal):**
pm2 start ecosystem.config.cjs   # 首次
pm2 start all                    # 首次之后
pm2 stop all / pm2 restart all
pm2 logs / pm2 status / pm2 monit
pm2 resurrect                    # 恢复已保存列表
```
