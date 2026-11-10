# Laptop LCD panel → HDMI monitor

**Goal pillar:** Money savers  
**Status:** skeleton. Panel part number is UNKNOWN.  
**Triage:** [e-waste-triage](e-waste-triage.md) #2

## One-line purpose

A $20–40 console screen for headless boxes (midgard, a Pi, the [lab laptop](../pentest-owned-gear/laptop-attack-box-and-target.md)) instead of buying a monitor.

## Owned-gear constraint

Your own panel.

## Breakdowns

### Prerequisites
- An intact laptop panel (a cracked one is useless here)
- The part number from the label on the panel's back

### Steps
1. Shut down, unplug the charger, and disconnect or remove the battery. Follow the model's service manual. A live connector can short and kill the panel.
2. Remove the panel. Read the part number off its back label.
3. Look up its connector type (LVDS or eDP) and resolution.
4. Buy a controller board listed for that exact part number.
5. Connect the panel cable, then the 12V power adapter, then HDMI.

### Failure modes
- **Wrong board.** LVDS and eDP aren't interchangeable. The part number decides.
- **Fragile ribbon cable.** Tape it down; it tears easily.
- **Bare electronics.** Mount it in a frame or case so nothing shorts.

## Dynamic build list

| Step | Status | Notes | Last verified |
|------|--------|-------|---------------|
| Read panel part number | todo |  |  |
| Match + buy board | todo |  |  |
| Assemble + mount | todo |  |  |

## Personal notes / photos
