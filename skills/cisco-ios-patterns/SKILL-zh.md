---
name: cisco-ios-patterns
description: Cisco IOS 和 IOS-XE 审查模式，涵盖 show 命令、配置层级、通配符掩码、ACL 放置、接口规范以及安全的变更窗口验证。
metadata:
  origin: community
translated_from: cisco-ios-patterns/SKILL.md
translated_at: 2026-06-22
---

# Cisco IOS 模式

在审查 Cisco IOS 或 IOS-XE 片段、构建变更窗口检查清单、或解释如何在不使故障恶化的情况下从路由器或交换机收集证据时，使用此 skill。

## 何时使用

- 在计划变更前审查 IOS 或 IOS-XE 配置。
- 选择只读的 `show` 命令进行故障排除。
- 检查 ACL（访问控制列表）通配符掩码和接口方向。
- 解释全局、接口、路由进程和线路配置模式。
- 验证变更已生效于运行配置（running-config）并被有意保存。

## 操作规则

将 IOS 示例视为模式，而非可直接粘贴的生产变更。在对真实设备进行更改之前，确认平台、接口名称、当前配置、回滚路径和带外访问（out-of-band access）。

优先采用以下工作流程：

1. 使用只读命令捕获当前状态。
2. 审查确切的候选配置。
3. 确认管理访问不会被锁死。
4. 在维护窗口内应用最小的变更。
5. 重新读取状态，与基线进行比较，验证通过后才保存。

## 模式参考

```text
Router> enable
Router# show running-config
Router# configure terminal
Router(config)# interface GigabitEthernet0/1
Router(config-if)# description UPLINK-TO-CORE
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# end
Router# show running-config interface GigabitEthernet0/1
```

`running-config`（运行配置）是活跃内存中的配置。`startup-config`（启动配置）是重启后仍保留的配置。不要仅仅因为命令被接受就保存更改；先验证行为，如果变更获得批准，再使用 `copy running-config startup-config`。

## 只读信息收集

```text
show version
show inventory
show processes cpu sorted
show memory statistics
show logging
show running-config | section line vty
show running-config | section interface
show running-config | section router bgp
show ip interface brief
show interfaces
show interfaces status
show vlan brief
show mac address-table
show spanning-tree
show ip route
show ip protocols
show ip access-lists
show route-map
show ip prefix-list
```

收集所需的特定配置段，而不是将完整配置倾倒到工单中——因为配置可能包含机密信息、客户名称或私有拓扑。

## 通配符掩码

IOS ACL（访问控制列表）和许多路由语句使用通配符掩码（wildcard masks），而非子网掩码（subnet masks）。

```text
Subnet mask       Wildcard mask
255.255.255.255   0.0.0.0
255.255.255.252   0.0.0.3
255.255.255.0     0.0.0.255
255.255.0.0       0.0.255.255
```

在部署前审查通配符掩码。子网掩码被意外用作通配符可能导致匹配远超预期的流量。

```text
ip access-list extended WEB-IN
  10 permit tcp 192.0.2.0 0.0.0.255 any eq 443
  999 deny ip any any log
```

每个 ACL 末尾都有一个隐式的拒绝（implicit deny）规则。当运维目标包括观察未匹配流量时，添加一个显式的带日志拒绝规则，并确认日志量是安全的。

## ACL 放置审查

在将 ACL 应用到接口之前，回答以下问题：

- 过滤哪个方向的流量，`in`（入方向）还是 `out`（出方向）？
- 管理流量是否来自已知的跳板机（jump host）或管理子网？
- 是否为所需的路由、DNS、NTP、监控或应用流量配置了显式的允许规则？
- 是否有来自安全测试源的命中计数器（hit counters）可用？
- 是否有回滚命令以及活跃的控制台或带外路径？

不要通过移除防火墙或 ACL 保护来测试可达性。先读取计数器、日志和路由状态。

## 接口规范

```text
interface GigabitEthernet0/1
 description UPLINK-TO-CORE
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport trunk native vlan 999
 no shutdown
```

使用清晰的描述、明确的交换机端口模式（switchport mode）和已文档化的本征 VLAN（native VLAN）。在路由接口上，先确认掩码、对端地址和路由进程，然后才能假设链路状态意味着转发正常。

## 变更窗口验证

使用与实际变更相匹配的前后检查。

```text
show running-config | section interface GigabitEthernet0/1
show interfaces GigabitEthernet0/1
show logging | include GigabitEthernet0/1|changed state|line protocol
show ip route <prefix>
show ip access-lists <name>
```

对于路由变更，还需捕获变更前后的邻居状态和路由表。对于 ACL 变更，应比对来自计划测试源的命中计数器，而不是依赖普通的 ping。

## 反模式

- 在未进行设备特定差异对比的情况下应用生成的配置。
- 在变更后的检查通过之前保存配置。
- 在 IOS 期望通配符掩码的地方使用了子网掩码。
- 将 ACL 应用到错误的接口方向。
- 通过禁用 ACL、路由策略或认证来进行故障排除。
- 在未清理机密信息和拓扑的情况下将完整配置粘贴到公共工具中。

## 参见

- Agent（代理）：`network-config-reviewer`
- Agent（代理）：`network-troubleshooter`
- Skill（技能）：`network-config-validation`
- Skill（技能）：`network-interface-health`
