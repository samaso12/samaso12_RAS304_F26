---
title: Hardware V2.0
---

## Overview

Version 1 of the **Bus Master & UI Node** worked once it was reworked. It powered up correctly, programmed over USB, drove the LCD and LEDs, and received data from the teammate nodes. Building and testing it showed several things a second revision should fix. Some of those problems had to be worked around with jumper wires and firmware changes. Others would make the board safer, easier to debug, or easier to connect to the other nodes. Each improvement below refers to a block of the current schematic.

![Version 1 schematic of the Bus Master and UI Node](../04-Schematic/Screenshot 2026-11-14 213544.png)

**Figure 1:** Version 1 schematic. The improvements below refer to its labelled blocks.

## Proposed Improvements

### 1. More reliable teammate connectors (Teammate Board Plug-In block)

**Problem:** On the manufactured board, pin 2 of J6 (C1_UART_RX → RC3) did not connect. Receive had to be moved to RC4 on the spare header J24, and J24 also had a bad connection. In the end a wire was soldered straight to the Curiosity Nano. The UART lines have no test points, so finding the break meant probing the Nano pins and connector pins one at a time. The connector footprints use the generic 2×4 pin-header pads, but the parts actually fitted are shrouded box headers, whose pins and body need slightly different spacing and pad sizes.

**V2.0 change:** Use the **manufacturer's footprint for the shrouded box headers** (J1, J6, J13, J14), with larger pads and annular rings, so every pin solders reliably. Add a **test point on every UART TX and RX line**, matching the ones already on the ALERT lines (TP4–TP7). A broken trace could then be found with a multimeter in seconds. Replace the single-pin spare headers (J16–J24) with one 2×5 header, which is easier to solder and less likely to break off.

### 2. Free the USB serial pin (Microcontroller block, Connector C4)

**Problem:** Connector C4 uses UART5 on RF0/RF1. RF1 is also the Curiosity Nano's USB virtual COM port line. When the motor board is connected to C4, the USB serial terminal cannot be used for debugging at the same time.

**V2.0 change:** Use **Peripheral Pin Select** to move C4's UART to pins that do not share a line with the on-board debugger. The spare GPIO pins already broken out (RD2, RD5, RE2) are good candidates. This keeps the USB serial port available for printing debug messages during system testing.

### 3. Level translation between 5 V and 3.3 V boards (Teammate Board Plug-In block)

**Problem:** The hub runs at 5 V, but some teammate nodes run at 3.3 V. In V1 the inputs were switched to TTL thresholds in firmware, so a 3.3 V signal reads as high. In the other direction, the hub's TX, E-STOP and output lines still swing to a full 5 V into 3.3 V microcontrollers. That relies on the other boards tolerating 5 V on their inputs.

**V2.0 change:** Add a **bidirectional level translator** (such as a TXS0108E or 74LVC245 powered from both rails) between the PIC and the four connectors. Alternatively, add a series resistor and clamp on each hub output. Every signal on the ribbon cable would then be safe for both 3.3 V and 5 V nodes, as requirement 3.7 (works with existing control hardware) asks.

### 4. A fail-safe E-Stop (Emergency Stop block)

**Problem:** SW1 is a momentary push-button that pulls the shared E-STOP line low. The stop condition lasts only while the button is held, and an unplugged or broken E-STOP wire reads as "not stopped" because of the pull-up R1.

**V2.0 change:** Use a **latching, normally-closed mushroom-head E-Stop switch**, wired so that the closed contact holds E-STOP at the safe level and opening the contact or breaking the wire triggers a stop. A latching switch stays stopped until someone resets it on purpose, which better meets requirements 2.4 and 6.9 (protect the motor and enforce limits).

### 5. More efficient, better-protected power input (Power Input block)

**Problem:** The 1N4007 reverse-polarity diode drops about 0.8 V, and the raw input net is labelled `+12V` even though the team requirement (2.17) is a 9 V input. The regulator has only the minimum capacitors from the datasheet (C1 0.33 µF, C2 0.1 µF). There is also no power indicator, so a blown fuse is not obvious.

**V2.0 change:**

* Replace D6 with a **P-channel MOSFET reverse-polarity circuit**, which drops only tens of millivolts.
* Rename the input net to **VIN (9 V)**.
* Add **bulk electrolytic capacitors** (about 10 µF) on the regulator input and output to handle cable inductance and load steps.
* Add a **power-good LED** after the regulator.
* Optionally, route **+5 V to spare ribbon pins 5–7** through a polyfuse, so a small teammate node could be powered from the hub. The [Power Budget](../05-Power-Budget/Power-Budget.md) shows over 1.3 A of unused regulator capacity.

### 6. Design files that match the parts bought (whole board)

**Problem:** Some footprints in the KiCad project do not match the parts listed in the BOM. The barrel jack footprint is a GCT DCJ200-10-A, but the BOM lists a CUI PJ-102AH. The push-button footprint is a 6 mm through-hole switch, but the BOM lists a surface-mount TS04 switch. Mismatches like these make soldering harder and are a likely cause of bad connections.

**V2.0 change:** **Cross-check every footprint against the exact manufacturer part number before ordering.** Add the manufacturer part number as a field on each schematic symbol, so the BOM is generated straight from KiCad instead of being kept by hand. Also add **silkscreen labels** for each connector's port number (C1–C4), pin 1, and the board name and revision.

## Summary

| # | Area | V1 Issue | V2.0 Improvement | Benefit |
| --- | --- | --- | --- | --- |
| 1 | Teammate connectors | Broken RX pin on J6, bad J24 joint, no UART test points | Correct box-header footprint, larger pads, test points on UART lines, grouped spare header | Reliable connections, faster debugging |
| 2 | Microcontroller | RF1 shared with the USB serial port | Move C4's UART to free pins with PPS | USB debugging available during system tests |
| 3 | Interface levels | 5 V outputs driving 3.3 V boards | Level translator on all ribbon signals | Safe with any teammate MCU |
| 4 | E-Stop | Momentary switch; a broken wire is not detected | Latching normally-closed E-Stop wired to fail safe | Safer stop behavior |
| 5 | Power input | 0.8 V diode drop, minimal capacitors, no power LED | MOSFET reverse protection, bulk capacitors, power LED | More headroom, easier to diagnose |
| 6 | Design files | Footprints and BOM out of sync | Part numbers in the schematic, BOM generated from KiCad, better silkscreen | Fewer assembly mistakes |
