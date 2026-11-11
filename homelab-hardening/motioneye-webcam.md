# USB webcam → motionEye camera (locked down)

**Goal pillar:** Homelab hardening  
**Status:** skeleton. Webcam model and host placement are UNKNOWN.  
**Triage:** [e-waste-triage](../money-savers/e-waste-triage.md) #3

## One-line purpose

A free motion-alert camera from a spare webcam. The Hack IT angle: practice locking down a service that ships insecure.

## Owned-gear constraint

Point it only at your own property. No port forwarding, no internet exposure.

## The danger the post skips

motionEye's web page ships with an `admin` account and **no password**. An exposed, unlocked camera is a classic home-network hole.

## Breakdowns

### Prerequisites
- USB webcam
- A host: midgard (VM or container with USB passthrough) or a spare Pi/PC
- motionEye (install per the project's own README; the old motionEyeOS image is no longer maintained)

### Steps
1. Install motionEye on the host. Pass the webcam through.
2. Open the web page (default port 8765). **Set the admin password first**, before anything else.
3. Add the camera. Set motion detection and alerts.
4. Put the host on an IoT/camera VLAN. No port forwarding on UniFi.
5. From another network, confirm the page is unreachable.

### Failure modes
- **Blank admin password.** Step 2 isn't optional.
- **Remote viewing via port forward.** Don't. Reach it through your own VPN instead.
- **Storage filling up.** Set recording retention.

## Utilization guide
- Lockdown checklist practice: default credentials → network placement → exposure test. The same checklist applies to every IoT device you own.

## Dynamic build list

| Step | Status | Notes | Last verified |
|------|--------|-------|---------------|
| Pick host | todo |  |  |
| Install + set admin password | todo |  |  |
| VLAN placement | todo |  |  |
| External exposure test | todo |  |  |

## Personal notes / photos
