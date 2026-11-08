# Pi-hole + Unbound

**Goal pillar:** Homelab hardening (also retires a paid filtering-DNS subscription)  
**Status:** guide written — Otter Creek placement is UNKNOWN until the personal notes are filled  
**Applies to:** Pi-hole v6 and Unbound on the same always-on host  
**Method source:** [Pi-hole Unbound guide](https://docs.pi-hole.net/guides/dns/unbound/) and [Pi-hole API](https://docs.pi-hole.net/api/)

## One-line purpose

Network-wide ad and tracker blocking, with DNS answered by a recursive resolver you run yourself.

## Owned-gear constraint

Only on your LAN. Clients use your Pi-hole. Unbound listens on localhost. Do not point anyone else's network at this host, and do not open port 53 to the internet.

## What you are building

Pi-hole is the only DNS address the LAN is given. It sinks blocked names and forwards everything else to Unbound on `127.0.0.1` port `5335`. Unbound walks the DNS tree from the root and validates DNSSEC. No ISP or commercial resolver is a second upstream.

Clients never talk to port 5335. That port is only Pi-hole's private upstream.

## Visualizations

```mermaid
flowchart LR
  clients[LAN clients]
  dhcp[UniFi DHCP]
  pihole[Pi-hole :53]
  unbound[Unbound 127.0.0.1:5335]
  roots[Root and authoritative DNS]

  clients --> dhcp
  dhcp -->|DNS is the Pi-hole LAN address| clients
  clients -->|port 53| pihole
  pihole -->|blocked names| sink[Local sinkhole]
  pihole -->|127.0.0.1#5335| unbound
  unbound --> roots
```

```mermaid
flowchart TD
  q[Query arrives at Pi-hole] --> b{On a blocklist?}
  b -->|yes| s[Answer with the sinkhole address]
  b -->|no| u[Forward to Unbound]
  u --> c{In Unbound cache?}
  c -->|yes| a[Return cached answer]
  c -->|no| r[Recurse from the root and validate DNSSEC]
  r --> a
```

| Piece | Who talks to it | Address you publish | Address you keep private |
| --- | --- | --- | --- |
| Pi-hole | Every LAN client, via DHCP | `<pihole-lan-ip>` port 53 | admin UI, app password |
| Unbound | Only Pi-hole on the same host | none | `127.0.0.1:5335` |
| UniFi DHCP | Hands the DNS address out | gateway | do not also hand out the ISP DNS |

## Where it sits on Otter Creek

| Role | Suggested placement | Address | Status |
| --- | --- | --- | --- |
| Pi-hole + Unbound | An always-on host you own. A VM is fine. Not a laptop that sleeps. | `<pihole-lan-ip>` | UNKNOWN |
| DHCP / gateway | UniFi | `<gateway-ip>` | UNKNOWN |
| Upstream | Same host as Pi-hole | `127.0.0.1:5335` | method, not verified on Otter Creek |

Do not write the real addresses into this file until you have decided the page is safe to publish. Keep them in the personal notes or in a private inventory.

## Breakdowns

### Prerequisites

- Pi-hole v6 installed from the official installer, or ready to install before step 6.
- The host is Debian-family (Raspberry Pi OS, Debian, Ubuntu) so the paths below match the official guide.
- The host can reach a root server on UDP 53 and TCP 53. Stop if a firewall or the ISP intercepts those packets.
- You can SSH to the host.
- UniFi DHCP will be changed in [UniFi baseline](unifi-baseline.md) so this host is the only DNS server.

### Steps

1. On the Pi-hole host, confirm the root servers are reachable. If both commands return an address, continue. If they hang or return nothing, fix outbound DNS before installing Unbound.

```bash
dig +short +time=2 +tries=1 @198.41.0.4 pi-hole.net
dig +short +time=2 +tries=1 +tcp @198.41.0.4 pi-hole.net
```

2. Install Unbound.

```bash
sudo apt update
sudo apt install unbound
```

3. Create `/etc/unbound/unbound.conf.d/pi-hole.conf`. Start from the file in the [official guide](https://docs.pi-hole.net/guides/dns/unbound/) and keep at least these settings:

```text
server:
    interface: 127.0.0.1
    port: 5335
    do-ip4: yes
    do-udp: yes
    do-tcp: yes
    do-ip6: no
    access-control: 127.0.0.0/8 allow
    harden-glue: yes
    harden-dnssec-stripped: yes
    prefetch: yes
    edns-buffer-size: 1232
```

Also keep the `private-address` stanzas from that guide so Unbound does not treat answers for private ranges as public DNS. Set `do-ip6: yes` only if this host has working IPv6.

4. On Debian Bullseye and newer, stop `openresolv` from rewriting Unbound's config or Pi-hole and Unbound will fight over resolvers.

```bash
sudo systemctl disable --now unbound-resolvconf.service
```

Comment out any `unbound_conf=` line in `/etc/resolvconf.conf`. If `/etc/unbound/unbound.conf.d/resolvconf_resolvers.conf` exists, remove it.

5. Restart Unbound and test it directly, before Pi-hole is involved.

```bash
sudo service unbound restart
dig pi-hole.net @127.0.0.1 -p 5335
dig fail01.dnssec.works @127.0.0.1 -p 5335
dig +ad dnssec.works @127.0.0.1 -p 5335
```

Pass criteria:

- `pi-hole.net` returns an address. The first lookup can take a few seconds. A second lookup of a name under the same TLD should be fast.
- `fail01.dnssec.works` is `SERVFAIL` and has no address.
- `dnssec.works` is `NOERROR`, has an address, and the `ad` flag is set.

6. In the Pi-hole admin UI open **Settings → DNS**. Untick every upstream provider. Add one custom IPv4 server and save:

```text
127.0.0.1#5335
```

The `#5335` is required. `127.0.0.1` alone is port 53, which is Pi-hole itself.

7. Prove Pi-hole is using Unbound. From the Pi-hole host:

```bash
dig en.wikipedia.org @127.0.0.1
```

In `/var/log/pihole/pihole.log`, that query should be forwarded to `127.0.0.1#5335`. If the log shows any other upstream, step 6 was not saved or another upstream is still ticked.

8. Hand the Pi-hole **LAN** address (port 53) to clients from UniFi DHCP. Do that in [UniFi baseline](unifi-baseline.md). Do not add the ISP resolver as a secondary DNS server. Clients treat a secondary as a bypass, not a fallback.

### Failure modes

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| Unbound dig hangs | No route to the roots, or DNS is intercepted | Repeat step 1. Do not point Pi-hole at Unbound until this works. |
| `SERVFAIL` on names that should work | Clock skew breaks DNSSEC | Set NTP on the host, then restart Unbound. |
| Pi-hole log shows a public resolver | Another upstream is still enabled | Untick it. Custom server must be the only one. |
| Clients still show ads | They are not using Pi-hole, or the browser uses DoH | Check the client DNS server. Disable secure DNS in the browser if you want Pi-hole to see the query. |
| LAN dies after a reboot | Unbound not up before FTL, or resolvconf rewrote the config | Confirm `unbound` is enabled, and that step 4 stayed done. |
| `so-rcvbuf` warning | Kernel receive buffer is smaller than Unbound asked for | Raise `net.core.rmem_max` as described in the official troubleshooting section. |

## Utilization guide

Day to day you use the Pi-hole query log, not Unbound.

- A blocked name is a local sinkhole answer. It never reached Unbound.
- An allowed name should show upstream `127.0.0.1#5335`. Anything else means the privacy goal is not met.
- Update Gravity on your own schedule. That refreshes lists. It does not touch the Unbound config.
- Pause blocking only for a timed window, and only on your own network, when a site you need is on a list. Add a specific allow when you will need it again.
- Do not add a second upstream "in case Unbound breaks." That second server answers even when Unbound is healthy, so blocklists and privacy both leak.
- Reboot the host rather than only one service when you are unsure. Unbound must be listening before Pi-hole tries to forward.

Agent and API use is in [Pi-hole API](../website-use-cases/pihole-api.md). Reads are safe to automate. List changes are not.

## Dynamic build list

Status values: `todo`, `doing`, `done`, `blocked`. Leave **Last verified** blank until you have done the step on Otter Creek.

| Step | Status | Notes | Last verified |
| --- | --- | --- | --- |
| Choose the always-on host and record it in personal notes | todo | Not a laptop that sleeps | |
| Confirm root DNS reachability from that host | todo | UDP and TCP to a root | |
| Install Unbound | todo | `apt install unbound` | |
| Install `pi-hole.conf` from the official guide | todo | Listen on `127.0.0.1:5335` only | |
| Disable `unbound-resolvconf` on Bullseye+ | todo | Skip only if that unit does not exist | |
| DNSSEC test: fail name SERVFAIL, good name AD | todo | Test Unbound before Pi-hole | |
| Set Pi-hole's only upstream to `127.0.0.1#5335` | todo | Untick every other provider | |
| Confirm the query log forwards only to Unbound | todo | Path `/var/log/pihole/pihole.log` | |
| UniFi DHCP hands out only the Pi-hole LAN address | todo | See the UniFi baseline | |
| One client: ads blocked, normal sites resolve | todo | Also check the browser is not using DoH | |

## Website / agent / plugin / API use cases

See [Pi-hole API](../website-use-cases/pihole-api.md).

## Personal notes / photos

Fill these yourself. Status of every row is UNKNOWN until you do.

| Fact | Your value |
| --- | --- |
| Host name and where it runs | |
| LAN address | |
| Date Unbound tests passed | |
| Date Pi-hole upstream was switched | |

Photos, when you add them: the Pi-hole upstream page showing only `127.0.0.1#5335`, and one query-log line forwarded to that upstream. Crop out public IPs you do not want published, client MACs, and any password. Suggested path: `homelab-hardening/assets/` — do not create that folder until a shot is ready.

## Sources

- [Pi-hole: Unbound](https://docs.pi-hole.net/guides/dns/unbound/)
- [Pi-hole API overview](https://docs.pi-hole.net/api/)
