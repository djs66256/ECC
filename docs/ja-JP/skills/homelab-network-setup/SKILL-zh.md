---
name: homelab-network-setup
description: 家庭实验室网络基础设施配置、设备配置、连接性以及网络分段。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Homelab Network Setup (家庭实验室网络设置)

使用本技能来设计一个无需全面重建即可持续扩展的家庭或小型实验室网络。

## When to Use (何时使用)

- 规划新家庭网络或重新设计仅使用 ISP 路由器的方案。
- 选择网关、交换机和接入点的角色。
- 设计 IP 范围、DHCP 作用域、静态预留和 DNS。
- 为未来的 VLAN、Pi-hole、NAS、实验室服务器或 VPN 访问做准备。
- 排查出现双重 NAT、Wi-Fi 不稳定或服务器地址频繁变化的新网络问题。

## How It Works (工作原理)

首先分离设备角色：

```text
Internet (互联网)
  |
Modem or ONT (调制解调器或光网络终端)
  |
Gateway or router (网关或路由器)     NAT、防火墙、DHCP、DNS、VLAN 间路由
  |
Managed switch (可管理交换机)        有线客户端、AP 上行链路、可选 VLAN 中继
  |
Access points (接入点)               仅 Wi-Fi；理想情况下使用有线回程
Servers and NAS (服务器和 NAS)        固定地址、DNS 名称、监控
Clients and IoT (客户端和 IoT)        DHCP 池、如有 VLAN 可稍后隔离
```

选择适合运营商而非仅看功能清单的网关：

| 选项 | 最佳适用场景 | 备注 |
| --- | --- | --- |
| ISP router (ISP 路由器) | 仅基础互联网 | 控制能力有限，通常 VLAN 支持较差 |
| UniFi gateway | 可管理的家庭网络 | 界面良好，但存在生态系统锁定 |
| OPNsense 或 pfSense | 灵活的家庭实验室 | 强大的 VLAN、防火墙、VPN 和 DNS 控制能力 |
| MikroTik | 高级网络用户 | 功能强大，但容易配置错误 |
| Linux router (Linux 路由器) | 喜欢折腾的用户 | 在用作主网关前请记录回滚方案 |

## IP Plan (IP 规划)

如果计划使用 VPN，请避免最常见的默认网段 `192.168.1.0/24`。该网段经常与酒店、办公室和 ISP 路由器冲突。

```text
小型家庭实验室规划示例：

192.168.10.0/24  受信任客户端
192.168.20.0/24  IoT 和媒体设备
192.168.30.0/24  服务器和 NAS
192.168.40.0/24  访客 Wi-Fi
192.168.99.0/24  网络管理

网关约定：.1
基础设施预留：.2 至 .49
动态 DHCP 池：.50 至 .240
预留空间：.241 至 .254
```

使用 `home.arpa` 作为本地域名。该域名是专门为家庭网络保留的，可避免使用 `home.lan` 等临时域名时的泄漏或冲突问题。

```text
nas.home.arpa
pihole.home.arpa
gateway.home.arpa
switch-01.home.arpa
```

## DHCP And DNS (DHCP 和 DNS)

- 对任何需要通过 SSH 访问、添加书签、监控或作为服务暴露的设备，使用 DHCP 预留。
- 在有意部署本地解析器之前，将网关作为 DNS 下发。
- 如果使用 Pi-hole 或其他 DNS 过滤器，请先为其分配预留地址，然后将 DHCP DNS 选项指向该地址。
- 每个子网保留一个较小的静态或预留范围，以便更换设备时不会与动态租约冲突。

## Cabling And Wi-Fi (布线和 Wi-Fi)

- 在能够铺设以太网的情况下，优先使用有线 AP 回程而非 Mesh 组网。
- 如果预算允许，使用 PoE（Power over Ethernet，以太网供电）交换机为 AP 和摄像头供电。
- 在每根网线的两端做好标签，并维护一份简单的端口映射表。
- 如果停电频繁，将网关、交换机、DNS 服务器和 NAS 接入 UPS（Uninterruptible Power Supply，不间断电源）。

## Examples (示例)

### Beginner Upgrade (初学者升级方案)

目标：保留 ISP 路由器，但稳定小型实验室环境。

1. 为 NAS、树莓派和所有 SSH 主机设置 DHCP 预留。
2. 将本地域名迁移到 `home.arpa`。
3. 在副路由器或 AP 上禁用重复的 DHCP 服务器。
4. 使用有线方式连接主 AP，而非依赖无线回程。

### VLAN-Ready Plan (VLAN 就绪方案)

目标：为未来的网络分段做准备，但不立即启用。

1. 为受信任客户端、IoT、服务器、访客和管理网络选择不重叠的 /24 网段。
2. 在每个子网上将 .1 预留为网关地址，.2 至 .49 预留为基础设施地址。
3. 购买支持 VLAN 和 VLAN 间防火墙规则的网关和交换机。
4. 记录每个 SSID 和交换机端口最终将映射到哪个网络。

## Anti-Patterns (反模式)

- 无正当理由或文档的双重 NAT。
- 计划使用 VPN 时仍使用 `192.168.1.0/24`。
- 为 NAS、Pi-hole、Home Assistant 或其他服务主机使用动态地址。
- 将消费级路由器改作 AP 使用，但其 DHCP 服务器仍处于开启状态。
- 扁平网络架构，让摄像头、智能插座、笔记本电脑和服务器共享相同的信任边界。

## See Also (另请参阅)

- Skill (技能): `network-interface-health`
- Skill (技能): `network-config-validation`
