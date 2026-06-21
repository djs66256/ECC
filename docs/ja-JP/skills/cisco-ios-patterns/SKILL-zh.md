---
name: cisco-ios-patterns
description: 用于 show 命令、配置层级、通配符掩码、ACL 部署、接口规范以及安全变更窗口验证的 Cisco IOS 和 IOS-XE 审查模式。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Cisco IOS 模式

在审查 Cisco IOS 或 IOS-XE 代码片段、构建变更窗口检查清单，或说明如何从路由器或交换机收集证据而不使事件恶化时，使用此技能。

## 使用时机

- 在计划变更前审查 IOS 或 IOS-XE 配置。
- 选择用于故障排查的只读 `show` 命令。
- 检查 ACL 通配符掩码和接口方向。
- 说明全局、接口、路由进程和线路配置模式。
- 确认变更已在运行配置中执行并被有意识地保存。

## 操作规则

将 IOS 示例视为模式，而非面向生产环境的变更。在实际设备上实施变更前，请确认平台、接口名称、当前配置、回滚路径和带外访问。

本工作流优先采用以下步骤：

1. 使用只读命令捕获当前状态。
2. 审查准确的候选配置。
3. 确认管理访问不会被锁定。
4. 在维护窗口中应用最小变更。
5. 重新读取状态，与基线比对，验证通过后才保存。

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

`running-config` 是活动内存中的配置。`startup-config` 在重载后会保留。
不要仅仅因为命令被接受就保存变更。先验证行为，如果变更获得批准，再使用 `copy running-config startup-config`。

## 只读收集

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

由于配置可能包含机密、客户名称或私有拓扑，请仅收集所需的特定节段，而不是将完整配置转储到工单中。

## 通配符掩码

IOS ACL 及许多路由语句使用通配符掩码（Wildcard Mask），而非子网掩码。

```text
Subnet mask       Wildcard mask
255.255.255.255   0.0.0.0
255.255.255.252   0.0.0.3
255.255.255.0     0.0.0.255
255.255.0.0       0.0.255.255
```

在部署前审查通配符掩码。如果子网掩码被错误地当作通配符掩码使用，可能导致匹配到超出预期的流量。

```text
ip access-list extended WEB-IN
  10 permit tcp 192.0.2.0 0.0.0.255 any eq 443
  999 deny ip any any log
```
