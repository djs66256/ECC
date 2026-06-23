---
name: network-bgp-diagnostics
description: 仅诊断的 BGP 故障排查模式，涵盖邻居状态、路由交换、前缀策略、AS 路径检查和安全证据收集。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: community
---

# 网络 BGP 诊断

当 BGP 会话 down 掉、震荡、已建立但缺少路由，或通告了意外前缀时，使用此技能。默认工作流为只读证据收集；策略和重置操作应放在经审核的变更窗口中进行。

## 何时使用

- BGP 邻居卡在 Idle、Connect、Active、OpenSent 或 OpenConfirm 状态。
- 会话已 Established 但预期前缀缺失。
- route-map、prefix-list、max-prefix 限制或 AS 路径策略可能正在过滤路由。
- 你需要 BGP 变更前后的证据。
- 你正在审查解析 BGP summary 输出的自动化脚本。

## 只读筛选流程

1. 确认具体的邻居、地址族、VRF 以及本地/远程 ASN。
2. 捕获摘要状态和上次重置原因。
3. 验证对等体源地址的可达性。
4. 在假设传输故障前检查路由策略引用。
5. 在平台支持的命令中对比已通告、已接收和已安装的路由。

```text
show bgp summary
show bgp neighbors <peer>
show ip route <peer>
show tcp brief | include <peer>|:179
show logging | include BGP|<peer>
show running-config | section router bgp
show ip prefix-list
show route-map
```

当设备使用 VRF、IPv6、VPNv4 或 EVPN 时，使用平台特定的地址族命令。不要假设为全局 IPv4 单播。

## 状态说明

| 状态 | 首选检查 |
| --- | --- |
| Established（有前缀计数） | 路由交换正常；检查策略和表选择 |
| Established（零前缀） | 检查入站策略、max-prefix、已通告路由和 AFI/SAFI |
| Active | TCP 会话未完成；检查路由、源地址、ACL 和对等体可达性 |
| Connect | TCP 连接正在进行中；检查路径和远程监听器 |
| OpenSent/OpenConfirm | TCP 正常；检查 ASN、认证、计时器、能力和日志 |
| Idle | 邻居可能被禁用、配置缺失、被策略阻止或处于退避计时器状态 |

## 传输检查

```text
ping <peer> source <local-source>
traceroute <peer> source <local-source>
show ip route <peer>
show bgp neighbors <peer> | include BGP state|Last reset|Local host|Foreign host
```

如果对等体源地址来自 Loopback，确认双向路由都能到达 Loopback 地址，且邻居配置使用了预期的更新源。

避免通过禁用 ACL 或防火墙策略作为诊断捷径。首先读取命中计数、日志和路径状态。

## 路由策略检查

```text
show bgp neighbors <peer> advertised-routes
show bgp neighbors <peer> routes
show ip prefix-list <name>
show route-map <name>
show bgp <prefix>
```

某些平台需要额外配置才能使 `received-routes` 可用。在事件排查期间不要添加该配置，除非操作员批准该变更。

## AS 路径与前缀审查

```text
show bgp regexp _65001_
show bgp regexp ^65001$
show bgp <prefix>
show bgp neighbors <peer> advertised-routes | include Network|Path|<prefix>
```

谨慎使用 AS 路径正则表达式。`_65001_` 将 AS 65001 作为令牌匹配。纯 `65001` 可能匹配更长的 ASN 或不相关的文本。

## 解析器模式

```python
import re
from typing import Any

BGP_SUMMARY_RE = re.compile(
    r"^(?P<neighbor>\d{1,3}(?:\.\d{1,3}){3})\s+"
    r"(?P<version>\d+)\s+"
    r"(?P<remote_as>\d+)\s+"
    r"(?P<msg_rcvd>\d+)\s+"
    r"(?P<msg_sent>\d+)\s+"
    r"(?P<table_version>\d+)\s+"
    r"(?P<input_queue>\d+)\s+"
    r"(?P<output_queue>\d+)\s+"
    r"(?P<uptime>\S+)\s+"
    r"(?P<state_or_prefixes>\S+)$",
    re.M,
)

def parse_bgp_summary(raw: str) -> list[dict[str, Any]]:
    rows = []
    for match in BGP_SUMMARY_RE.finditer(raw):
        state_or_prefixes = match.group("state_or_prefixes")
        if state_or_prefixes.isdigit():
            state = "Established"
            prefixes_received = int(state_or_prefixes)
        else:
            state = state_or_prefixes
            prefixes_received = None
        rows.append({
            "neighbor": match.group("neighbor"),
            "remote_as": int(match.group("remote_as")),
            "state": state,
            "prefixes_received": prefixes_received,
            "uptime": match.group("uptime"),
        })
    return rows
```

在可用时优先使用结构化解析器输出，但将原始输出与事件记录一同保存，因为 BGP 摘要格式因平台和地址族而异。

## 仅限变更窗口

以下操作会影响路由，不应作为自动诊断建议执行：

- 清除 BGP 会话。
- 更改邻居认证、计时器、更新源、route-map 或 prefix-list。
- 启用额外的 received-route 存储。
- 放宽防火墙、ACL 或控制平面策略。

如果重置已获批准，优先选择平台支持的最小干扰软重置或路由刷新选项，并准确记录为何安全。

## 反模式

- 假设 `Active` 总意味着对端 down 掉。
- 忽略 VRF、地址族或更新源差异。
- 使用未加令牌边界约束的宽泛 AS 路径正则表达式。
- 在阅读上次重置原因和日志之前对邻居进行硬重置。
- 将缺失的 `received-routes` 输出视作没有路由到达的证据。

## 参见

- Skill: `cisco-ios-patterns`
- Skill: `network-config-validation`
- Skill: `network-interface-health`
