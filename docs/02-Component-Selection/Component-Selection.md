---
title: Component Selection
---

## Component Selection

This page compares candidate parts for each major component of my subsystem, the **Bus Master & UI Node** (PIC18F57Q43 Curiosity Nano) for Team 104's force-sensing gripper. The microcontroller was selected for us and is not compared here. All prices are DigiKey single-unit prices at the time of writing.

### Final Major Components (Summary)

| Function | Final Part | Manufacturer | DigiKey # | Unit Cost | Why It Was Chosen |
| --- | --- | --- | --- | --- | --- |
| Microcontroller (selected by the course) | PIC18F57Q43 Curiosity Nano | Microchip | 150-DM164150-ND | $10.61 | Five UARTs for the four node links, plus USB programming |
| Power source | 9 V 1 A wall adapter | Adafruit (63) | 1528-63-ND | $8.95 | Meets the 9 V input requirement and keeps regulator heat low |
| 5 V regulator | L7805CV, TO-220 | STMicroelectronics | 497-1443-5-ND | $1.28 | In stock in single quantities, 1.5 A rating, thorough datasheet |
| User display | NHD-0216K1Z-NSW-BBW-L 16×2 LCD | Newhaven Display | 1548-NHD-0216K1Z-NSW-BBW-L-ND | $7.44 | Least expensive, runs on 5 V, standard HD44780 command set |

The comparison tables below show how each choice was made.

### Power Source (Wall Supply) — **Subsystem: Bus Master & UI Node**

| **Solution** | **Pros** | **Cons** |
| --- | --- | --- |
| ![](PS_Adafruit_63_9V.png){ width=150 }<br>**Option 1.**<br>Adafruit 63, 9V 1A wall adapter<br>DigiKey: 1528-63-ND<br>$8.95/each<br>[Adafruit 9V 1A adapter on DigiKey](https://www.digikey.com/en/products/detail/adafruit-industries-llc/63/10669814) | \* 9V leaves 4V of headroom above the 5V output, comfortably more than the ~2V dropout of a 78xx linear regulator<br>\* Low input voltage keeps regulator heat low: about 0.8W at a 200mA load<br>\* 2.1mm center-positive barrel plug mates directly with the PJ-102AH jack already selected for the board<br>\* UL listed, inexpensive, and in stock | \* 1A maximum leaves limited headroom if the node ends up powering other boards on the bus<br>\* Short (~1.5m) cord may limit bench placement |
| ![](PS_Bel_SWI18_9V.png){ width=150 }<br>**Option 2.**<br>Bel Power Solutions SWI18-9-N-P5, 9V 2.2A<br>DigiKey: 179-SWI18-9-N-P5-ND<br>$20.57/each<br>[Bel SWI18-9-N-P5 on DigiKey](https://www.digikey.com/en/products/detail/bel-power-solutions/SWI18-9-N-P5/5417740) | \* 2.2A output gives more than double the current headroom of Option 1<br>\* Level VI efficiency and a full set of safety approvals (UL, CSA, IEC)<br>\* Same 9V / 2.1mm center-positive format, so the regulator and jack choices are unchanged | \* More than twice the cost of Option 1 for current we are unlikely to need<br>\* Physically larger plug body can block adjacent outlets |
| ![](PS_Adafruit_798_12V.png){ width=150 }<br>**Option 3.**<br>Adafruit 798, 12V 1A wall adapter<br>DigiKey: 1528-798-ND<br>$11.03/each<br>[Adafruit 12V 1A adapter on DigiKey](https://www.digikey.com/en/products/detail/adafruit-industries-llc/798/10669737) | \* 12V could also feed a 12V actuator rail if the team consolidates supplies<br>\* Plenty of dropout headroom for any 5V linear regulator<br>\* Same 2.1mm center-positive barrel plug | \* A 7V drop across the 5V regulator nearly doubles its heat compared with 9V (about 1.4W at 200mA), likely needing a heatsink<br>\* Not normally stocked at DigiKey, so lead time is uncertain<br>\* Leaves only 5V of margin below the 17V maximum input of low-dropout regulators such as the L4940V5 |

**Choice:** Option 1: Adafruit 63, 9V 1A wall adapter

**Rationale:** The Bus Master & UI Node only needs a regulated 5V rail for the Curiosity Nano and the display, which together draw well under 1A. A 9V input is the best match for a linear 5V regulator: it stays above the regulator's dropout limit while keeping the power the regulator has to burn off as heat low enough to avoid a heatsink. Option 2 offers current we do not need at more than twice the cost, and Option 3's higher voltage would make the regulator run hot. The course does not allow USB power packs because the design must include a linear regulator, so the board will be powered from this wall supply through the PJ-102AH barrel jack.

### 5V Linear Voltage Regulator — **Subsystem: Bus Master & UI Node**

| **Solution** | **Pros** | **Cons** |
| --- | --- | --- |
| ![](Voltage_Regulator.png){ width=150 }<br>**Option 1.**<br>TAEJIN LM7805T, 5V 1.5A, TO-220<br>DigiKey: 5536-LM7805T-ND<br>$0.33/each (min. order 100)<br>[TAEJIN LM7805T on DigiKey](https://www.digikey.com/en/products/detail/taejin/LM7805T/22237260) | \* Lowest unit price of the options<br>\* Standard 7805 pinout and TO-220 through-hole package that is easy to solder and heatsink<br>\* Over-current, over-temperature and short-circuit protection built in | \* DigiKey Marketplace item: minimum order of 100 pieces and a separate $89 shipping fee, so the real cost for one board is far higher than Option 2<br>\* Ships from the manufacturer in about 7 days, outside DigiKey's normal stock<br>\* 2V dropout requires at least 7V input |
| ![](Reg_TO220.png){ width=150 }<br>**Option 2.**<br>STMicroelectronics L7805CV, 5V 1.5A, TO-220<br>DigiKey: 497-1443-5-ND<br>$1.28/each<br>[ST L7805CV on DigiKey](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805CV/585964) | \* Over 80,000 in stock at DigiKey and can be ordered in single quantities<br>\* Accepts up to 35V input, so it tolerates any of the wall supplies above<br>\* Industry-standard part with a detailed ST datasheet and widely available reference circuits<br>\* Thermal shutdown and short-circuit protection | \* 2V dropout means it needs at least 7V input<br>\* 8mA quiescent current is wasted as heat (not a concern on wall power)<br>\* Requires input and output capacitors |
| ![](Reg_TO220.png){ width=150 }<br>**Option 3.**<br>STMicroelectronics L4940V5, 5V 1.5A low-dropout, TO-220<br>DigiKey: 497-1404-5-ND<br>$3.17/each<br>[ST L4940V5 on DigiKey](https://www.digikey.com/en/products/detail/stmicroelectronics/L4940V5/585925) | \* Very low 0.9V dropout, so it could run from a 6V input<br>\* Reverse-polarity protection in addition to thermal and short-circuit protection<br>\* Same TO-220 through-hole package | \* Almost 2.5 times the cost of Option 2<br>\* Maximum input of only 17V, which leaves less margin against supply spikes<br>\* Low-dropout advantage is wasted with a 9V supply<br>\* LDOs are more sensitive to output capacitor choice (ESR) for stability |

**Choice:** Option 2: STMicroelectronics L7805CV

**Rationale:** With the 9V wall supply chosen above there is 4V of headroom, so the L7805CV's 2V dropout is not a limitation and the extra cost of the L4940V5 low-dropout regulator buys nothing. The TAEJIN LM7805T looks cheaper, but its 100-piece minimum and separate $89 shipping fee make it far more expensive for a single board. The L7805CV is in stock in single quantities, has a thorough datasheet, and its 1.5A rating is well above our expected load.

### Character Display (UI) — **Subsystem: Bus Master & UI Node**

| **Solution** | **Pros** | **Cons** |
| --- | --- | --- |
| ![](LCD.png){ width=150 }<br>**Option 1.**<br>Newhaven NHD-0216K1Z-NSW-BBW-L, 16x2 character LCD<br>DigiKey: 1548-NHD-0216K1Z-NSW-BBW-L-ND<br>$7.44/each<br>[Newhaven 16x2 LCD on DigiKey](https://www.digikey.com/en/products/detail/newhaven-display-intl/NHD-0216K1Z-NSW-BBW-L/1701179) | \* Least expensive option, and over 2,400 in stock<br>\* Runs on the same 5V rail (4.5V to 5.5V) with a white LED backlight<br>\* Standard ST7066U/HD44780-compatible controller with a detailed Newhaven datasheet and many PIC code examples<br>\* Through-hole 0.1" header pins | \* Parallel interface uses at least 6 PIC I/O pins in 4-bit mode<br>\* Needs a contrast voltage on V0 (on our board this comes from RA2 through an RC network, not a potentiometer)<br>\* Text only; no graphics |
| ![](LCD_Adafruit_181.png){ width=150 }<br>**Option 2.**<br>Adafruit 181, standard 16x2 LCD<br>DigiKey: 1528-181-ND<br>$9.95/each<br>[Adafruit 16x2 LCD on DigiKey](https://www.digikey.com/en/products/detail/adafruit-industries-llc/181/5774228) | \* Same HD44780-style command set as Option 1, so code is interchangeable<br>\* Adafruit tutorials and libraries are well documented<br>\* In stock and through-hole | \* Costs more than Option 1 for an equivalent display<br>\* Narrower 4.8V to 5.2V supply range, so it is less tolerant of rail droop<br>\* Same pin count and contrast-pot requirements as Option 1 |
| ![](LCD_SparkFun_SerLCD.png){ width=150 }<br>**Option 3.**<br>SparkFun SerLCD 16x2 (LCD-16396)<br>DigiKey: 1568-16396-ND<br>$35.79/each<br>[SparkFun SerLCD on DigiKey](https://www.digikey.com/en/products/detail/sparkfun-electronics/16396/13171326) | \* On-board ATmega328P handles the display, so the PIC only sends serial (UART, I2C or SPI) commands<br>\* Uses only 1 or 2 PIC pins instead of 6+<br>\* Contrast and backlight are set in software, so no extra components are needed | \* Nearly 5 times the cost of Option 1<br>\* Adds a second microcontroller whose firmware we do not control<br>\* A UART connection would compete with the UART lines the bus master already uses for the team network<br>\* Lower stock (under 200) |

**Choice:** Option 1: Newhaven NHD-0216K1Z-NSW-BBW-L

**Rationale:** The PIC18F57Q43 has plenty of spare digital I/O, so the 6 pins a parallel LCD needs in 4-bit mode are not a real constraint. That removes the main advantage of the SerLCD, which costs nearly five times as much and could conflict with the UART lines used for the team bus. Between the two parallel displays, the Newhaven part is less expensive, accepts a wider supply range, and has a more complete datasheet. Its backlight has a built-in series resistor, and its contrast voltage comes from a microcontroller pin through a resistor and capacitor, so the parts it needs around it cost very little.

### How the Selections Meet the Product Requirements

| Requirement (team Product Requirements) | Selection that meets it |
| --- | --- |
| 2.17 A 5 V rail within 4.75–5.25 V from a 9 V input, at up to 1.5 A | The 9 V Adafruit 63 supply feeding the L7805CV (specified for 4.8–5.2 V output, rated 1.5 A) |
| 6.4 Over-current protection that trips at 1.5 A or less | The 500 mA fuse on the schematic, sized from the [Power Budget](../05-Power-Budget/Power-Budget.md) (163.5 mA worst case with margin) |
| 1.1 The device gives feedback to the user | The 16×2 Newhaven LCD shows status text, backed up by five indicator LEDs |
| 3.1, 4.3 Simple assembly and replacement of worn parts | Everything chosen is through-hole or a plug-in module: a TO-220 regulator, an LCD on a 0.1" header and a barrel-jack supply |
| 5.1 Hardware cost stays within budget | The lowest-cost option that met the specifications was chosen in every table: $8.95 supply, $1.28 regulator, $7.44 LCD |

### Pin Assignments (MCC Configuration)

These are the microcontroller pins used by the parts selected above and by the rest of the subsystem. The same table, with notes on each circuit, is on the [Schematic](../04-Schematic/schematic.md) page.

| PIC18F57Q43 Pin | Net | Peripheral (MCC) | Direction |
| --- | --- | --- | --- |
| RC2 / RC3 → RC4 | C1_UART_TX / C1_UART_RX | UART1 TX / RX (Connector C1, J6). As built, RX moved to RC4 (see Schematic page, Board Rework) | Out / In |
| RA3 / RA4 | C2_UART_TX / C2_UART_RX | UART3 TX / RX (Connector C2, J1) | Out / In |
| RD0 / RD1 | C3_UART_TX / C3_UART_RX | UART4 TX / RX (Connector C3, J13) | Out / In |
| RF0 / RF1 | C4_UART_TX / C4_UART_RX | UART5 TX / RX (Connector C4, J14) | Out / In |
| RC5, RC7, RD3, RF2 | C1–C4_ALERT | GPIO input, TTL input level | In |
| RB5 | ESTOP | GPIO input, TTL input level | In |
| RB0–RB3 | DB4–DB7 | GPIO output (LCD data, 4-bit) | Out |
| RC6 / RD4 | LCD_E / LCD_RS | GPIO output (LCD control) | Out |
| RA2 | LCD_CONTRAST | GPIO output, held low for full contrast; drives LCD V0 through R12/C5 | Out |
| RA0, RD6, RD7, RF6 | STATUS_LED, BOARD_1, 2, 4_LED | GPIO output | Out |
| RF7 | BOARD_3_LED | GPIO output, or CCP1 PWM through PPS to make the LED "breathe" | Out |
| RF5 | DEBUGGING_PB | GPIO input | In |
| RF4, RE1, RE0, RC1 | DEBUGGING_PIN1–4 | GPIO output (debug timing) | Out |
| RA1, RA5–RA7, RC0, RD2, RD5, RE2 | SPARE_GPIO J16–J23 | Not used | — |
