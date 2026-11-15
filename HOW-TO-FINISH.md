# How to finish each project

Work top to bottom. A later project assumes the earlier pass tests succeeded. Done means the dynamic build list on that page is `done` with a date, the personal-notes table is filled, and the pass test below succeeded on your own gear.

Do not put real addresses, passwords, API keys, or guest Wi-Fi secrets in these files. Models and part numbers are fine. Photos get cropped.

Flipper Zero, Pi Pico BadUSB, and RFID cloning are named in the pentest pillar and do not have pages yet. Do not start them until a page exists that limits the work to devices you own.

## 1. UniFi baseline

Guide: [homelab-hardening/unifi-baseline.md](homelab-hardening/unifi-baseline.md). Already written. This is the network the later lab projects sit on.

Pass test:

- One trusted client shows only the Pi-hole LAN address as its DNS server.
- A guest device cannot open a trusted host.
- UPnP is off, and nothing is port-forwarded to the controller.

## 2. Pi-hole + Unbound

Guide: [homelab-hardening/pihole-unbound.md](homelab-hardening/pihole-unbound.md). Already written. API use stays read-only until you say otherwise: [website-use-cases/pihole-api.md](website-use-cases/pihole-api.md).

Pass test: a query in `/var/log/pihole/pihole.log` is forwarded only to `127.0.0.1#5335`, and the DNSSEC checks in that page passed.

## 3. Broken laptop, role C (image the disk)

Guide: [pentest-owned-gear/laptop-attack-box-and-target.md](pentest-owned-gear/laptop-attack-box-and-target.md). Do this before Kali or any wipe. Imaging does not destroy the disk. Installing over it does.

Pass test: the image hash matches the source-disk hash (raw) or `ewfverify` says the E01 matches, and Autopsy shows at least one account or recent file you can describe.

## 4. Old phone, mobile forensics

Guide: [forensics-skills/old-phone-mobile-forensics.md](forensics-skills/old-phone-mobile-forensics.md).

Pass test: the one-page report names every planted item as found or missing, and the hash manifest still checks.

## 5. Lab VLAN (gate for everything below)

This is a step inside the laptop page and the UniFi page, not a separate project. Create a VLAN with no route to the trusted LAN and no route to the internet. Test it before any vulnerable VM, OpenWrt box, or camera goes on it.

Pass test, from a host on that VLAN: another lab host answers, a trusted host does not, and `1.1.1.1` does not.

## 6. Old router to OpenWrt

Guide: [pentest-owned-gear/openwrt-lab-router.md](pentest-owned-gear/openwrt-lab-router.md). Stop if the model is not on the OpenWrt hardware table. Do not invent a flash command.

Pass test: a device on the OpenWrt LAN can reach another lab device and cannot reach the trusted LAN or the internet. Admin is not reachable from the WAN side.

## 7. Broken laptop, role A or B

Same page as step 3. Only after the image is verified and the lab VLAN pass test succeeded.

Pass test: from the attack side you can reach the lab target and you cannot reach yggdrasil or midgard. One short report: target, port, what you did, how you would fix it. No exploit write-ups in this repo.

## 8. USB webcam to motionEye

Guide: [homelab-hardening/motioneye-webcam.md](homelab-hardening/motioneye-webcam.md). Needs the camera VLAN from the UniFi page.

Pass test: a second browser session demands the admin password, and the page does not load from a phone on cellular data.

## 9. ATX bench supply

Guide: [pentest-owned-gear/atx-bench-supply.md](pentest-owned-gear/atx-bench-supply.md). Build it when you actually need 3.3 / 5 / 12 V. Not before.

Pass test: multimeter reads about 3.3 V, 5 V, and 12 V on the fused outputs, and a known board only gets power through a fuse.

## 10. Laptop panel to HDMI monitor

Guide: [money-savers/laptop-panel-monitor.md](money-savers/laptop-panel-monitor.md). Only with an intact panel and the part number off the panel itself.

Pass test: a known HDMI source shows a stable picture, and the controller board is mounted so it cannot short.

## Already a hub, not a build

[money-savers/e-waste-triage.md](money-savers/e-waste-triage.md) only decides which of the junk projects are worth doing. Finish it by filling the notes on which items you actually have. The DVD-drive plotter stays skipped.
