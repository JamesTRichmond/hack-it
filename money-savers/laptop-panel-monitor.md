# Laptop LCD panel → HDMI monitor

**Goal pillar:** Money savers  
**Status:** instructions written. Panel part number is UNKNOWN.  
**Triage:** [e-waste-triage](e-waste-triage.md) #2  
**Finish order:** [HOW-TO-FINISH.md](../HOW-TO-FINISH.md) step 10. Do this last. It needs a part you buy.

## One-line purpose

Turn an intact laptop panel you already own into a small HDMI screen for a headless box, instead of buying a monitor.

## Owned-gear constraint

Your panel only. A cracked panel is not a candidate. The controller board is the only new purchase, and it has to match this panel's part number, not the laptop's model name.

## What you are building

The panel is a display with no HDMI port of its own. A controller board speaks the panel's native connector (LVDS or eDP) on one side and HDMI on the other. Power is a separate 12 V adapter that comes with the board.

```mermaid
flowchart LR
  src[HDMI source] --> board[Controller board]
  psu[12 V adapter] --> board
  board --> panel[Laptop panel]
```

## Breakdowns

### Prerequisites

- The panel lights and has no cracks. Shine a light through it if you are unsure; a spiderweb crack will still show.
- The laptop's service manual, or a teardown for that exact laptop model, so you do not pry the wrong clips.
- A phone to photograph the sticker before any cable comes off.

### Steps

1. Shut the laptop down. Unplug the charger. Disconnect the internal battery, or remove it if it is external. A live panel connector can short and kill the panel.
2. Remove the bezel and the panel using the service manual. Do not pull the ribbon by the cable. Release the connector latch first.
3. Photograph the sticker on the back of the panel. The part number is the long alphanumeric on the panel (often something like `LP156WH4`), not the laptop's model. Also note the resolution if it is printed.
4. Look that exact part number up with the words `controller board`. The listing must name:
   - that part number, not a "fits most 15.6 inch" claim
   - LVDS or eDP, matching the panel
   - the pin count (30-pin and 40-pin are not interchangeable)
   - the resolution
   Buy the board and the 12 V adapter sold with it. The source post's $20–40 range is a claim, not a quote. Check the listing.
5. With everything unpowered, seat the panel ribbon in the board. Latch it. Tape the ribbon down so it cannot tear when you move the assembly.
6. Connect the 12 V adapter using the polarity printed on the board. Then connect HDMI from a source you already trust (a laptop that has a working screen).
7. Power the board. Use the board's menu button if the picture is the wrong resolution. A black screen with the backlight on is usually a ribbon reseat, not a dead panel.
8. Mount the board and panel in a frame, a printed case, or at least a non-conductive tray. A bare board on a metal desk will short.

### Failure modes

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| Seller's board "fits the laptop" but not this sticker | You searched the laptop model | Search the panel part number only. Return the board if it does not name it. |
| LVDS board, eDP panel (or the reverse) | Those connectors are not interchangeable | Stop. The part number decides. Forcing the cable damages both. |
| Black screen, backlight on | Ribbon not latched, or wrong pin count | Power off. Reseat. Recheck the listing. |
| No backlight | 12 V polarity or the adapter is not the one for this board | Power off. Check the barrel polarity printed on the board. |
| Works, then dies on the desk | Board shorted on a conductive surface | Mount it before you call it done. |

Older CCFL panels need a high-voltage inverter. Most panels from the last decade are LED and get backlight power from the controller. If the listing argues about an inverter, you have an older panel. Do not improvise the inverter wiring.

## Utilization guide

Use it as a console for a box that otherwise has no screen: the lab laptop while you install it, a Pi, or midgard when the remote session is down. It is not a daily monitor unless you like the resolution you actually got.

## Dynamic build list

Status values: `todo`, `doing`, `done`, `blocked`.

| Step | Status | Notes | Last verified |
| --- | --- | --- | --- |
| Confirm the panel is intact | todo | Cracked means stop | |
| Disconnect battery before removal | todo | | |
| Photograph the panel part number | todo | Not the laptop model | |
| Buy a board that names that part number, connector, and pin count | todo | | |
| Connect ribbon unpowered, then 12 V, then HDMI | todo | | |
| Stable picture from a known source | todo | Pass test | |
| Board mounted so it cannot short | todo | | |

## Pass test

A known HDMI source shows a stable picture, and the controller board is mounted so it cannot short.

## Personal notes / photos

| Fact | Your value |
| --- | --- |
| Panel part number | |
| Connector (LVDS or eDP) and pin count | |
| Resolution | |
| Board listing that matched | |
| Date the picture test passed | |

## Sources

- The sticker on the panel is the source of truth
- [E-waste triage](e-waste-triage.md) for why this is last in line
