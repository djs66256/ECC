---
name: homelab-network-readiness
description: 家庭实验室 VLAN 划分、本地 DNS 过滤以及 WireGuard 式远程访问的准备工作检查清单，适用于在更改路由器、防火墙、DHCP 或 VPN 配置之前。
metadata:
  origin: community
translated_from: SKILL.md
translated_at: 2026-06-22
---

# 家庭实验室网络准备就绪 (Homelab Network Readiness)

在更改混合了 VLAN、Pi-hole 或其他本地 DNS 解析器、防火墙规则以及远程 VPN 接入的家庭或小型实验室网络之前，请使用本 skill。

这是一个规划与审查型 skill (planning and review skill)。除非目标平台、当前拓扑、回滚路径、控制台访问以及维护窗口均已明确，否则不要将其变为可直接复制粘贴的路由器、防火墙或 VPN 配置。

## 何时使用 (When to Use)

- 准备将扁平网络划分为可信 (Trusted)、物联网 (IoT)、访客 (Guest)、服务器 (Server) 或管理 (Management) VLAN 时。
- 将 DHCP 客户端迁移到 Pi-hole、AdGuard Home、Unbound 或其他本地 DNS 解析器时。
- 添加 WireGuard、Tailscale、ZeroTier、OpenVPN 或路由器原生 VPN 接入时。
- 审查家庭实验室的变更是否可能导致操作员无法访问网关、交换机、接入点、DNS 服务器或 VPN 服务器时。
- 将非正式的家庭网络构想转化为带有验证依据的分阶段迁移计划时。

## 安全规则 (Safety Rules)

- 首次回答应保持只读：包括清单盘点、风险、分阶段计划、验证和回滚。
- 不要将网关管理面板、DNS 解析器、SSH、NAS 控制台或 VPN 管理界面直接暴露到公网。
- 未确认平台和回滚流程前，不要提供防火墙、NAT、VLAN、DHCP 或 VPN 命令。
- 在更改管理 VLAN、中继端口、防火墙默认策略或 DHCP/DNS 设置之前，需要具备带外 (out-of-band) 或同机房控制台访问能力。
- 在将整个网络指向新的 DNS 解析器或 VPN 路由之前，务必保留一条通往互联网的工作路径。
- 将 IoT、访客、摄像头和实验室服务器网络视为不同的信任区域 (trust zone)，除非操作员明确选择其他方式。

## 必备清单 (Required Inventory)

在提供实施步骤之前，请先收集以下信息：

| 区域 (Area) | 问题 (Questions) |
| --- | --- |
| 互联网边缘 (Internet edge) | 调制解调器或 ONT 是什么？ISP 路由器是桥接模式还是仍处于路由模式？ |
| 网关 (Gateway) | 哪个设备负责路由、防火墙、DHCP 以及 VPN 终止？ |
| 交换 (Switching) | 哪些交换机端口是上行链路、接入端口、中继端口或非管理端口？ |
| Wi-Fi | 哪些 SSID 映射到哪些网络？接入点是有线连接还是 mesh 组网？ |
| 地址规划 (Addressing) | 当前存在哪些子网？哪些地址段与 VPN 站点冲突？ |
| DNS/DHCP | 当前哪个服务负责分配租约和解析器地址？ |
| 管理通道 (Management) | 变更后操作员如何访问网关、交换机和接入点？ |
| 恢复 (Recovery) | 如果 DNS、DHCP、VLAN 或 VPN 路由出现问题，本地可以回滚哪些内容？ |

## VLAN 与信任区域规划 (VLAN And Trust-Zone Plan)

从意图出发，而非厂商语法。

| 区域 (Zone) | 典型内容 (Typical contents) | 默认策略 (Default policy) |
| --- | --- | --- |
| 可信 (Trusted) | 笔记本电脑、手机、管理工作站 | 仅在需要时才能访问共享服务和管理区域 |
| 服务器 (Servers) | NAS、Home Assistant、实验室主机、DNS 解析器 | 接受来自可信客户端的有限入站流量 |
| IoT | 电视、智能插头、摄像头、音箱 | 仅允许互联网访问和明确例外 |
| 访客 (Guest) | 访客设备 | 仅限互联网，无法访问局域网 |
| 管理 (Management) | 网关、交换机、接入点、控制器 | 仅可信管理设备可访问 |
| VPN | 远程客户端 | 与可信客户端相同或更严格的访问权限 |

在推荐 VLAN ID 或子网之前，请确认：

1. 网关支持 VLAN 间路由 (inter-VLAN routing) 和防火墙规则。
2. 交换机支持所需的带标签 (tagged) 和不带标签 (untagged) 端口行为。
3. 接入点能够将 SSID 映射到 VLAN。
4. 操作员知道自己在变更期间连接的是哪个端口。
5. 在中继端口和 SSID 变更后，管理网络仍然可访问。

## DNS 过滤就绪检查 (DNS Filtering Readiness)

Pi-hole 或其他本地解析器应作为依赖引入，而非单点故障。

1. 在用于 DHCP 选项之前，为解析器分配一个保留地址 (reserved address)。
2. 确认它能解析公共 DNS 和本地 `home.arpa` 名称。
3. 保留网关或第二个解析器作为临时备用。
4. 在更改所有 DHCP 作用域之前，先测试一个客户端或一个 VLAN。
5. 记录哪些网络可能绕过过滤及其原因。
6. 检查拦截规则不会破坏强制门户 (captive portal)、企业 VPN、固件更新或医疗/安全设备。

有用的验证依据：

```text
Client gets expected DHCP lease
Client receives expected DNS resolver
Public DNS lookup succeeds
Local home.arpa lookup succeeds
Blocked test domain is blocked only where intended
Gateway and DNS admin interfaces are not reachable from guest or IoT networks
```

## 远程访问就绪检查 (Remote Access Readiness)

对于 WireGuard 式访问，在生成密钥或开放端口之前，先确定 VPN 被允许访问的范围。

| 模式 (Mode) | 使用场景 (Use when) | 风险说明 (Risk notes) |
| --- | --- | --- |
| 分流隧道至单个子网 (Split tunnel to one subnet) | 远程管理 NAS 或实验室主机 | 保持路由列表精简 |
| 分流隧道至可信服务 (Split tunnel to trusted services) | 通过 IP 或 DNS 访问选定应用 | 需要精确的防火墙规则 |
| 全隧道 (Full tunnel) | 不可信网络或出差场景 | 更多带宽和 DNS 责任 |
| 覆盖型 VPN (Overlay VPN) | 更简单的远程访问与身份控制 | 仍需 ACL 审查 |

在操作员确认以下条件之前，不建议进行端口转发：

- VPN 端点已打补丁并积极维护。
- 转发的端口仅指向 VPN 服务，而非管理界面。
- 动态 DNS、公网 IP 行为和 ISP 的 CGNAT 状态已明确。
- 对等密钥可以在不重建整个网络的情况下撤销。
- 日志或连接状态可以验证谁在何时进行了连接。

## 变更顺序 (Change Sequence)

优先采用小范围、可逆的变更：

1. 快照当前拓扑、IP 规划、DHCP 设置、DNS 设置和防火墙规则。
2. 为网关、DNS、控制器、接入点、NAS 和 VPN 端点保留基础设施地址。
3. 在不移动关键设备的情况下创建新区或 VLAN。
4. 移动一个测试客户端，验证 DHCP、DNS、路由、互联网访问和拦截行为。
5. 为必要的流量添加精确的防火墙例外规则。
6. 移动一个低风险设备组。
7. 以最窄的路由和防火墙策略添加 VPN 访问以满足用例。
8. 记录最终状态、已知例外以及回滚命令或 UI 步骤。

## 审查清单 (Review Checklist)

- 每个网络都有其存在的理由和清晰的信任边界。
- 没有管理界面可以从访客网络、IoT 网络或公网访问。
- DNS 故障不会导致操作员无法在本地恢复。
- DHCP 作用域变更已在一个客户端上测试后再广泛部署。
- VPN 客户端仅收到所需的路由和 DNS 设置。
- 各区域之间的防火墙规则默认拒绝，并设有命名的例外规则。
- 操作员仍能访问网关、交换机、接入点、DNS 和 VPN 管理界面。
- 回滚方案使用与所选平台 UI 或 CLI 相同的术语进行记录。

## 反模式 (Anti-Patterns)

- 在尚未明确哪些交换机端口和 SSID 承载哪些 VLAN 之前就划分网络。
- 将管理工作站移出唯一可访问的管理网络。
- 在未测试备用 DNS 之前就将所有 DHCP 作用域指向 Pi-hole。
- 将 NAS、DNS、路由器或虚拟机管理程序的管理界面直接发布到公网。
- 将 VPN 访问等同于完整的可信局域网访问。
- 临时添加允许所有流量的防火墙规则后忘记删除。
- 未核对具体平台语法就复制粘贴其他厂商或固件版本的命令。

## 参见 (See Also)

- Skill: `homelab-network-setup`
- Skill: `network-config-validation`
- Skill: `network-interface-health`
