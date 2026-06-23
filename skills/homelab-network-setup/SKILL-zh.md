---
name: homelab-network-setup
description: 关于网关（gateway）、交换机（switch）、接入点（access point）、IP 范围、DHCP（Dynamic Host Configuration Protocol，动态主机配置协议）保留、DNS（Domain Name System，域名系统）、布线及常见新手错误的实用家庭与家庭实验室网络规划指南。
metadata:
  origin: community
translated_from: SKILL.md
translated_at: 2026-06-22
---

# 家庭实验室网络设置 (Homelab Network Setup)

使用此技能来设计一个无需全面重建即可持续扩展的家庭或小型实验室网络。

## 何时使用 (When to Use)

- 规划新家庭网络，或重新设计仅使用运营商路由器（ISP router）的方案。
- 选择网关（gateway）、交换机（switch）和接入点（access point）的角色。
- 设计 IP 范围、DHCP 作用域、静态保留和 DNS。
- 为未来的 VLAN、Pi-hole、NAS、实验室服务器或 VPN 接入做准备。
- 排查存在双重 NAT（Double NAT）、Wi-Fi 不稳定或服务器地址频繁变动的新网络。

## 工作原理 (How It Works)

首先，将设备角色分离：

```text
Internet
  |
Modem or ONT
  |
Gateway or router      NAT, firewall, DHCP, DNS, inter-VLAN routing
  |
Managed switch         wired clients, AP uplinks, optional VLAN trunks
  |
Access points          Wi-Fi only; ideally wired backhaul
Servers and NAS        stable addresses, DNS names, monitoring
Clients and IoT        DHCP pools, isolated later if VLANs are available
```

选择符合运营商环境的网关，而非仅看功能清单：

| 选项 | 最佳适用场景 | 备注 |
| --- | --- | --- |
| ISP router（运营商路由器） | 仅需基础上网 | 控制能力有限，VLAN 支持通常较差 |
| UniFi gateway（UniFi 网关） | 受管理的家庭网络 | 界面良好，存在生态锁定 |
| OPNsense 或 pfSense | 灵活的实验室网络 | 强大的 VLAN、防火墙、VPN 和 DNS 控制能力 |
| MikroTik | 高级网络用户 | 功能强大，但容易配置错误 |
| Linux router（Linux 路由器） | 折腾型玩家 | 作为主网关前务必记录回滚方案 |

## IP 规划 (IP Plan)

如果有 VPN 使用计划，尽量避免最常见的默认网段 `192.168.1.0/24`。
该网段经常与酒店、办公室和运营商路由器发生冲突。

```text
小型实验室规划示例：

192.168.10.0/24  可信客户端
192.168.20.0/24  IoT 与媒体设备
192.168.30.0/24  服务器与 NAS
192.168.40.0/24  访客 Wi-Fi
192.168.99.0/24  网络管理

网关惯例：.1
基础设施保留：.2 至 .49
动态 DHCP 池：.50 至 .240
预留空间：.241 至 .254
```

使用 `home.arpa` 作为本地域名。该域名专为家庭网络保留，可避免采用 `home.lan` 等临时域名带来的泄漏或冲突问题。

```text
nas.home.arpa
pihole.home.arpa
gateway.home.arpa
switch-01.home.arpa
```

## DHCP 与 DNS

- 对任何需要通过 SSH 连接、添加书签、监控或作为服务暴露的设备，使用 DHCP 保留（DHCP reservation）。
- 在有意部署本地解析器之前，将网关作为 DNS 分发给客户端。
- 如果使用 Pi-hole 或其他 DNS 过滤器，先为其分配一个保留地址，然后将 DHCP DNS 选项指向该地址。
- 每个子网保持一个较小的静态/保留范围，以便替换设备不会与动态租约冲突。

## 布线与 Wi-Fi

- 在可以布设网线的情况下，优先使用有线接入点回程（wired AP backhaul），而非无线 Mesh。
- 预算允许时，为接入点和摄像头使用 PoE（Power over Ethernet，以太网供电）交换机。
- 在每根网线的两端做好标签，并维护简单的端口映射表。
- 如果所在地区停电频繁，请将网关、交换机、DNS 服务器和 NAS 接入 UPS（Uninterruptible Power Supply，不间断电源）。

## 示例 (Examples)

### 新手升级方案 (Beginner Upgrade)

目标：保留运营商路由器，同时稳定小型实验室环境。

1. 为 NAS、树莓派（Pi）和任何 SSH 主机设置 DHCP 保留。
2. 将本地域名迁移至 `home.arpa`。
3. 在二级路由器或接入点上禁用重复的 DHCP 服务器。
4. 将主接入点改为有线连接，而非依赖无线回程。

### 预留 VLAN 的方案 (VLAN-Ready Plan)

目标：为未来的网络分段做好准备，但暂不立即启用。

1. 为可信客户端、IoT、服务器、访客和管理网络选择不重叠的 /24 网段。
2. 在每个子网中保留 .1 给网关，.2 至 .49 给基础设施设备。
3. 购买支持 VLAN 和 VLAN 间防火墙规则的网关和交换机。
4. 记录每个 SSID 和交换机端口最终将映射到哪个网络。

## 反模式 (Anti-Patterns)

- 无理由或无文档的双重 NAT（Double NAT）。
- 有 VPN 接入计划时仍使用 `192.168.1.0/24`。
- 对 NAS、Pi-hole、Home Assistant 或其他服务主机使用动态地址。
- 将消费级路由器改作接入点使用，却未关闭其 DHCP 服务器。
- 扁平网络（flat network）将摄像头、智能插头、笔记本电脑和服务器全部置于同一信任边界内。

## 参见 (See Also)

- Skill: `network-interface-health`
- Skill: `network-config-validation`
