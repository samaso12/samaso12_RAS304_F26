---
title: Bill of Materials
---

## Overview

This is the final bill of materials for the **Bus Master & UI Node (Board 1)**. It lists every part that is soldered onto the PCB, with the reference designators used on the [Schematic](../04-Schematic/schematic.md) page. Prices are DigiKey (or the listed vendor) single-unit prices. The major components match the final choices on the [Component Selection](../02-Component-Selection/Component-Selection.md) page.

## Bill of Materials

| Part Name / Description | Ref. Designators | Qty | Unit Cost | Total Cost | Manufacturer | Manufacturer # | Vendor Link |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PIC18F57Q43 Curiosity Nano evaluation board | U1 | 1 | $10.61 | $10.61 | Microchip Technology | DM164150 | [DigiKey](https://www.digikey.com/en/products/detail/microchip-technology/DM164150/11586705) |
| 5 V 1.5 A linear voltage regulator, TO-220 | U2 | 1 | $1.28 | $1.28 | STMicroelectronics | L7805CV | [DigiKey](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805CV/585964) |
| 16×2 character LCD, white LED backlight | DS1 | 1 | $7.44 | $7.44 | Newhaven Display Intl | NHD-0216K1Z-NSW-BBW-L | [DigiKey](https://www.digikey.com/en/products/detail/newhaven-display-intl/NHD-0216K1Z-NSW-BBW-L/1701179) |
| DC barrel jack, 2.1 mm | J5 | 1 | $0.83 | $0.83 | Same Sky (formerly CUI Devices) | PJ-102AH | [DigiKey](https://www.digikey.com/en/products/detail/cui-devices/PJ-102AH/408448) |
| Fuse holder, cartridge, PCB mount | F1 | 1 | $0.88 | $0.88 | Keystone Electronics | 4628 | [DigiKey](https://www.digikey.com/en/products/detail/keystone-electronics/4628/2137316) |
| Fuse, 500 mA 250 V glass, 5×20 mm | F1 | 1 | $1.56 | $1.56 | Littelfuse | 0218.500MXP | [DigiKey](https://www.digikey.com/en/products/detail/littelfuse-inc/0218-500MXP/777592) |
| Rectifier diode 1 A 1000 V, DO-41 (reverse-polarity protection) | D6 | 1 | $0.24 | $0.24 | onsemi | 1N4007G | [DigiKey](https://www.digikey.com/en/products/detail/onsemi/1N4007G/1485479) |
| LED, white, 5 mm (status) | D1 | 1 | $0.29 | $0.29 | Cree LED | C503D-WAN-CCBEB151 | [DigiKey](https://www.digikey.com/en/products/detail/cree-led/C503D-WAN-CCBEB151/4793679) |
| LED, red, 5 mm (board 1) | D2 | 1 | $0.16 | $0.16 | Würth Elektronik | 151051RS11000 | [DigiKey](https://www.digikey.com/en/products/detail/w-rth-elektronik/151051RS11000/4490012) |
| LED, yellow, 5 mm (board 2) | D3 | 1 | $0.21 | $0.21 | Würth Elektronik | 151051YS04000 | [DigiKey](https://www.digikey.com/en/products/detail/w%C3%BCrth-elektronik/151051YS04000/4490018) |
| LED, blue, 5 mm (board 3) | D4 | 1 | $0.25 | $0.25 | Würth Elektronik | 151051BS04000 | [DigiKey](https://www.digikey.com/en/products/detail/w%C3%BCrth-elektronik/151051BS04000/4490009) |
| LED, green, 5 mm (board 4) | D5 | 1 | $0.25 | $0.25 | Würth Elektronik | 151051VS04000 | [DigiKey](https://www.digikey.com/en/products/detail/w%C3%BCrth-elektronik/151051VS04000/4490015) |
| 0.33 µF ceramic capacitor, radial (regulator input) | C1 | 1 | $0.74 | $0.74 | KEMET | C322C334M5U5TA | DigiKey |
| 0.1 µF ceramic capacitor (regulator output) | C2 | 1 | $0.75 | $0.75 | Tinkersphere | TS1303 | [Vendor](https://tinkersphere.com/capacitors/1303-01uf-100nf-capacitor-104.html) |
| 0.1 µF ±5% ceramic capacitor (decoupling, contrast filter) | C3, C4, C5 | 3 | $0.74 | $2.22 | KEMET | C320C104J5R5TA7301 | DigiKey |
| 10 kΩ ±5% resistor, axial (pull-ups) | R1, R3, R5, R7, R10, R11 | 6 | $0.10 | $0.60 | YAGEO | CFR-25JB-52-10K | [DigiKey](https://www.digikey.com/en/products/detail/yageo/CFR-25JB-52-10K/338) |
| 220 Ω ±5% resistor, axial (LED current limit) | R2, R4, R6, R8, R9 | 5 | $0.10 | $0.50 | Stackpole Electronics | CF14JT220R | DigiKey |
| 1 kΩ ±5% resistor, axial (LCD contrast) | R12 | 1 | $0.11 | $0.11 | Stackpole Electronics | CF14JA1K00 | DigiKey |
| Tactile push-button switch (E-Stop, debug) | SW1, SW2 | 2 | $0.20 | $0.40 | — | TS04-66-50-BK-160-SMT | DigiKey |
| 2×4 shrouded box header, keyed, 2.54 mm (teammate ribbon connectors) | J1, J6, J13, J14 | 4 | $2.31 | $9.24 | 3M | N2508-6002-RB | [DigiKey](https://www.digikey.com/en/products/result?keywords=N2508-6002-RB) |
| Female socket strip 1×4, 2.54 mm (cut into single debug sockets) | J7, J10, J11, J12 | 1 | $0.42 | $0.42 | Sullins Connector Solutions | PPTC041LFBN-RC | [DigiKey](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PPTC041LFBN-RC/810144) |
| **Total (one board)** | | | | **$38.98** | | | |

**Not included in the table:**

* **9 V wall supply** (Adafruit 63, $8.95): it plugs into the board but is not soldered to it. It is listed on the Component Selection and Power Budget pages.
* **Single-pin headers** J8, J9 and J16–J24 (11 pins): cut from a break-away 2.54 mm male header strip from lab stock.
* **Test points** TP1–TP10: bare copper pads on the PCB, with no part to buy.
* **PCB and 8-pin ribbon cables:** supplied through the course.

## Changes From the Earlier BOM

* **Regulator:** changed from the TAEJIN LM7805T to the **ST L7805CV**, the final Component Selection choice. The TAEJIN part has a 100-piece minimum and an $89 shipping fee.
* **Added missing parts:** the Curiosity Nano, the 1N4007 diode, the fuse and fuse holder, the four LEDs that were missing (white, yellow, blue, green), the ribbon headers and the debug sockets.
* **Added reference designators** to every line so each part can be matched to the schematic.
