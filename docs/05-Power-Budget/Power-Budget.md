---
title: Power Budget
---

## Overview

The power budget checks that the power source and voltage regulator chosen on the [Component Selection](../02-Component-Selection/Component-Selection.md) page can run every powered part of the **Bus Master & UI Node** at the same time, with margin to spare. It follows the course template (sections A–E). For each part it uses the **absolute maximum** current from the datasheet, not the typical current, so the result is a worst case.

The node has a single **+5 V rail**. A 9 V wall supply feeds the barrel jack (J5). The input passes through the 500 mA fuse (F1) and the 1N4007 reverse-polarity diode (D6), then the L7805CV linear regulator (U2) produces +5 V. That rail powers the PIC18F57Q43 Curiosity Nano through its VTG pin, the 16×2 LCD, the five indicator LEDs and the pull-up resistors. The teammate boards (Boards 2–5) have their own supplies, so no current goes to them through the ribbon connectors.

## Power Budget

### A. Major components

| Component | Part Number | Supply Voltage | # | Abs. Max Current (mA) | Total (mA) |
| --- | --- | --- | --- | --- | --- |
| Microcontroller (Curiosity Nano target) | PIC18F57Q43 (DM164150) | 1.8 – 5.5 V | 1 | 13.8 | 13.8 |
| 16×2 character LCD — logic | NHD-0216K1Z-NSW-BBW-L | 4.5 – 5.5 V | 1 | 2.0 | 2.0 |
| 16×2 character LCD — LED backlight | NHD-0216K1Z-NSW-BBW-L | 5.0 V | 1 | 40 | 40 |
| Indicator LEDs with 220 Ω resistors | D1–D5 (5 mm LEDs) | 5 V through 220 Ω | 5 | 15 | 75 |

LEDs are normally left off a power budget. These five are included because together they draw more than half of the rail current. Each one is sized for the lowest forward voltage, 1.8 V: (5.0 V − 1.8 V) / 220 Ω = 14.5 mA, rounded up to 15 mA.

### B. +5 V power rail

| +5 V Rail | mA |
| --- | --- |
| Subtotal (all components above) | 130.8 |
| Safety margin | 25 % |
| **Total current required on +5 V rail** | **163.5** |

### C. Regulator

| Regulator | Part Number | Input Range | Max Output (mA) | Required (mA) | **Remaining (mA)** |
| --- | --- | --- | --- | --- | --- |
| +5 V linear regulator | STMicroelectronics L7805CV | 7 – 35 V | 1500 | 163.5 | **1336.5** |

The regulator selection table (three options, with pros, cons and rationale) is on the [Component Selection](../02-Component-Selection/Component-Selection.md) page.

### D. External power source

| Power Source | Part Number | Output | Max Current (mA) | Load (mA) | **Remaining (mA)** |
| --- | --- | --- | --- | --- | --- |
| Plug-in wall supply | Adafruit 63 (DigiKey 1528-63-ND) | 9 V DC | 1000 | 163.5 (+5 V rail) + 8 (L7805CV quiescent) = 171.5 | **828.5** |

### E. Battery life

Not applicable: the node runs from a wall supply and has no battery.

### Spreadsheet

![Power budget spreadsheet for the Bus Master and UI Node](Power-Budget-Sakiya.png)

**Figure 1:** Power budget in the course template layout. The download links are under Resources.

## Conclusions

* **The supply and regulator are both more than adequate.** The worst-case load including the 25 % margin is 163.5 mA. That uses about 11 % of the L7805CV's 1.5 A rating and about 17 % of the 9 V, 1 A wall supply. Neither remaining-current figure is close to negative.
* **The regulator does not need a heatsink.** The 1N4007 drops about 0.8 V, so the regulator input is about 8.2 V. At 163.5 mA the L7805CV dissipates (8.2 V − 5 V) × 0.1635 A + 8.2 V × 8 mA ≈ **0.59 W**. With the TO-220's 50 °C/W junction-to-ambient rating, the junction runs about 30 °C above room temperature, far below the 125 °C limit. A 12 V input would roughly double this heat, which is one reason 9 V was chosen.
* **The input meets the team's product requirements.** Requirement 2.17 asks for a 5 V rail within 4.75–5.25 V from a 9 V input. The L7805CV is specified for 4.8–5.2 V. Requirement 6.4 asks for over-current protection at 1.5 A or less, and the 500 mA fuse F1 provides it while staying about three times above the expected load.
* **The LCD backlight and the LEDs set the budget.** Together they are 115 mA of the 130.8 mA subtotal, while the microcontroller is only 13.8 mA. If current ever needs to come down, the firmware can turn off unused board LEDs or dim the backlight. No hardware change would be needed.
* **The budget leaves room to grow.** About 1.3 A of regulator capacity is unused. The spare ribbon pins (5–7) could carry +5 V to a teammate node later without replacing the supply.

## Resources

* Power budget spreadsheet (Excel, with live formulas): [Power-Budget-Sakiya.xlsx](Power-Budget-Sakiya.xlsx)
* Power budget as a PDF: [Power-Budget-Sakiya.pdf](Power-Budget-Sakiya.pdf)
* Datasheets used: PIC18F27/47/57Q43 data sheet (Microchip), NHD-0216K1Z-NSW-BBW-L (Newhaven Display), L78 series (STMicroelectronics)
