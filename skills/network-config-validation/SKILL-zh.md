---
name: network-config-validation
description: 路由器与交换机配置的部署前检查，包括危险命令、重复地址、子网重叠、过时引用、管理平面风险以及 IOS 风格的安全卫生检查。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: community
---

# 网络配置验证 (Network Config Validation)

在变更窗口之前或在自动化运行触及生产设备之前，使用此技能审查网络配置。

## 何时使用 (When to Use)

- 在部署前审查 Cisco IOS 或 IOS-XE 风格的配置片段。
- 审计从脚本或模板生成的配置。
- 查找危险命令、重复 IP 地址或子网重叠。
- 检查 ACL、route-map、prefix-list 或线路策略是否被引用但未定义。
- 为网络自动化构建轻量级预检脚本。

## 工作原理 (How It Works)

将配置验证视为分层证据，而非完整的解析器。正则表达式检查对预检警告很有用，但最终审批仍需网络工程师审查意图、平台语法和回滚步骤。

按以下顺序进行验证：

1. 破坏性命令 (Destructive commands)。
2. 凭据与管理平面暴露 (Credential and management-plane exposure)。
3. 重复地址和重叠子网 (Duplicate addresses and overlapping subnets)。
4. ACL、route-map、prefix-list 和接口的过时引用 (Stale references to ACLs, route-maps, prefix-lists, and interfaces)。
5. 操作卫生检查，如 NTP、时间戳、远程日志记录和横幅 (Operational hygiene such as NTP, timestamps, remote logging, and banners)。

## 危险命令检测 (Dangerous Command Detection)

```python
import re

DANGEROUS_PATTERNS: list[tuple[re.Pattern[str], str]] = [
    (re.compile(r"\breload\b", re.I), "reload causes downtime"),
    (re.compile(r"\berase\s+(startup|nvram|flash)", re.I), "erases persistent storage"),
    (re.compile(r"\bformat\b", re.I), "formats a device filesystem"),
    (re.compile(r"\bno\s+router\s+(bgp|ospf|eigrp)\b", re.I), "removes a routing process"),
    (re.compile(r"\bno\s+interface\s+\S+", re.I), "removes interface configuration"),
    (re.compile(r"\baaa\s+new-model\b", re.I), "changes authentication behavior"),
    (re.compile(r"\bcrypto\s+key\s+(zeroize|generate)\b", re.I), "changes device SSH keys"),
]

def find_dangerous_commands(lines: list[str]) -> list[dict[str, str | int]]:
    findings = []
    for line_number, line in enumerate(lines, start=1):
        stripped = line.strip()
        for pattern, reason in DANGEROUS_PATTERNS:
            if pattern.search(stripped):
                findings.append({
                    "line": line_number,
                    "command": stripped,
                    "reason": reason,
                })
    return findings
```

## 重复 IP 与子网重叠 (Duplicate IPs And Subnet Overlaps)

```python
import ipaddress
import re
from collections import Counter

IP_ADDRESS_RE = re.compile(
    r"^\s*ip address\s+"
    r"(?P<ip>\d{1,3}(?:\.\d{1,3}){3})\s+"
    r"(?P<mask>\d{1,3}(?:\.\d{1,3}){3})\b",
    re.I | re.M,
)

def extract_interfaces(config: str) -> list[dict[str, str]]:
    results = []
    current = None
    for line in config.splitlines():
        if line.startswith("interface "):
            current = line.split(maxsplit=1)[1]
            continue
        match = IP_ADDRESS_RE.match(line)
        if current and match:
            ip = match.group("ip")
            mask = match.group("mask")
            network = ipaddress.ip_interface(f"{ip}/{mask}").network
            results.append({"interface": current, "ip": ip, "network": str(network)})
    return results

def find_duplicate_ips(config: str) -> list[str]:
    ips = [entry["ip"] for entry in extract_interfaces(config)]
    counts = Counter(ips)
    return sorted(ip for ip, count in counts.items() if count > 1)

def find_subnet_overlaps(config: str) -> list[tuple[str, str]]:
    networks = [ipaddress.ip_network(entry["network"]) for entry in extract_interfaces(config)]
    overlaps = []
    for index, left in enumerate(networks):
        for right in networks[index + 1:]:
            if left.overlaps(right):
                overlaps.append((str(left), str(right)))
    return overlaps
```

## 管理平面检查 (Management-Plane Checks)

按段落解析 VTY 块，使 access-class 检查不会跨越无关行。

```python
import re

def iter_blocks(config: str, starts_with: str) -> list[str]:
    blocks = []
    current: list[str] = []
    for line in config.splitlines():
        if line.startswith(starts_with):
            if current:
                blocks.append("\n".join(current))
            current = [line]
            continue
        if current:
            if line and not line.startswith(" "):
                blocks.append("\n".join(current))
                current = []
            else:
                current.append(line)
    if current:
        blocks.append("\n".join(current))
    return blocks

def check_vty_blocks(config: str) -> list[str]:
    issues = []
    for block in iter_blocks(config, "line vty"):
        if re.search(r"transport\s+input\s+.*telnet", block, re.I):
            issues.append("VTY allows Telnet; require SSH only.")
        if not re.search(r"\baccess-class\s+\S+\s+in\b", block, re.I):
            issues.append("VTY block has no inbound access-class source restriction.")
        if not re.search(r"\bexec-timeout\s+\d+\s+\d+\b", block, re.I):
            issues.append("VTY block has no explicit exec-timeout.")
    return issues
```

## 安全卫生检查 (Security Hygiene Checks)

```python
SECURITY_PATTERNS = [
    (re.compile(r"\bsnmp-server community\s+(public|private)\b", re.I),
     "default SNMP community configured"),
    (re.compile(r"\bsnmp-server community\s+\S+", re.I),
     "SNMPv2 community string configured; prefer SNMPv3 authPriv"),
    (re.compile(r"\bip ssh version 1\b", re.I),
     "SSH version 1 enabled"),
    (re.compile(r"\benable password\b", re.I),
     "enable password is present; use enable secret"),
    (re.compile(r"\busername\s+\S+\s+password\b", re.I),
     "local username uses password instead of secret"),
]

BEST_PRACTICE_PATTERNS = [
    (re.compile(r"\bntp server\b", re.I), "NTP server"),
    (re.compile(r"\bservice timestamps\b", re.I), "log timestamps"),
    (re.compile(r"\blogging\s+\S+", re.I), "logging destination or buffer"),
    (re.compile(r"\bsnmp-server group\s+\S+\s+v3\s+priv\b", re.I), "SNMPv3 authPriv group"),
    (re.compile(r"\bbanner\s+(login|motd)\b", re.I), "login banner"),
]

def check_security(config: str) -> list[str]:
    return [message for pattern, message in SECURITY_PATTERNS if pattern.search(config)]

def check_missing_hygiene(config: str) -> list[str]:
    return [
        f"Missing {description}"
        for pattern, description in BEST_PRACTICE_PATTERNS
        if not pattern.search(config)
    ]
```

## 示例 (Examples)

### 变更窗口预检 (Change-Window Preflight)

1. 对即将粘贴的确切片段运行危险命令检查。
2. 对完整候选配置运行重复 IP 和子网重叠检查。
3. 确认每个被引用的 ACL、route-map 和 prefix-list 都存在。
4. 在进行任何管理平面变更前确认回滚命令和带外访问。

### 自动化预检 (Automation Preflight)

在 Netmiko、NAPALM、Ansible 或供应商 API 自动化推送生成的配置之前，使用验证作为阻塞关卡。对危险命令和凭据执行故障安全关闭。对变更范围之外的最佳实践缺口发出警告。

## 反模式 (Anti-Patterns)

- 将正则表达式验证视为设备解析器。
- 在未进行模拟差异比对的情况下应用生成的配置。
- 推荐 SNMPv2 community 字符串作为监控要求。
- 使用可能意外跨越无关段落的正则表达式检查 VTY 块。
- 通过禁用 ACL 而非读取计数器/日志来测试防火墙行为。

## 另请参阅 (See Also)

- Agent：network-config-reviewer (网络配置审查员)
- Agent：network-troubleshooter (网络故障排除员)
- Skill：network-interface-health (网络接口健康检查)
