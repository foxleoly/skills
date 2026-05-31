# OpenWrt Agent Skills

[中文](#中文) | [English](#english)

Reusable Agent Skills for operating and troubleshooting OpenWrt and ImmortalWrt routers.

## 中文

这个仓库收录用于 OpenWrt、ImmortalWrt 和旁路由运维的 Agent Skills。每个 skill 都包含独立的 `SKILL.md` 和双语 `README.md`，可以单独安装。

### Skills

| Skill | 适用场景 |
| --- | --- |
| [`openwrt-passwall`](./openwrt-passwall/) | Passwall、MosDNS、ChinaDNS-NG、OpenVPN、透明代理、DNS 分流、地区节点组和出口验证。 |
| [`openwrt-openclash`](./openwrt-openclash/) | OpenClash、Clash Meta、Mihomo、fake-IP DNS、DNS 劫持、规则绕过、订阅节点和自动切换策略。 |

### 安装

将需要的 skill 目录复制到 Agent Skills 搜索路径，例如：

```text
~/.agents/skills/
```

每个 skill 的 README 会说明具体适用场景，`SKILL.md` 则包含 Agent 执行时使用的完整流程。

## English

This repository contains reusable Agent Skills for operating OpenWrt, ImmortalWrt, and side-gateway routers. Each skill includes its own `SKILL.md` and bilingual `README.md`, so it can be installed independently.

### Skills

| Skill | Use Cases |
| --- | --- |
| [`openwrt-passwall`](./openwrt-passwall/) | Passwall, MosDNS, ChinaDNS-NG, OpenVPN, transparent proxying, split DNS, regional node groups, and egress verification. |
| [`openwrt-openclash`](./openwrt-openclash/) | OpenClash, Clash Meta, Mihomo, fake-IP DNS, DNS hijacking, routing bypass investigation, subscription-driven nodes, and automatic switching policies. |

### Installation

Copy the required skill directory into an Agent Skills search path, for example:

```text
~/.agents/skills/
```

Each skill README describes its intended scenarios. The corresponding `SKILL.md` contains the complete workflow used by the agent.
