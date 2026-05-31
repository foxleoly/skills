# OpenWrt OpenClash Skill

[中文](#中文) | [English](#english)

## 中文

这是一个面向 Codex 和兼容 Agent Skills 的 OpenWrt OpenClash 运维 skill。它用于通过 SSH 检查、优化和验证运行 OpenClash、Clash Meta 或 Mihomo 的 OpenWrt、ImmortalWrt 和旁路由设备。

### 适用场景

当你遇到以下情况时，可以使用这个 skill：

- 初次接入一台 OpenWrt 路由器，确认 OpenClash 是否已经安装并正常运行。
- 排查 OpenClash 启动失败、配置切换异常、订阅更新失败或节点消失。
- 检查配置文件路径与实际运行 YAML 是否一致。
- 优化 fake-IP DNS、dnsmasq 转发、DNS 劫持和国内外 DNS 分流。
- 排查海外网站没有走代理、DNS 泄漏、IPv6 绕过或 QUIC 绕过策略。
- 检查 `lancidr`、`private` 等规则集是否错误地将 fake-IP 地址段路由为 `DIRECT`。
- 验证国内流量直连、海外流量代理以及实际公网出口 IP。
- 整理地区节点组，并为 Mihomo 配置 `url-test`、`fallback` 或其他自动切换策略。

### 核心原则

- 同时检查 OpenClash 的源 YAML 和进程实际加载的运行 YAML。
- 修改前备份 UCI 配置、源 YAML 和运行 YAML。
- 不在输出中暴露订阅链接、Proxy Provider URL、认证信息或节点密钥。
- 让 dnsmasq 将客户端 DNS 送入 OpenClash DNS 监听端口，并关闭重复缓存。
- 不允许 fake-IP 地址段被 LAN 或 private 规则直接放行。
- 修改后验证 DNS 返回值、DNS 指纹、国内出口、海外出口和 IPv6 行为。

### 使用方式

将整个目录放入 Agent Skills 搜索路径，例如：

```text
~/.agents/skills/openwrt-openclash/
```

首次使用时，Agent 会询问 OpenWrt IP 地址和 SSH 用户名，并检查 OpenClash 是否安装。需要密码或 SSH key 时，再单独提供。

主要流程和命令见 [`SKILL.md`](./SKILL.md)。

## English

This is an OpenWrt OpenClash operations skill for Codex and other Agent Skills-compatible agents. It is designed for SSH-based inspection, optimization, and verification of OpenWrt, ImmortalWrt, and side-gateway routers running OpenClash, Clash Meta, or Mihomo.

### Use Cases

Use this skill when you need to:

- Connect to an OpenWrt router for the first time and verify that OpenClash is installed and running.
- Investigate startup failures, profile switching problems, subscription update failures, or missing nodes.
- Check whether the configured profile path matches the YAML file loaded by the running process.
- Optimize fake-IP DNS, dnsmasq forwarding, DNS hijacking, and domestic-versus-overseas DNS routing.
- Investigate overseas traffic bypassing the proxy, DNS leaks, IPv6 bypass, or QUIC bypass behavior.
- Check whether `lancidr`, `private`, or similar rule providers incorrectly route the fake-IP range as `DIRECT`.
- Verify direct domestic traffic, proxied overseas traffic, and the actual public egress IPs.
- Organize regional proxy groups and configure Mihomo `url-test`, `fallback`, or other automatic switching policies.

### Core Principles

- Inspect both the OpenClash source YAML and the runtime YAML loaded by the active process.
- Back up UCI configuration, source YAML, and runtime YAML before editing.
- Never expose subscription URLs, proxy provider URLs, authentication data, or node secrets in output.
- Forward client DNS from dnsmasq into the OpenClash DNS listener and avoid duplicate caches.
- Never let LAN or private rules route the fake-IP range directly.
- Verify DNS answers, DNS fingerprints, domestic egress, overseas egress, and IPv6 behavior after changes.

### Installation

Place the complete directory in an Agent Skills search path, for example:

```text
~/.agents/skills/openwrt-openclash/
```

On first use, the agent asks for the OpenWrt IP address and SSH username, then checks whether OpenClash is installed. Provide a password or SSH key separately only when required.

See [`SKILL.md`](./SKILL.md) for the workflow and command reference.
