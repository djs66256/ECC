---
name: network-interface-health
description: 诊断路由器、交换机、Linux 主机上的接口错误、丢包、CRC、双工不匹配、翻动(flapping)、速率协商问题和计数器趋势。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 网络接口健康检查

当网络症状可能由物理链路、交换机端口、线缆、收发器、双工设置或拥塞接口引起时，使用此技能。

## 使用时机

- 主机或 VLAN 存在丢包、延迟尖峰或间歇性不可达。
- 交换机或路由器接口显示 CRC、runts、giants、drop、reset 或 flap。
- 在更换硬件之前需要比较链路两端。
- 在变更窗口期间需要接口计数器变更前后的证据。
- 监控报告 `ifInErrors`、`ifOutErrors` 或 `ifOutDiscards` 增长。

## 工作原理

接口计数器是证据，但趋势比绝对值更重要。获取基线，等待测量间隔，再次获取后比较增量。

```text
show interfaces <interface>
show interfaces <interface> status
show logging | include <interface>|changed state|line protocol
```

Linux 主机:

```text
ip -s link show <interface>
ethtool <interface>
ethtool -S <interface>
```

## 计数器参考

| 计数器 | 含义 | 常见原因 |
| --- | --- | --- |
| CRC | 接收帧校验和失败 | 不良线缆、光纤脏污、不良光模块、双工不匹配 |
| input errors | 接收端错误汇总 | 在得出结论前检查子计数器 |
| runts | 小于最小以太网尺寸的帧 | 双工不匹配、冲突域、不良 NIC |
| giants | 超过预期 MTU 的帧 | MTU 不匹配或巨型帧边界问题 |
| input drops | 设备无法接受入站数据包 | 突发流量、超额订阅、CPU 路径、队列压迫 |
| output drops | 发送队列丢弃了数据包 | 拥塞、QoS 策略、上行链路容量不足 |
| resets | 接口硬件复位 | 翻动(flapping)、保活(keepalive)、驱动、光模块、电源 |
| collisions | 以太网冲突计数器 | 半双工或协商不匹配 |

## 诊断流程

### CRC 或输入错误

1. 确认计数器在增长（而非仅历史累积值）。
2. 检查链路两端。接收端错误通常指向到达该端的信号，而非报告错误的端口本身。
3. 更换跳线，或清洁/更换光纤和光模块。
4. 确认两端速度/双工设置一致。
5. 检查同一时间戳前后的翻动事件日志。

### 丢包

1. 区分输入丢包和输出丢包。
2. 将接口速率与容量进行比较。
3. 检查 QoS 策略、队列计数器，以及链路是否为超额订阅的上行链路。
4. 将队列调优视为次要措施。首先证明链路是否拥塞。

### 双工与速度

如果两端均支持，在现代化以太网链路上优先使用自动协商(auto-negotiation)。如果必须固定一侧，则应显式设置两侧并记录原因。绝不可将一侧设为固定速率/双工(fixed speed/duplex)而另一侧设为自动(auto)。

```text
show interfaces <interface> | include duplex|speed
```

## 安全解析器示例

将每个接口块从一个表头切片到下一个表头。不要使用任意字符窗口。大的接口块可能导致计数器缺失或分配到错误的端口。

```python
import re
from typing import Any

HEADER_RE = re.compile(
    r"^(?P<name>\S+) is (?P<status>(?:administratively )?down|up), "
    r"line protocol is (?P<protocol>up|down)",
    re.I | re.M,
)
ERROR_RE = re.compile(r"(?P<input>\d+) input errors, (?P<crc>\d+) CRC", re.I)
DROP_RE = re.compile(r"(?P<output>\d+) output errors", re.I)
DUPLEX_RE = re.compile(r"(?P<duplex>Full|Half|Auto)-duplex,\s+(?P<speed>[^,]+)", re.I)

def parse_show_interfaces(raw: str) -> list[dict[str, Any]]:
    headers = list(HEADER_RE.finditer(raw))
    interfaces = []
    for index, header in enumerate(headers):
        end = headers[index + 1].start() if index + 1 < len(headers) else len(raw)
        block = raw[header.start():end]
        errors = ERROR_RE.search(block)
        drops = DROP_RE.search(block)
        duplex = DUPLEX_RE.search(block)
        interfaces.append({
            "name": header.group("name"),
            "status": header.group("status"),
            "protocol": header.group("protocol"),
            "duplex": duplex.group("duplex") if duplex else "unknown",
            "speed": duplex.group("speed").strip() if duplex else "unknown",
            "input_errors": int(errors.group("input")) if errors else 0,
            "crc_errors": int(errors.group("crc")) if errors else 0,
            "output_errors": int(drops.group("output")) if drops else 0,
        })
    return interfaces
```

## 示例

### 单个交换机端口的 CRC

1. 获取本地端口的计数器。
2. 获取所连接远程端口的计数器。
3. 在更改路由或防火墙规则之前更换线缆或光模块。
4. 仅在记录基线之后才清除计数器。
5. 间隔一段时间后重新检查。

### 互联网慢但局域网正常

1. 检查 WAN 接口的丢包/错误。
2. 检查 LAN 上行链路的利用率和输出丢包。
3. 如果 WAN 链路干净但吞吐量低，检查网关 CPU。
4. 在归咎上游服务之前，比较有线和无线测试结果。

## 反模式

- 在保存基线之前清除计数器。
- 仅检查链路一侧。
- 在没有时间窗口的情况下将所有历史 CRC 假定为活动问题。
- 一侧使用自动协商(auto-negotiation)，另一侧使用固定速率/双工(fixed speed/duplex)。
- 在确认拥塞之前将输出丢包视为线缆问题。

## 相关信息

- 代理(Agent): `network-troubleshooter`
- 技能(Skill): `network-config-validation`
- 技能(Skill): `homelab-network-setup`
