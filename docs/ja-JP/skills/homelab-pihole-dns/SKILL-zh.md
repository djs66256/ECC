---
name: homelab-pihole-dns
description: 家庭实验室 Pi-hole DNS 配置、广告拦截、隐私保护以及自定义域名解析。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 家庭实验室 Pi-hole DNS (Homelab Pi-hole DNS)

Pi-hole 是一个全网络范围的 DNS 广告拦截器，可在 Raspberry Pi 或任何 Linux 主机上运行。
网络中的每台设备都会自动获得广告和恶意软件域名拦截能力，无需安装浏览器扩展。

## 何时使用 (When to Use)

- 在 Raspberry Pi 或 Linux 主机上安装 Pi-hole
- 将 Pi-hole 配置为家庭网络的 DNS 服务器
- 添加或管理黑名单（blocklist）
- 设置 DNS-over-HTTPS（DoH，基于 HTTPS 的 DNS）上游解析器
- 创建本地 DNS 记录（例如 `nas.home.lan`、`pi.home.lan`）
- 排查安装 Pi-hole 后无法上网的设备问题
- 与 DHCP 配合使用或替代 DHCP 运行 Pi-hole

## Pi-hole 的工作原理 (How Pi-hole Works)

```
正常流程（无 Pi-hole）：
  设备 → 请求 ads.tracker.com → ISP DNS → 真实 IP → 广告加载

使用 Pi-hole：
  设备 → 请求 ads.tracker.com → Pi-hole DNS → 被拦截（返回 0.0.0.0）→ 无广告

所有 DNS 查询首先经过 Pi-hole。
Pi-hole 根据黑名单进行检查。
被拦截的域名返回空响应 — 广告/追踪器不会加载。
允许的域名被转发到上游解析器（Cloudflare、Google 等）。
```

## 安装 (Installation)

### Docker（推荐）

Docker 是安装 Pi-hole 最简单的方式，同时便于更新和备份。

```yaml
# docker-compose.yml
services:
  pihole:
    image: pihole/pihole:<pinned-release-tag>
    container_name: pihole
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "80:80/tcp"          # Web 管理界面
    environment:
      TZ: "America/New_York"
      WEBPASSWORD: "${PIHOLE_WEBPASSWORD}"   # 通过 .env 文件或密钥设置
      PIHOLE_DNS_: "1.1.1.1;1.0.0.1"
      DNSMASQ_LISTENING: "all"
    volumes:
      - "./etc-pihole:/etc/pihole"
      - "./etc-dnsmasq.d:/etc/dnsmasq.d"
    restart: unless-stopped
    cap_add:
      - NET_ADMIN              # 仅当 Pi-hole 提供 DHCP 服务时需要
```

在部署前将 `<pinned-release-tag>` 替换为当前的 Pi-hole 发布标签。
对于长期运行的 DNS 基础设施，应避免使用 `latest` 标签，以便升级可控且可审查。

在与 `docker-compose.yml` 同目录的 `.env` 文件中设置 `PIHOLE_WEBPASSWORD`，将其 chmod 为 `600`，不要提交到 git — 切勿将密码直接写入 compose 文件。

访问 Web 管理界面：`http://<pi-ip>/admin`

### 裸机安装（Raspberry Pi OS / Debian / Ubuntu）

Pi-hole 在安装前需要静态 IP 地址。

```bash
# 步骤 1：分配静态 IP（在 Pi OS 上编辑 /etc/dhcpcd.conf）
sudo nano /etc/dhcpcd.conf
# 在底部添加：
interface eth0
static ip_address=192.168.3.2/24
static routers=192.168.3.1
static domain_name_servers=192.168.3.1

# 步骤 2：下载并在运行前检查安装程序。
# 优先使用 Pi-hole 为你的操作系统/版本提供的包或安装程序路径。
curl -sSL https://install.pi-hole.net -o pi-hole-install.sh
less pi-hole-install.sh   # 运行前先审查

# 步骤 3：运行
bash pi-hole-install.sh

# 按照交互式安装程序操作：
# 1. 选择网络接口（建议使用有线 eth0）
# 2. 选择上游 DNS（Cloudflare 或保留默认值 — 以后可以更改）
# 3. 确认静态 IP
# 4. 安装 Web 管理界面（推荐）
# 5. 记下最后显示的管理员密码
```

## 将网络指向 Pi-hole (Pointing Your Network at Pi-hole)

```
# 方法 1：在路由器的 DHCP 设置中更改 DNS（推荐）
  路由器管理界面 → DHCP 设置 → DNS 服务器
  主 DNS：192.168.3.2（Pi-hole IP）
  备用 DNS：严格拦截时留空，或使用第二个 Pi-hole。
            回退到公共 DNS（如 1.1.1.1）可在部署期间提高可用性，
            但可能因客户端直接查询而绕过拦截。

  所有设备将在下次 DHCP 续租时自动以 Pi-hole 作为 DNS。
  强制续租：重新连接 Wi-Fi，或在 Linux 上运行 'sudo dhclient -r && sudo dhclient'

# 方法 2：逐台设备设置 DNS（在全网络部署前测试时很有用）
  Windows：控制面板 → 网络适配器 → IPv4 属性 → 手动设置 DNS
  macOS：系统设置 → 网络 → 详情 → DNS → 手动设置
  Linux：/etc/resolv.conf 或 NetworkManager

# 方法 3：Pi-hole 作为 DHCP 服务器（替代路由器 DHCP）
  Pi-hole 管理界面 → 设置 → DHCP → 启用
  先禁用路由器上的 DHCP — 同一网络上两个 DHCP 服务器会导致冲突
  优点：主机名解析自动生效（设备注册其名称）
```

## 黑名单管理 (Blocklist Management)

```
# Pi-hole 管理界面 → 广告列表 → 添加新广告列表

# 推荐的黑名单：
  https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
  # 默认 — 20 万+ 域名

  https://blocklistproject.github.io/Lists/malware.txt
  # 恶意软件域名

  https://blocklistproject.github.io/Lists/tracking.txt
  # 追踪/遥测

# 添加列表后：
  工具 → 更新 Gravity（下载并编译所有黑名单）

# 如果某个网站被误拦截（误报）：
  Pi-hole 管理界面 → 白名单 → 添加域名
  示例：api.my-legitimate-service.com

# 实时查看拦截情况：
  仪表盘 → 查询日志（实时 DNS 查询流，显示拦截/允许状态）
```

## DNS-over-HTTPS 上游 (DNS-over-HTTPS Upstream)

通过 DNS-over-HTTPS（DoH，基于 HTTPS 的 DNS）加密你的 DNS 查询，使 ISP 无法看到你解析了哪些网站。

```bash
# 安装 cloudflared（Cloudflare 的 DoH 代理）。
# 优先使用 Cloudflare 的包仓库进行自动签名包验证。
# 如果直接下载二进制文件，请固定一个发布版本并验证其校验和。
CLOUDFLARED_VERSION="<pinned-version>"
curl -LO "https://github.com/cloudflare/cloudflared/releases/download/${CLOUDFLARED_VERSION}/cloudflared-linux-arm64"
# 在安装前验证 Cloudflare 发布说明中的校验和/签名。
sudo mv cloudflared-linux-arm64 /usr/local/bin/cloudflared
sudo chmod +x /usr/local/bin/cloudflared

# 创建 cloudflared 配置
sudo mkdir -p /etc/cloudflared
sudo tee /etc/cloudflared/config.yml << EOF
proxy-dns: true
proxy-dns-port: 5053
proxy-dns-upstream:
  - https://1.1.1.1/dns-query
  - https://1.0.0.1/dns-query
EOF

# 创建 systemd 服务
sudo cloudflared service install
sudo systemctl start cloudflared
sudo systemctl enable cloudflared

# 现在将 Pi-hole 指向本地 DoH 代理：
# Pi-hole 管理界面 → 设置 → DNS → 自定义上游 DNS
# 设置为：127.0.0.1#5053
# 取消选中所有其他上游解析器
```

## 本地 DNS 记录 (Local DNS Records)

让你的服务可以通过名称访问（例如 `nas.home.lan`、`grafana.home.lan`）。

> **域名说明：** `.home.lan` 在家庭实验室中被广泛使用且实际可用。
> IETF 为本地使用保留的后缀是 `.home.arpa`（RFC 8375）— 遵循标准请使用该后缀。
> 避免将 `.local` 用于 Pi-hole DNS 记录，因为它与 mDNS/Bonjour 冲突。

```
# Pi-hole 管理界面 → 本地 DNS → DNS 记录

  域名                  IP
  nas.home.lan        192.168.30.10
  pi.home.lan         192.168.30.2
  grafana.home.lan    192.168.30.3
  proxmox.home.lan    192.168.30.4

# 从网络中的任何设备：
  ping nas.home.lan        → 192.168.30.10
  http://grafana.home.lan  → 你的 Grafana 仪表盘

# 对于子域名，添加 CNAME 记录：
  Pi-hole 管理界面 → 本地 DNS → CNAME 记录
  域名：portainer.home.lan → 目标：pi.home.lan
```

## 故障排除 (Troubleshooting)

```bash
# Pi-hole 拦截了不应拦截的内容
pihole -q example.com          # 检查域名是否被拦截以及被哪个列表拦截
pihole -w example.com          # 立即加入白名单

# DNS 完全无法解析
pihole status                  # 检查 pihole-FTL 是否正在运行
dig @192.168.3.2 google.com   # 直接对 Pi-hole 测试 DNS

# 重启 Pi-hole DNS
pihole restartdns

# 查看特定设备的查询日志
pihole -t                      # 实时查看所有查询
# 或在 Web 管理界面的查询日志中按客户端筛选

# Pi-hole gravity 更新（刷新黑名单）
pihole -g
```

## 反模式 (Anti-Patterns)

```
# 错误做法：依赖单一 Pi-hole 而没有恢复方案
# 如果 Pi-hole 崩溃或 Pi 断电，DNS 可能停止工作
# 正确做法：在部署期间保留一个文档化的路由器备用方案用于回滚
# 更优做法：运行两个 Pi-hole 实例以实现冗余；严格拦截时避免使用公共备用 DNS

# 错误做法：在未设置静态 IP 的情况下安装 Pi-hole
# 如果 Pi 获取到新的 DHCP IP，所有设备将失去 DNS
# 正确做法：先设置静态 IP，再安装 Pi-hole

# 错误做法：启用 Pi-hole DHCP 但未先禁用路由器的 DHCP
# 同一网络上的两个 DHCP 服务器会分配冲突的 IP
# 正确做法：先禁用路由器 DHCP，再启用 Pi-hole DHCP

# 错误做法：从不更新 gravity（黑名单）
# 新的广告和恶意软件域名不断出现 — 过时的黑名单会漏掉它们
# 正确做法：安排每周更新 gravity：pihole -g（或在设置 → API 中启用）
```

## 最佳实践 (Best Practices)

- 在安装 Pi-hole 之前，为 Pi 分配静态 IP 或 DHCP 保留地址
- 使用 Pi-hole 作为主 DNS；如果需要严格拦截，为冗余添加第二个 Pi-hole 而非公共解析器
- 使用 cloudflared 启用 DoH（DNS-over-HTTPS）以加密上游查询
- 将 `home.lan` 设置为本地域名，并为所有服务创建 DNS 记录
- 偶尔查看查询日志 — 被拦截的查询可以让你了解设备在做什么

## 相关技能 (Related Skills)

- homelab-network-setup
- homelab-vlan-segmentation
- homelab-wireguard-vpn
