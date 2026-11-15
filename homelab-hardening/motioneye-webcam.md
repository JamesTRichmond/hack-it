# USB webcam → motionEye camera (locked down)

**Goal pillar:** Homelab hardening  
**Status:** instructions written. Webcam model and host are UNKNOWN.  
**Triage:** [e-waste-triage](../money-savers/e-waste-triage.md) #3  
**Finish order:** [HOW-TO-FINISH.md](../HOW-TO-FINISH.md) step 8. Do this after the UniFi camera or IoT VLAN exists.

## One-line purpose

A motion-alert camera from a webcam you already own, and a drill in locking down a service that ships with no admin password.

## Owned-gear constraint

Point it only at your own property. No audio pointed at a room you do not control. No port forward. No cloud account.

## The hole

motionEye's web UI listens on port **8765**. The first login is user `admin` with an **empty password**. An exposed, unlocked camera is a standing hole. Setting that password is step one, before the camera, before motion detection, before any test recording.

Do not install an old motionEyeOS image. That path is not how you install it now. Use the Installation page on the current [motioneye-project/motioneye](https://github.com/motioneye-project/motioneye) repo the day you build. The commands move. The port and the blank admin password have not.

## What you are building

```mermaid
flowchart LR
  cam[USB webcam] --> host[motionEye host]
  host --> vlan[Camera or IoT VLAN]
  vlan --> you[Your phone on that VLAN or via your own VPN]
  inet[Internet] -. no port forward .-> host
```

The host can be a VM or container on midgard with the USB device passed through, or a spare Pi or PC. It does not go on the trusted LAN next to your admin interfaces.

## Breakdowns

### Prerequisites

- A USB webcam that the host sees as `/dev/video0` (`v4l2-ctl --list-devices` or the OS camera list).
- The camera or IoT VLAN from [UniFi baseline](unifi-baseline.md), with no path from that VLAN to the trusted LAN except what you explicitly allow, and no port forward.
- A way to open `http://<host>:8765` from a machine on that same VLAN for setup.

### Steps

1. Install motionEye using the project's current Installation page. Pass the webcam through to the VM or container. Confirm the host sees the device before you open the UI.
2. From a machine on the same VLAN, open port 8765. Log in as `admin` with a blank password. Immediately set an admin password and save. Open a private window and confirm the UI now refuses you until you type it. Do not continue until that second session demands the password.
3. Add the camera. Set a name that is not "camera1". Turn on motion detection only if you want recordings. Set a retention limit (days, or a disk quota) before you leave it running.
4. Put the host on the camera or IoT VLAN. Remove any temporary setup address on the trusted LAN.
5. Confirm UniFi has **no** port forward and **no** "remote access" hole to port 8765.
6. Exposure test: disconnect a phone from Wi-Fi and try the page over cellular. It must not load. That is the pass test. Do not scan your own public IP with a third-party tool to prove a negative.

If you want to watch it while you are away, use the VPN you already run to get back onto the VLAN. Do not publish the port to make the phone app happy.

### Failure modes

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| UI opens with no password after a reboot | Password was not saved, or you are on a fresh container with an empty volume | Repeat step 2. Persist `/etc/motioneye`. |
| Page loads from cellular | A port forward or a cloud relay you turned on | Delete it. Retest. |
| Disk fills overnight | Motion recording with no retention | Cap it, then delete the backlog. |
| No picture | USB device did not pass into the VM | Fix passthrough. The UI can be up while `/dev/video0` is missing. |
| You can reach Pi-hole's admin or the UniFi UI from the camera host | VLAN rule is wrong | Fix the rule in the UniFi page before you trust this host. |

## Utilization guide

Treat this as the checklist you will reuse on every other appliance: default credentials, then network placement, then an exposure test from outside. Once a month, confirm the password still prompts, retention is still capped, and no new port forward exists.

An agent does not need a motionEye plugin for this. The useful read is the UniFi client list ([UniFi Network API](../website-use-cases/unifi-network-api.md)): is this host still on the camera VLAN, and did a port forward appear?

## Dynamic build list

| Step | Status | Notes | Last verified |
| --- | --- | --- | --- |
| Pick the host and confirm `/dev/video0` | todo | | |
| Install from the current motionEye docs | todo | Not motionEyeOS | |
| Set admin password; second session demands it | todo | Before adding the camera | |
| Retention cap set | todo | | |
| Host moved to the camera or IoT VLAN | todo | No trusted-LAN admin path | |
| No port forward to 8765 | todo | | |
| Cellular phone cannot load the page | todo | Pass test | |

## Pass test

A second browser session demands the admin password, and the page does not load from a phone on cellular data.

## Personal notes / photos

| Fact | Your value |
| --- | --- |
| Webcam model | |
| Host and VLAN | |
| Where the admin password is stored (name of the secret, not the value) | |
| Date the cellular test failed closed | |

Do not commit a shot of the live camera view if it shows anything you would not put on a public repo. A shot of the password prompt is enough.

## Sources

- [motioneye-project/motioneye](https://github.com/motioneye-project/motioneye) Installation page, the day you install
- [UniFi baseline](unifi-baseline.md) for the VLAN and the no-port-forward rule
