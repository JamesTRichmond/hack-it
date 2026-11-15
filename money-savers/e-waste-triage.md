# E-waste triage

**Goal pillar:** Money savers (hub that routes into the other pillars)  
**Status:** triage done, completion steps live on each project page, builds still todo  
**Source:** esc8pe.reality "old gear" carousel (7 claims), fact-checked Nov 10, 2026

## One-line purpose

Reuse junk you already own for pentest and forensics practice instead of buying gear.

## Verdict on the source

All 7 claims are technically true. The post leaves out the caveats that can brick hardware, start a fire, or expose a camera to the internet. Those caveats are on each project page.

## Triage

| # | Item | Post's claim | Hack IT fit | Page |
|---|------|--------------|-------------|------|
| 4 | Broken laptop | Lid-closed home server / NAS | **High.** Attack box or isolated target, plus disk-imaging practice | [laptop-attack-box-and-target](../pentest-owned-gear/laptop-attack-box-and-target.md) |
| 7 | Old smartphone | Wall panel / camera | **High (rebranded).** Mobile forensics practice | [old-phone-mobile-forensics](../forensics-skills/old-phone-mobile-forensics.md) |
| 1 | Old Wi-Fi router | OpenWrt VPN, ad blocker, access point | **Medium.** Firmware/serial-port practice, then isolated lab router | [openwrt-lab-router](../pentest-owned-gear/openwrt-lab-router.md) |
| 5 | PC power supply | $15 breakout → bench supply | **Medium.** Powers hardware-hacking work, fused | [atx-bench-supply](../pentest-owned-gear/atx-bench-supply.md) |
| 3 | USB webcam | motionEye security cam | **Medium-low.** Home security; lock down the admin page | [motioneye-webcam](../homelab-hardening/motioneye-webcam.md) |
| 2 | Laptop LCD panel | $20–40 board → HDMI monitor | **Low.** Console screen for headless boxes | [laptop-panel-monitor](laptop-panel-monitor.md) |
| 6 | DVD drive | Stepper + rails for plotters | **Skip.** Maker project, out of scope | none |

## Why the post's own uses lose

- Ad blocking: already covered by [Pi-hole + Unbound](../homelab-hardening/pihole-unbound.md).
- Second access point / VPN: UniFi already covers both.
- Lid-closed home server: midgard (Proxmox) already covers it. The laptop is worth more as a box you can break.

## Order of attack

The click-by-click sequence, including Pi-hole, UniFi, and the lab VLAN these builds depend on, is [HOW-TO-FINISH.md](../HOW-TO-FINISH.md). Short version:

1. Laptop (#4), role C (image the disk) before any wipe.
2. Phone (#7).
3. Router (#1) only if the OpenWrt hardware table says yes, and only after the lab VLAN pass test.
4. The rest as parts show up. The DVD drive stays skipped.

## How this hub is finished

Fill the table. That is the only work on this page.

| Item | Do you have it? | Model or part number |
| --- | --- | --- |
| Laptop | | |
| Phone | | |
| Router | | |
| ATX supply | | |
| USB webcam | | |
| Intact laptop panel | | |

## Personal notes / photos

Photos of labels are useful. Crop serial numbers and WAN MACs you do not want published.
