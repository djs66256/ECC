---
name: homelab-vlan-segmentation
description: 家庭实验室VLAN分段、网络隔离、访问控制以及流量管理。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Homelab VLAN Segmentation（家庭实验室VLAN分段）

如何将家庭网络拆分为隔离的VLAN，使物联网设备、访客和您的主力PC之间无法相互通信。这是家庭网络中最具影响力的安全升级措施。

此处展示的所有防火墙规则都在各网段之间添加隔离——它们不会移除现有的防护措施。请在维护窗口内应用变更，并在每一步之后验证网段间的连通性，然后再继续下一步。

## 何时使用 (When to Use)

- 首次在家庭网络上设置VLAN
- 将物联网设备（智能灯泡、摄像头、电视）与可信设备隔离
- 创建一个无法访问家庭设备的访客Wi-Fi网络
- 向不熟悉VLAN概念的人解释其工作原理
- 配置Trunk端口、Access端口以及SSID到VLAN的映射
- 在pfSense/OPNsense/UniFi上排查VLAN间路由或防火墙规则问题

## 工作原理 (How It Works)

```
没有VLAN —— 扁平网络：
  所有设备都在 192.168.1.0/24 上
  智能电视（潜在恶意软件）→ 可以访问你的NAS、PC，一切设备

使用VLAN：
  VLAN 10 — Trusted（可信）    192.168.10.0/24  （PC、手机、笔记本）
  VLAN 20 — IoT（物联网）      192.168.20.0/24  （智能电视、灯泡、摄像头）
  VLAN 30 — Servers（服务器）  192.168.30.0/24  （NAS、树莓派、虚拟机）
  VLAN 40 — Guest（访客）      192.168.40.0/24  （访客Wi-Fi）
  VLAN 99 — Management（管理） 192.168.99.0/24  （交换机/AP的Web管理界面）

  智能电视 → 被阻止访问 192.168.10.0/24 和 192.168.30.0/24
  访客 → 仅能访问互联网，无法看到任何家庭设备
```

## VLAN设计模板 (VLAN Design Template)

```
VLAN  Name（名称）     Subnet（子网）           Gateway（网关）       Purpose（用途）
10    trusted（可信）     192.168.10.0/24     192.168.10.1    PC、手机、笔记本
20    iot（物联网）       192.168.20.0/24     192.168.20.1    智能家居设备
30    servers（服务器）   192.168.30.0/24     192.168.30.1    NAS、树莓派、自托管服务
40    guest（访客）       192.168.40.0/24     192.168.40.1    访客Wi-Fi
99    management（管理）  192.168.99.0/24     192.168.99.1    网络设备Web管理界面
```

## 示例 (Examples)

**典型家庭实验室，使用UniFi AP和托管交换机（Managed Switch）：**

```
场景：三居室住宅，UniFi Dream Machine + UniFi 8口交换机 + 2个AP

VLAN 10 — Trusted（可信）    192.168.10.0/24   MacBook、iPhone、iPad
VLAN 20 — IoT（物联网）      192.168.20.0/24   Nest恒温器、Philips Hue、Ring门铃、智能电视
VLAN 30 — Servers（服务器）  192.168.30.0/24   Synology NAS（192.168.30.10）、Pi-hole（192.168.30.2）
VLAN 40 — Guest（访客）      192.168.40.0/24   访客Wi-Fi —— 仅互联网

SSID → VLAN映射：
  "Home"      → VLAN 10（WPA2，强密码，仅可信设备）
  "IoT"       → VLAN 20（WPA2，独立密码，打印在路由器上用于设备配置）
  "Guest"     → VLAN 40（WPA2，可随意分享的简单密码）

交换机端口行为：
  端口1  → trunk到路由器（标记VLAN 10,20,30,40,99）
  端口2  → trunk到AP（标记VLAN 10,20,40；AP处理每个SSID的标记）
  端口3  → access VLAN 30（NAS —— 未标记，不需要VLAN感知）
  端口4  → access VLAN 30（Pi-hole —— 未标记）
  端口5–8 → access VLAN 10（有线工作站）

应用的防火墙规则（所有规则增加隔离，不移除现有保护）：
  IoT → Trusted（物联网→可信）：阻止
  IoT → Servers（物联网→服务器）：阻止，但 192.168.30.2:53 除外（允许Pi-hole DNS）
  IoT → Internet（物联网→互联网）：允许
  Guest → Local networks（访客→本地网络）：阻止
  Guest → Internet（访客→互联网）：允许
  Trusted → everywhere（可信→任意位置）：允许
```

## UniFi 配置 (UniFi Configuration)

### 在UniFi Controller中创建网络

```
设置 → 网络 → 创建新网络

对每个VLAN：
  名称：IoT
  用途：Corporate（公司）  （提供DHCP + 路由）
  VLAN ID：20
  网络：192.168.20.0/24
  网关IP：192.168.20.1
  DHCP：启用
  DHCP范围：192.168.20.100 – 192.168.20.254
```

### 将SSID映射到VLAN（UniFi）

```
设置 → WiFi → 创建新WiFi

  名称：IoT-Network
  密码：<独立密码>
  网络：IoT  ← 在此处选择你的VLAN
  # 所有连接到此SSID的设备都将位于VLAN 20

  名称：Guest
  密码：<访客密码>
  网络：Guest
  访客策略：启用  ← 同时隔离访客设备之间的通信
```

### UniFi防火墙规则（流量规则）

```
设置 → 流量与安全 → 流量规则

# 阻止IoT访问可信VLAN
  动作：阻止
  类别：本地网络
  来源：IoT（192.168.20.0/24）
  目标：Trusted（192.168.10.0/24）

# 仅允许IoT访问互联网
  动作：允许
  来源：IoT
  目标：互联网

# 阻止访客访问所有本地网络
  动作：阻止
  来源：Guest
  目标：本地网络
```

## pfSense / OPNsense 配置 (pfSense / OPNsense Configuration)

### 创建VLAN

```
接口 → 分配 → VLAN → 添加

  父接口：em1  （你的LAN网卡）
  VLAN标签：20
  描述：IoT

# 对每个VLAN重复上述操作，然后将每个VLAN分配到一个接口：
接口 → 分配 → 添加
  选择你创建的VLAN → 点击添加
  启用该接口，将IP设置为网关地址（192.168.20.1/24）
```

### 为每个VLAN配置DHCP

```
服务 → DHCP服务器 → 选择你的VLAN接口

  启用DHCP
  范围：192.168.20.100 至 192.168.20.254
  DNS服务器：192.168.30.2  ← 如有Pi-hole，填写其IP
```

### 防火墙规则（pfSense/OPNsense）

```
# 规则按从上到下的顺序处理，首个匹配生效。

# 在IoT接口（VLAN 20）上：
  规则1：允许 IoT → Pi-hole DNS  ← 必须放在RFC1918阻止规则之前
    协议：UDP/TCP
    来源：IoT网络
    目标：192.168.30.2 端口 53
    动作：允许

  规则2：阻止 IoT → RFC1918（所有私有IP范围）
    协议：任意
    来源：IoT网络
    目标：RFC1918（192.168.0.0/16、10.0.0.0/8、172.16.0.0/12）
    动作：阻止

  规则3：允许 IoT → 互联网
    协议：任意
    来源：IoT网络
    目标：任意
    动作：允许

# 在Trusted接口（VLAN 10）上：
  允许所有（可信设备可以访问一切）
    来源：Trusted网络
    目标：任意
    动作：允许

# 针对需要特定本地服务的IoT设备的额外例外规则：
  插入在规则2（RFC1918阻止规则）之前：
    协议：TCP
    来源：IoT网络
    目标：192.168.30.x 端口 8123  ← Home Assistant（家庭自动化平台）
    动作：允许
```

## MikroTik 配置 (MikroTik Configuration)

```
# 步骤1：创建启用VLAN过滤的桥接（Bridge）
/interface bridge
add name=bridge vlan-filtering=yes

# 步骤2：将物理端口添加到桥接
# trunk端口到路由器/上行链路（所有VLAN都标记）
/interface bridge port
add bridge=bridge interface=ether1 frame-types=admit-only-vlan-tagged

# trusted（可信）设备的access端口（未标记的VLAN 10）
/interface bridge port
add bridge=bridge interface=ether2 pvid=10 frame-types=admit-only-untagged-and-priority-tagged

# IoT（物联网）设备的access端口（未标记的VLAN 20）
/interface bridge port
add bridge=bridge interface=ether3 pvid=20 frame-types=admit-only-untagged-and-priority-tagged

# 步骤3：定义哪些VLAN允许在哪些端口上
/interface bridge vlan
add bridge=bridge tagged=ether1 untagged=ether2 vlan-ids=10
add bridge=bridge tagged=ether1 untagged=ether3 vlan-ids=20

# 步骤4：在桥接上创建VLAN接口（网关IP）
/interface vlan
add interface=bridge name=vlan10 vlan-id=10
add interface=bridge name=vlan20 vlan-id=20

# 步骤5：分配网关IP
/ip address
add interface=vlan10 address=192.168.10.1/24
add interface=vlan20 address=192.168.20.1/24

# 步骤6：DHCP地址池和服务器
/ip pool
add name=pool-trusted ranges=192.168.10.100-192.168.10.254
add name=pool-iot ranges=192.168.20.100-192.168.20.254

/ip dhcp-server
add interface=vlan10 address-pool=pool-trusted name=dhcp-trusted
add interface=vlan20 address-pool=pool-iot name=dhcp-iot

/ip dhcp-server network
add address=192.168.10.0/24 gateway=192.168.10.1
add address=192.168.20.0/24 gateway=192.168.20.1

# 步骤7：防火墙 —— 阻止IoT访问Trusted VLAN
/ip firewall filter
add chain=forward src-address=192.168.20.0/24 dst-address=192.168.10.0/24 \
    action=drop comment="Block IoT to Trusted"
```

## 交换机Trunk端口与Access端口 (Switch Trunk vs Access Ports)

```
# Trunk端口：承载多个VLAN（带标记）—— 连接交换机到交换机、交换机到路由器、交换机到AP
# Access端口：承载一个VLAN（不带标记）—— 连接终端设备（PC、摄像头、NAS）

# 连接到路由器的托管交换机端口应为trunk端口：
  允许的VLAN：10、20、30、40、99

# 连接到PC的端口应为access端口：
  VLAN：10（trusted，可信）
  无标记 —— PC不需要知道也无需关心VLAN的存在

# 连接到AP的端口必须为trunk端口：
  AP会将来自每个SSID的流量标记为对应的VLAN ID
  允许的VLAN：10、20、40（取决于AP提供的SSID）
```

## 反模式 (Anti-Patterns)

```
# 错误：创建VLAN却不添加防火墙规则
# 没有防火墙规则的VLAN无法提供安全性 —— VLAN间路由默认是开放的
# 正确：创建VLAN后立即添加显式的阻止规则

# 错误：将Pi-hole放在IoT VLAN中
# IoT设备可以访问它，但可信设备无法访问（除非添加额外规则）
# 正确：将Pi-hole放在Servers VLAN中，并添加规则允许所有VLAN访问端口53

# 错误：Native VLAN（本征VLAN）等于管理VLAN
# 未标记的流量落入管理VLAN会导致VLAN跳跃攻击（VLAN Hopping）
# 正确：使用专用的未使用VLAN作为Native VLAN（例如VLAN 999），保持管理流量带标记

# 错误：IoT SSID和Trusted SSID使用相同的Wi-Fi密码
# 任何人得知密码后都可以将IoT设备连接到错误的网段
```

## 最佳实践 (Best Practices)

- 从4个VLAN开始：Trusted（可信）、IoT（物联网）、Servers（服务器）、Guest（访客）—— 根据需要再增加
- 将Pi-hole放在Servers VLAN（192.168.30.x）中
- 在所有VLAN到Pi-hole IP的DNS（端口53）访问之前添加防火墙规则 —— 这条规则必须放在任何RFC1918阻止规则之前
- 每次规则变更后测试隔离性：从IoT VLAN尝试ping一个可信设备 —— 应该失败
- 使用管理VLAN管理交换机和AP的Web界面，并限制仅Trusted VLAN可访问
- 用表格记录你的VLAN设计（VLAN ID、名称、子网、用途）

## 相关技能 (Related Skills)

- homelab-network-setup（家庭实验室网络设置）
- homelab-pihole-dns（家庭实验室Pi-hole DNS）
- homelab-wireguard-vpn（家庭实验室WireGuard VPN）
