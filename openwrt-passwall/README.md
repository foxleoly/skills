# OpenWrt Passwall Skill

[中文](#中文) | [English](#english)

## 中文

这是一个面向 Codex 和兼容 Agent Skills 的 OpenWrt Passwall 运维 skill。它用于通过 SSH 检查、优化和验证运行 Passwall 的 OpenWrt、ImmortalWrt 或旁路由设备。

### 适用场景

当你遇到以下情况时，可以使用这个 skill：

- 初次接入一台 OpenWrt 路由器，确认 Passwall 是否已经安装并正常运行。
- 希望让国内流量直连、海外流量通过代理，并验证实际公网出口 IP。
- 希望让 Passwall 负责 DNS 分流，同时由 MosDNS 负责缓存。
- 排查 DNS 泄漏、DNS 回环、IPv6 绕过代理或客户端直连后端 DNS 的风险。
- 检查透明代理、ChinaDNS-NG、`dns2socks`、MTU、MSS clamping 和 flow offloading 设置。
- 按地区整理代理节点，并配置自动切换或故障转移策略。
- 在启用或关闭 OpenVPN、Passwall 等服务后，确认路由和 DNS 行为符合预期。

### 核心原则

- 先读取当前配置和运行状态，再做小范围修改。
- 修改配置前创建备份。
- 不在输出中暴露订阅链接、UUID、密码、私钥或完整节点密钥。
- 让客户端只使用路由器作为 DNS 入口，不直接下发内部 DNS 后端。
- 避免让 MosDNS 的内部上游指回可能依赖路由器的 LAN DNS 后端，以免形成回环。
- 修改后同时验证国内出口、海外出口、DNS 指纹和 IPv6 行为。

### 使用方式

将整个目录放入 Agent Skills 搜索路径，例如：

```text
~/.agents/skills/openwrt-passwall/
```

首次使用时，Agent 会询问 OpenWrt IP 地址和 SSH 用户名，并检查 Passwall 是否安装。需要密码或 SSH key 时，再单独提供。

主要流程和命令见 [`SKILL.md`](./SKILL.md)。

## English

This is an OpenWrt Passwall operations skill for Codex and other Agent Skills-compatible agents. It is designed for SSH-based inspection, optimization, and verification of OpenWrt, ImmortalWrt, and side-gateway routers running Passwall.

### Use Cases

Use this skill when you need to:

- Connect to an OpenWrt router for the first time and verify that Passwall is installed and running.
- Route domestic traffic directly, send overseas traffic through a proxy, and verify the real public egress IPs.
- Use Passwall for split DNS while keeping DNS caching in MosDNS.
- Investigate DNS leaks, DNS loops, IPv6 bypass, or clients querying internal DNS backends directly.
- Review transparent proxying, ChinaDNS-NG, `dns2socks`, MTU, MSS clamping, and flow offloading settings.
- Organize proxy nodes by region and configure automatic switching or failover behavior.
- Validate routing and DNS behavior after enabling or disabling services such as OpenVPN or Passwall.

### Core Principles

- Read the current configuration and runtime state before making changes.
- Back up configuration files before editing them.
- Never expose subscription URLs, UUIDs, passwords, private keys, or full node secrets in output.
- Make the router the only client-facing DNS endpoint. Do not distribute internal DNS backends directly to clients.
- Avoid pointing MosDNS internal upstreams back to LAN DNS backends that may depend on the router, as this can create loops.
- Verify domestic egress, overseas egress, DNS fingerprints, and IPv6 behavior after changes.

### Installation

Place the complete directory in an Agent Skills search path, for example:

```text
~/.agents/skills/openwrt-passwall/
```

On first use, the agent asks for the OpenWrt IP address and SSH username, then checks whether Passwall is installed. Provide a password or SSH key separately only when required.

See [`SKILL.md`](./SKILL.md) for the workflow and command reference.
