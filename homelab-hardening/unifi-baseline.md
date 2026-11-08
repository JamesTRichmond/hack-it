# UniFi baseline

**Goal pillar:** Homelab hardening  
**Status:** guide written — Otter Creek settings are UNKNOWN until the personal notes are filled  
**Applies to:** a UniFi gateway and Network application you administer  
**Pairs with:** [Pi-hole + Unbound](pihole-unbound.md)

## One-line purpose

Make the gateway hand out your DNS, split untrusted devices off the trusted LAN, and stop the easy holes (UPnP, extra resolvers, open management) before adding more gear.

## Owned-gear constraint

Change only the UniFi site you own. Do not adopt, scan, or "check" hardware on someone else's network. Read-only API use is in [UniFi Network API](../website-use-cases/unifi-network-api.md). Restarts, port power-cycles, and firewall edits are manual until you explicitly decide otherwise.

## What "baseline" means here

This is the smallest set that makes Pi-hole actually cover the house and makes a guest phone or a cheap IoT device unable to wander into trusted machines. It is not a full zero-trust design.

Order matters: identity and exposure first, then DNS, then a guest network, then an IoT network. DNS before segmentation so you can still reach the controller if a VLAN rule is wrong.

## Visualizations

```mermaid
flowchart TB
  inet[ISP]
  gw[UniFi gateway]
  trust[Trusted LAN]
  iot[IoT VLAN]
  guest[Guest Wi-Fi]
  dns[Pi-hole on the trusted LAN]

  inet --> gw
  gw --> trust
  gw --> iot
  gw --> guest
  trust -->|DHCP DNS| dns
  iot -->|DHCP DNS, no path to trusted hosts| dns
  guest -->|DHCP DNS, isolated| dns
```

```mermaid
flowchart LR
  client[Client asks for DNS] --> one{Only Pi-hole configured?}
  one -->|yes| pi[Query can be blocked and logged]
  one -->|no, ISP is also listed| bypass[Client may skip Pi-hole entirely]
```

| Network | Can start connections to trusted LAN? | DNS it is given | Internet |
| --- | --- | --- | --- |
| Trusted | yes | Pi-hole only | yes |
| IoT | no | Pi-hole only | yes, if the device needs it |
| Guest | no, and no other guests | Pi-hole only | yes |

## Where it sits on Otter Creek

| Role | Address | Status |
| --- | --- | --- |
| UniFi console / gateway | `<gateway-ip>` | UNKNOWN |
| Trusted LAN | `<lan-cidr>` | UNKNOWN |
| Pi-hole DNS handed out by DHCP | `<pihole-lan-ip>` | UNKNOWN |
| IoT VLAN id | `<vlan-id>` | UNKNOWN |
| Guest SSID | name only, not the password | UNKNOWN |

## Breakdowns

### Prerequisites

- You can open the Network application locally, on the LAN.
- You have a non-default admin user and a second admin, or a written recovery path, before you tighten remote access.
- Pi-hole is already answering on its LAN address (steps 1–7 of the Pi-hole page). You can point DHCP at it after that.
- You know which SSID your own phones and laptops use, so the IoT or guest change does not kick you off the trusted network.

### Steps

1. **Admin.** Unique admin account. Turn on MFA for cloud/remote access. Remove or disable any default or shared account. Confirm you can still log in locally before closing remote paths.

2. **Do not publish the controller.** Do not port-forward the UniFi UI or SSH. Prefer local management. If you use the official remote access, leave it on the vendor path with MFA. Do not invent a port forward to "reach it from a cafe."

3. **Turn UPnP off.** UPnP lets a device inside the LAN punch an inbound hole. Leave it off unless a specific owned application fails and you replace that one need with a manual, documented port forward.

4. **DHCP DNS is Pi-hole and only Pi-hole.** On the trusted LAN's DHCP settings set the DNS server to the Pi-hole LAN address. Clear any ISP or `1.1.1.1` / `8.8.8.8` secondary. Renew a client lease (toggle Wi-Fi, or `ipconfig /renew`, or forget the network) and confirm the client shows only that DNS server.

5. **Guest Wi-Fi.** Own SSID, client-device isolation on, no access to the trusted LAN, bandwidth limit if you want one. Post the password only where guests can see it. It does not belong in this repo.

6. **IoT VLAN.** A separate network and SSID or switch port profile for devices that do not need to see your laptops, NAS, or management UI. Firewall: IoT may go to the internet and to Pi-hole's DNS port. IoT may not open connections to the trusted LAN. Trusted LAN may open connections to IoT if you still need to reach a device.

   Allow established/related return traffic so answers to your own connections come back. If a camera or speaker breaks, the missing rule is usually "device cannot reach its cloud" or "phone on the trusted LAN cannot reach the device," not DNS.

7. **Management stays on the trusted side.** Do not put the UniFi UI, Pi-hole admin, or hypervisor admin on the guest or IoT network.

8. **New-client habit.** When something joins, name it in the controller the same day. An unnamed client is how a forgotten device stays invisible.

9. **Firmware.** Apply gateway and AP updates on a day you can be on site. Read the release note. Do not auto-update the gateway the night before you need the network.

10. **IDS/IPS is optional.** Turn threat management on only if this gateway's CPU can do it without dropping throughput you care about. It is not a substitute for steps 1–7.

### Failure modes

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| Nothing resolves after the DHCP change | Pi-hole down, or clients still hold the old lease | Fix Pi-hole first. Renew the lease. Keep a local way into the gateway that does not depend on the name `unifi`. |
| Some apps bypass blocking | Browser or phone "Private DNS" / DoH | That path never hits Pi-hole. Turn it off on devices you want covered. |
| IoT device goes silent | VLAN cannot reach its vendor, or mDNS does not cross | Confirm internet from that VLAN. Add a specific allow. Do not open the whole trusted LAN. |
| You lock yourself out of the UI | Management restricted before local login was tested | Use the on-site recovery you set in step 1. This is why remote lockdown is step 2, not step 1. |
| Guest can see a printer or NAS | Isolation or the LAN-block rule is not applied to that SSID | Re-check the guest profile. Do not "fix" it by putting the printer on guest. |

## Utilization guide

Once a week, on the LAN:

- Clients list: anything new, unnamed, or on the wrong network.
- One trusted client: DNS server is only Pi-hole.
- One guest device: cannot open a trusted host.
- UPnP still off. No new port forwards you did not add.

An agent may **read** sites, devices, and clients. It may not restart gear, power-cycle ports, or change firewall rules unless you say yes for that action. Details: [UniFi Network API](../website-use-cases/unifi-network-api.md).

## Dynamic build list

Status values: `todo`, `doing`, `done`, `blocked`.

| Step | Status | Notes | Last verified |
| --- | --- | --- | --- |
| Non-default admin and a tested local login | todo | MFA on remote access | |
| No port forward to the UniFi UI or SSH | todo | | |
| UPnP off | todo | | |
| Trusted DHCP DNS is only the Pi-hole LAN address | todo | Renew a client and confirm | |
| Guest SSID isolated from the LAN and from other guests | todo | Password stays out of git | |
| IoT VLAN cannot initiate to the trusted LAN | todo | DNS to Pi-hole still allowed | |
| Admin UIs are not reachable from guest or IoT | todo | Pi-hole UI, UniFi, hypervisor | |
| Name existing clients you recognize | todo | Unknowns get investigated, not ignored | |
| Firmware checked on a day you are on site | todo | | |

## Website / agent / plugin / API use cases

See [UniFi Network API](../website-use-cases/unifi-network-api.md).

## Personal notes / photos

| Fact | Your value |
| --- | --- |
| Console model and where it lives | |
| Trusted LAN CIDR | |
| Pi-hole address handed out by DHCP | |
| IoT VLAN id | |
| Guest SSID name | |
| Date the client-DNS check passed | |

Photos: the DHCP DNS field showing only Pi-hole, and the firewall rule that blocks IoT → trusted. Crop WAN addresses, GPS, and any QR or password. Do not commit a screenshot of an API key.

## Sources

- [Pi-hole + Unbound](pihole-unbound.md) for the resolver this DHCP setting depends on
- UniFi Network application on your console (Integrations, for the API)
- Community map of the official Integration API versus the legacy controller API: [unifi-best-practices](https://github.com/uchkunrakhimow/unifi-best-practices). Confirm paths against your console. Versions move.
