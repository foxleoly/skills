---
name: openwrt-openclash
description: Use when the user wants to operate or troubleshoot OpenWrt/ImmortalWrt routers running OpenClash, Clash Meta, Mihomo, fake-ip DNS, DNS hijacking, split routing, rule providers, proxy groups, or subscription-driven nodes.
---

# OpenWrt OpenClash

Use this skill for OpenWrt/ImmortalWrt routers where the user wants OpenClash checked, configured, optimized, or verified.

## First Use

If the conversation does not already provide enough router connection details, ask for:

- OpenWrt router IP address
- SSH username

If a password or SSH key is also needed and not already available, ask for it separately. Do not invent credentials.

Before making changes, SSH into the router and verify OpenClash is installed:

```sh
opkg list-installed | grep -E '(^luci-app-openclash|^openclash|^clash|^mihomo)'
[ -x /etc/init.d/openclash ] && /etc/init.d/openclash enabled; echo "openclash_enabled_exit=$?"
uci show openclash.config 2>/dev/null | grep -E "enable|config_path|proxy_mode|en_mode|dns|ipv6|redirect|router_self_proxy|quic"
pgrep -af 'openclash|/etc/openclash/(clash|mihomo)'
```

If OpenClash is not installed, report that clearly and stop before editing.

## Safety

- Back up `/etc/config/openclash` before any UCI edits.
- Back up the source YAML from `openclash.config.config_path` and the runtime YAML passed to the Clash/Mihomo process with `-f`; they may be different files.
- Never print subscription URLs, proxy provider URLs, UUIDs, passwords, private keys, external-controller secrets, proxy authentication strings, or full node definitions.
- Prefer OpenClash init scripts and UCI for service-level settings.
- Do not use Passwall commands or assumptions on an OpenClash router.
- Do not restart networking unless the user explicitly asks.
- Avoid changing MosDNS internals unless the task specifically targets MosDNS. OpenClash can use MosDNS as a backend, but the loop risk must be understood first.

## Recommended DNS Architecture

For a side-gateway router, make the OpenWrt/OpenClash router the only client-facing DNS endpoint. LAN clients should receive only the router IP as DNS; do not hand out backend DNS servers directly.

Use OpenClash as the DNS and split-routing decision point:

- dnsmasq should forward client DNS to the OpenClash DNS listener, commonly `127.0.0.1#7874`, with dnsmasq cache disabled.
- Domestic DNS backend: a trusted domestic resolver or LAN resolver dedicated to China DNS.
- Overseas/proxy DNS backend: an overseas resolver reached through Clash/Mihomo policy when possible.
- OpenClash DNS hijacking should be enabled so client `UDP/TCP 53` is redirected into the same chain.
- `respect-rules: true` should be enabled when supported, so DNS lookup path follows routing policy.

Avoid these leak-prone patterns:

```text
client -> backend DNS directly
client -> UDP/TCP 53 DIRECT
fake-ip range -> lancidr/private rule-provider -> DIRECT
router MosDNS -> LAN DNS backend -> router DNS -> router MosDNS
```

The fake-IP range, often `198.18.0.0/15` or `198.18.0.1/16`, is not a real LAN range. Do not let `lancidr`, `private`, or similar rule providers route it `DIRECT`; this can turn overseas domains into direct connections after DNS returns fake IPs.

## Current-State Audit

Find both source and runtime config paths:

```sh
SRC="$(uci -q get openclash.config.config_path)"
RUN="$(pgrep -af '/etc/openclash/(clash|mihomo)' | sed -n 's/.* -f \([^ ]*\).*/\1/p' | head -1)"
[ -n "$RUN" ] || RUN="/etc/openclash/$(basename "$SRC")"
echo "source=$SRC"
echo "runtime=$RUN"
```

Read service and DNS state:

```sh
uci show openclash.config 2>/dev/null | grep -E "enable|config_path|proxy_mode|en_mode|dns|ipv6|redirect|router_self_proxy|quic|dnsmasq"
uci show dhcp.@dnsmasq[0] 2>/dev/null | grep -E "server|noresolv|cachesize|dhcp_option"
pgrep -af 'openclash|/etc/openclash/(clash|mihomo)' | head -80
ss -lntup 2>/dev/null | grep -E '(:53|:7874|:7890|:7891|:7892|:7893|:7895|:9090)' || netstat -lntup 2>/dev/null | grep -E '(:53|:7874|:7890|:7891|:7892|:7893|:7895|:9090)'
```

Inspect the DNS block without printing proxy providers or node definitions:

```sh
for f in "$SRC" "$RUN"; do
  [ -f "$f" ] || continue
  echo "### $f"
  sed -n '/^dns:/,/^\(proxy-providers\|proxies\|proxy-groups\|rules\):/p' "$f" | sed '$d'
done
```

Check for common bypass rules:

```sh
for f in "$SRC" "$RUN"; do
  [ -f "$f" ] || continue
  echo "### risky rules in $f"
  grep -nE 'DST-PORT,53,DIRECT|RULE-SET,.*(lan|private).*DIRECT|198\.18\.0\.0/15.*DIRECT|198\.18\.0\.1/16.*DIRECT' "$f" || true
done
grep -RInE '198\.18\.0\.0/15|198\.18\.0\.1/16' /etc/openclash/rule_provider /etc/openclash/*rule* 2>/dev/null || true
```

## Applying the Preferred Shape

Set these variables from the user's topology before editing:

```sh
DOMESTIC_DNS_IP="${DOMESTIC_DNS_IP:?set domestic DNS backend IP first}"
OVERSEAS_DNS_IP="${OVERSEAS_DNS_IP:?set overseas DNS backend IP first}"
```

Back up all relevant files:

```sh
TS="$(date +%Y%m%d%H%M%S)"
SRC="$(uci -q get openclash.config.config_path)"
RUN="$(pgrep -af '/etc/openclash/(clash|mihomo)' | sed -n 's/.* -f \([^ ]*\).*/\1/p' | head -1)"
[ -n "$RUN" ] || RUN="/etc/openclash/$(basename "$SRC")"
cp /etc/config/openclash "/etc/config/openclash.bak.$TS"
[ -f "$SRC" ] && cp "$SRC" "$SRC.bak.$TS"
[ -f "$RUN" ] && [ "$RUN" != "$SRC" ] && cp "$RUN" "$RUN.bak.$TS"
```

Use this target DNS shape in the active YAML. Preserve the user's actual proxy groups, rules, proxy providers, and subscription data:

```yaml
dns:
  enable: true
  listen: 0.0.0.0:7874
  ipv6: false
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter-mode: blacklist
  fake-ip-filter:
    - "*.lan"
    - "*.local"
    - localhost.ptlogin2.qq.com
  default-nameserver:
    - DOMESTIC_DNS_IP
  nameserver:
    - OVERSEAS_DNS_IP
    - https://dns.google/dns-query
    - https://dns.cloudflare.com/dns-query
  proxy-server-nameserver:
    - OVERSEAS_DNS_IP
    - https://dns.google/dns-query
    - https://dns.cloudflare.com/dns-query
  fallback:
    - OVERSEAS_DNS_IP
    - https://dns.google/dns-query
    - https://dns.cloudflare.com/dns-query
  fallback-filter:
    geoip: true
    geoip-code: CN
  respect-rules: true
  nameserver-policy:
    geosite:cn:
      - DOMESTIC_DNS_IP
    "+.lan":
      - DOMESTIC_DNS_IP
    "+.local":
      - DOMESTIC_DNS_IP
```

Then align OpenClash UCI with DNS hijacking and transparent proxy behavior:

```sh
uci set openclash.config.enable_redirect_dns='1'
uci set openclash.config.redirect_dns='1'
uci set openclash.config.dnsmasq_noresolv='1'
uci set openclash.config.dnsmasq_cachesize='0'
uci set openclash.config.disable_masq_cache='1'
uci set openclash.config.ipv6_enable='0'
uci set openclash.config.ipv6_dns='0'
uci set openclash.config.disable_udp_quic='1'
uci set openclash.config.router_self_proxy='1'
uci commit openclash
/etc/init.d/openclash restart
```

If the source YAML and runtime YAML are different, edit the source first, restart, then verify whether OpenClash regenerated the runtime file. If it did not, apply the same safe DNS-only edit to the runtime file and restart again.

Remove or override rules that directly bypass DNS and fake-IP traffic:

```sh
# Do not keep rules equivalent to these in the active ruleset:
# - DST-PORT,53,DIRECT
# - RULE-SET,lancidr,DIRECT when lancidr includes 198.18.0.0/15
# - IP-CIDR,198.18.0.0/15,DIRECT
```

## Verification

After restart, verify the new process and latest log:

```sh
pgrep -af 'openclash|/etc/openclash/(clash|mihomo)'
logread -e OpenClash | tail -80
tail -120 /tmp/openclash.log 2>/dev/null
```

Confirm dnsmasq sends clients into OpenClash and does not cache:

```sh
grep -R "^server=127\.0\.0\.1#7874" /tmp/etc/dnsmasq* /var/etc/dnsmasq* 2>/dev/null
grep -R "^cache-size=0" /tmp/etc/dnsmasq* /var/etc/dnsmasq* 2>/dev/null
```

Run DNS leak checks with topology-specific backends:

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

Expected DNS results:

- Router DNS returns normal domestic answers for domestic domains.
- Router DNS returns fake IPs for overseas domains when fake-IP mode is active.
- Router DNS should not show a domestic backend fingerprint for overseas resolver identity tests.
- A domestic backend may show domestic or polluted overseas answers; that is acceptable only if clients cannot query it directly.
- An overseas backend should show overseas resolver behavior; it still should not be handed directly to clients unless the user intentionally accepts that path.

Run egress checks:

```sh
echo "=== router traffic ==="
for url in http://myip.ipip.net http://members.3322.org/dyndns/getip https://api.ipify.org https://ifconfig.me/ip https://icanhazip.com; do
  echo -n "$url -> "
  curl -4 -m 15 -s "$url"
  echo
done

echo "=== IPv6 direct leak check ==="
curl -6 -m 8 -s https://api64.ipify.org || echo "no IPv6 egress or blocked"
```

Expected egress results:

- Domestic sites should use the intended direct or domestic path.
- Overseas sites should use the proxy path.
- IPv6 should fail or use the intended proxy path if IPv6 has been deliberately enabled.
- Old log lines from before the restart are not evidence of a current leak; compare timestamps and retest after the latest restart.

## Proxy Groups and Subscriptions

When subscription updates fail or nodes disappear:

- Check OpenClash update logs first, but redact URLs and tokens in any user-facing output.
- Confirm whether the active profile is subscription-generated or manually edited.
- Keep proxy provider URLs and node secrets out of transcripts.
- Regional groups should select by provider, node name, and policy behavior without duplicating node definitions.
- Use health-check or url-test groups for auto-switching, and use fallback groups when stability matters more than latency.

Good default health check target:

```text
https://www.gstatic.com/generate_204
```

For country or region groups, keep the matching patterns readable and auditable. Do not assume one language or naming convention for node names; inspect the user's actual node remarks and provider names first.
