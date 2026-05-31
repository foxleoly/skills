---
name: openwrt-passwall
description: Use when the user wants to operate or troubleshoot OpenWrt/ImmortalWrt routers running Passwall, MosDNS, ChinaDNS-NG, OpenVPN, transparent proxying, split DNS, or regional proxy node groups.
---

# OpenWrt Passwall

Use this skill for OpenWrt/ImmortalWrt routers where the user wants Passwall checked, configured, optimized, or verified.

## First Use

If the conversation does not already provide enough router connection details, ask for:

- OpenWrt router IP address
- SSH username

If a password or SSH key is also needed and not already available, ask for it separately. Do not invent credentials.

Before making changes, SSH into the router and verify Passwall is installed:

```sh
opkg list-installed | grep -E '(^luci-app-passwall|^passwall|^xray-core|^sing-box|^haproxy)'
[ -x /etc/init.d/passwall ] && /etc/init.d/passwall enabled; echo "passwall_enabled_exit=$?"
uci show passwall.@global[0] 2>/dev/null | grep -E "enabled|tcp_node|udp_node|dns_shunt|dns_mode|chn_list"
```

If Passwall is not installed, report that clearly and stop before editing.

## Safety

- Back up `/etc/config/passwall` before any UCI edits.
- Back up every config package you edit, for example `/etc/config/passwall`, `/etc/config/dhcp`, `/etc/config/mosdns`, `/etc/config/network`, and `/etc/config/firewall`.
- Never print subscription URLs, UUIDs, passwords, private keys, or full node secrets.
- Prefer UCI and Passwall init scripts over manual config rewrites.
- Avoid restarting networking unless the user explicitly asks.
- When changing node groups, do not switch the active outbound unless the user asks or the task requires verification.
- Do not point MosDNS internal upstreams back to LAN DNS backends that may themselves depend on the router; this can create loops or confusing bypass paths.

## Recommended Split-DNS Architecture

For a side-gateway router, make the OpenWrt/Passwall router the only client-facing DNS endpoint. LAN clients should receive only the router IP as DNS; do not hand out backend DNS servers directly.

Use Passwall as the shunting decision point:

- Domestic/direct DNS: a trusted domestic backend, such as a LAN resolver dedicated to China DNS.
- Proxy/trusted DNS: `dns2socks` through the active proxy node, usually `127.0.0.1#15353 -> 1.1.1.1`.
- Client DNS interception: Passwall DNS redirect enabled, so client `UDP/TCP 53` is redirected to Passwall's DNS chain.
- Cache ownership: MosDNS may cache; dnsmasq and Passwall-generated `dnsmasq_default` should not cache.

If LAN DNS backends exist, such as one domestic resolver and one overseas resolver, treat them as backend services, not client-facing DNS. Identify these addresses from the user's topology before editing:

- Allow the Passwall router to query them.
- Prefer blocking other LAN clients from querying them directly.
- Remember that clients on the same `/24` can reach those DNS servers by L2 switching, bypassing the side gateway.

Avoid this loop-prone pattern:

```text
router MosDNS -> LAN DNS backend -> router DNS or router proxy path -> router MosDNS
```

If the router runs MosDNS for local cache, keep MosDNS upstreams independent, such as public DoH/DoT or ISP DNS chosen intentionally. Do not make router MosDNS upstreams point to the same LAN DNS backends that Passwall uses for direct/proxy shunting unless the user explicitly understands and wants that topology.

## Network Optimization Checklist

Use conservative network tuning for a one-arm LAN side gateway:

- Keep LAN bridge MTU at `1500` unless the router itself terminates PPPoE, VPN, or another lower-MTU underlay.
- Keep firewall MSS clamping enabled where forwarding through VPN/tunnel interfaces is possible.
- Disable software/hardware flow offloading when using TPROXY/transparent proxying; offload can bypass policy rules.
- Consider `net.ipv4.tcp_mtu_probing=1` for PMTU black-hole resilience.
- Remove stale interface DNS such as `network.lan.dns` when it would make router-local services fall back to the wrong resolver.
- Keep DHCP disabled on a side gateway unless the user intentionally makes it the DHCP server.

Useful checks:

```sh
uci show network.lan | grep -E "ipaddr|gateway|dns|mtu"
uci show firewall.@defaults[0] | grep -E "flow_offloading|flow_offloading_hw"
uci show dhcp.@dnsmasq[0] | grep -E "server|noresolv|cachesize|ednspacket_max"
cat /proc/sys/net/ipv4/tcp_mtu_probing 2>/dev/null
```

## Common Workflow

1. Read current state:

```sh
uci show passwall.@global[0] 2>/dev/null | grep -E "enabled|tcp_proxy_mode|udp_proxy_mode|tcp_node|udp_node|dns_shunt|dns_mode|remote_dns|direct_dns|chn_list|dns_redirect|localhost_proxy|client_proxy|loglevel"
uci show passwall | grep -E "acl_enable|tcp_node|udp_node|enabled='1'" | head -120
tail -120 /tmp/log/passwall.log 2>/dev/null
pgrep -af 'passwall|xray|sing-box|hysteria|haproxy|dns2socks|chinadns|dnsmasq_default' | head -120
```

2. Check DNS and shunting:

```sh
for d in www.baidu.com myip.ipip.net api.ipify.org www.google.com; do
  echo "-- $d"
  nslookup "$d" 127.0.0.1 2>/dev/null | sed -n '1,12p'
done

nft list tables | grep -i passwall || true
nft list ruleset | grep -E 'passwall_(chn|vps|white|black|gfw)|passwall' | head -120
```

Also check for split-DNS loops and unintended backend DNS references:

```sh
PRIVATE_LAN_RE='(10\.|172\.(1[6-9]|2[0-9]|3[0-1])\.|192\.168\.)'
uci show network dhcp passwall mosdns firewall 2>/dev/null | grep -Ei "dns|server|$PRIVATE_LAN_RE"
grep -E "$PRIVATE_LAN_RE" /var/etc/mosdns.json 2>/dev/null || echo "no private LAN DNS backend in MosDNS generated config"
grep -E '^(china-dns|trust-dns|group-upstream|filter-qtype|no-ipv6|default-tag)' /tmp/etc/passwall/acl/default/chinadns_ng.conf 2>/dev/null
```

3. Test egress IPs:

```sh
echo "=== router/transparent traffic ==="
for url in http://myip.ipip.net http://members.3322.org/dyndns/getip https://api.ipify.org https://ifconfig.me/ip https://icanhazip.com; do
  echo -n "$url -> "
  curl -4 -m 15 -s "$url"
  echo
done

echo "=== forced SOCKS comparison ==="
for url in http://myip.ipip.net http://members.3322.org/dyndns/getip https://api.ipify.org https://ifconfig.me/ip; do
  echo -n "$url -> "
  curl -4 -m 15 -s -x socks5h://127.0.0.1:1081 "$url"
  echo
done
```

Expected split-routing result:

- Domestic sites without explicit SOCKS should show the ISP/CN egress IP.
- Overseas sites without explicit SOCKS should show the proxy egress IP.
- Domestic sites forced through SOCKS should show the proxy egress IP.

4. Check DNS leak risk:

```sh
ROUTER_DNS="${ROUTER_DNS:-127.0.0.1}"
DOMESTIC_DNS="${DOMESTIC_DNS:-}"
OVERSEAS_DNS="${OVERSEAS_DNS:-}"
for s in "$ROUTER_DNS" $DOMESTIC_DNS $OVERSEAS_DNS; do
  [ -n "$s" ] || continue
  echo "### resolver $s"
  nslookup www.baidu.com "$s" 2>&1 | sed -n '1,12p'
  nslookup www.google.com "$s" 2>&1 | sed -n '1,12p'
  nslookup -type=TXT o-o.myaddr.l.google.com "$s" 2>&1 | sed -n '1,16p'
  nslookup whoami.akamai.net "$s" 2>&1 | sed -n '1,16p'
done
```

Interpretation:

- The client-facing router resolver should show overseas/proxy DNS fingerprints for overseas domains.
- A domestic backend may show China DNS fingerprints, but clients should not query it directly for overseas domains.
- An overseas backend may show overseas resolver fingerprints, but still should not be handed out directly to clients unless the user intentionally accepts that path.
- `www.google.com` resolving to suspicious or domestic-polluted addresses through a domestic backend is expected risk, not acceptable for client-facing DNS.
- If IPv6 is enabled, verify it does not expose direct overseas egress unintentionally.

## Applying the Preferred DNS Shape

When asked to configure the router side only, use this shape unless the user says otherwise. Replace `DOMESTIC_DNS_IP` with the user's domestic DNS backend, or leave the existing value if they already have one and asked only for verification.

```sh
DOMESTIC_DNS_IP="${DOMESTIC_DNS_IP:?set domestic DNS backend IP first}"

cp /etc/config/passwall /etc/config/passwall.bak.dns.$(date +%Y%m%d%H%M%S)
cp /etc/config/dhcp /etc/config/dhcp.bak.dns.$(date +%Y%m%d%H%M%S)
cp /etc/config/mosdns /etc/config/mosdns.bak.dns.$(date +%Y%m%d%H%M%S)
cp /etc/config/network /etc/config/network.bak.dns.$(date +%Y%m%d%H%M%S)

uci delete network.lan.dns 2>/dev/null || true
uci set dhcp.@dnsmasq[0].noresolv='1'
uci set dhcp.@dnsmasq[0].cachesize='0'
uci delete dhcp.@dnsmasq[0].min_cache_ttl 2>/dev/null || true
uci delete dhcp.@dnsmasq[0].use_stale_cache 2>/dev/null || true
uci delete dhcp.@dnsmasq[0].server 2>/dev/null || true
uci add_list dhcp.@dnsmasq[0].server='127.0.0.1#5335'

uci set passwall.@global[0].dns_shunt='chinadns-ng'
uci set passwall.@global[0].dns_mode='dns2socks'
uci set passwall.@global[0].remote_dns='1.1.1.1'
uci set passwall.@global[0].direct_dns_mode='udp'
uci set passwall.@global[0].direct_dns="$DOMESTIC_DNS_IP"
uci set passwall.@global[0].dns_redirect='1'
uci set passwall.@global[0].dnsmasq_dns_redirect='1'

uci commit network
uci commit dhcp
uci commit passwall
/etc/init.d/dnsmasq restart
/etc/init.d/passwall restart
```

Adapt IPs to the user's actual topology. Do not change MosDNS upstreams to LAN backends as part of this shape; leave MosDNS internals alone unless the task specifically targets MosDNS.

## Regional Auto-Switch Groups

For routers with mostly Xray nodes, prefer Xray `_balancing` groups over Sing-Box `_urltest` groups unless the existing config is Sing-Box-first.

Recommended defaults:

- `protocol='_balancing'`
- `balancingStrategy='leastPing'`
- `probeUrl='https://www.gstatic.com/generate_204'`
- `probeInterval='3m'`
- `fallback_node` set to one known stable node
- 8-15 curated nodes per region, not every subscribed node

Use node `group` and `remarks` to select regional candidates. Keep secret fields out of output:

```lua
local uci=require('luci.model.uci').cursor()
uci:foreach('passwall','nodes',function(s)
  if s.group == '美国' and s.type == 'Xray' and s.protocol and s.protocol:sub(1,1) ~= '_' then
    print(s['.name'], s.remarks or '', s.protocol or '')
  end
end)
```

When editing groups, back up first:

```sh
cp /etc/config/passwall /etc/config/passwall.bak.optimize.$(date +%Y%m%d%H%M%S)
```

Then set or update a group with UCI/Lua. Example shape:

```lua
local uci=require('luci.model.uci').cursor()
local id='AUTO_US_BALANCING'
local nodes={'nodeA','nodeB','nodeC'}
uci:set('passwall', id, 'nodes')
uci:set('passwall', id, 'remarks', '自动-美国')
uci:set('passwall', id, 'group', '自动切换')
uci:set('passwall', id, 'type', 'Xray')
uci:set('passwall', id, 'protocol', '_balancing')
uci:delete('passwall', id, 'balancing_node')
uci:set_list('passwall', id, 'balancing_node', nodes)
uci:set('passwall', id, 'balancingStrategy', 'leastPing')
uci:set('passwall', id, 'fallback_node', nodes[1])
uci:set('passwall', id, 'useCustomProbeUrl', '1')
uci:set('passwall', id, 'probeUrl', 'https://www.gstatic.com/generate_204')
uci:set('passwall', id, 'probeInterval', '3m')
uci:commit('passwall')
```

Restart and verify:

```sh
rm -rf /tmp/luci-* /tmp/luci-indexcache
/etc/init.d/rpcd restart
/etc/init.d/uhttpd restart
/etc/init.d/passwall restart
sleep 4
curl -I -m 12 -x socks5h://127.0.0.1:1081 https://www.gstatic.com/generate_204
tail -100 /tmp/log/passwall.log
```

## Interpreting Logs

Healthy startup usually includes:

- `Socks节点：[...], 启动 0.0.0.0:1081`
- `TCP节点：[...], 监听端口：1041`
- `DNS域名解析`
- `防火墙规则加载完成`
- `运行完成`

Common non-fatal node issues:

- `429 Too Many Requests`
- `404 Not Found`
- `bad handshake`
- `context deadline exceeded`
- Xray warnings about deprecated VMess/WebSocket features

Treat these as node/subscription quality issues unless Passwall fails to start or firewall/DNS rules are missing.
