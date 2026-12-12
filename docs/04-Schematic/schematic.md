---
title: Schematic
---

## Overview

This schematic is for the **Bus Master & UI Node (Board 1)** of Team 104's force-sensing smart gripper. The board is the hub of the team's hub-and-spoke network. It powers itself from a wall supply, talks to each teammate node (Boards 2–5) over its own UART, and distributes a hardwired E-Stop line. It also collects an ALERT line from every node and shows system status on a 16×2 LCD and five LEDs. The schematic was drawn in KiCad 10.

![Individual subsystem schematic for the Bus Master and UI Node](Screenshot 2026-11-14 213544.png)

**Figure 1:** Individual subsystem schematic, Bus Master & UI Node. The high-resolution PDF and the KiCad project are under Resources.

## How the Schematic Works

The schematic is divided into labelled blocks. Each block is described below, together with the product requirement it supports. The requirement numbers refer to the team's [Product Requirements](https://ras304-f26-team104.github.io/RAS304-F26-104/04-Product-Requirements/).

### Power Input

* **J5, barrel jack (2.1 mm):** takes the 9 V wall supply chosen on the [Component Selection](../02-Component-Selection/Component-Selection.md) page. In this revision the raw input net is labelled `+12V`. The L7805CV accepts any input from 7 V to 35 V, so the same circuit runs from 9 V or 12 V.
* **F1, 500 mA fuse:** protects the board and the supply from a short. This meets requirement 6.4 (over-current protection at 1.5 A or less). The 500 mA rating is about three times the worst-case load from the [Power Budget](../05-Power-Budget/Power-Budget.md), so the fuse will not blow during normal operation.
* **D6, 1N4007:** if a supply with the wrong polarity is plugged in, the diode blocks the current. Nothing on the board is damaged.
* **U2, LM7805/L7805CV linear regulator, with C1 (0.33 µF) and C2 (0.1 µF):** produces the +5 V rail. The capacitor values follow the regulator datasheet's recommended input and output capacitors, which keep the regulator stable. The output stays within 4.8–5.2 V, which meets requirement 2.17 (5 V rail within 4.75–5.25 V from a 9 V input).
* **TP1, TP8, TP9 test points and PWR_FLAG:** give quick probe points for checking the input voltage, the +5 V output and ground during bring-up.

### Microcontroller (U1, PIC18F57Q43 Curiosity Nano)

* **Power:** the Nano is powered through its **VTG** pin from the board's +5 V rail, with C3 (0.1 µF) as local decoupling. The **VOFF** jumper (J9) to GND turns off the Nano's on-board regulator. The on-board debugger then never back-feeds the rail when a USB cable is plugged in for programming.
* **Peripherals used:** the PIC18F57Q43 has five UARTs and Peripheral Pin Select. That lets each teammate node have its own UART, as the team block diagram requires, and lets the pins be grouped neatly by connector (see the pin table below).
* **Spare pins:** the unused GPIO pins are brought out to single-pin headers J16–J24. They can be used for later features or fixes without cutting traces.

### Teammate Board Plug-In (J6, J1, J13, J14)

Each teammate node connects through an identical 8-pin ribbon connector: pin 1 TX, pin 2 RX, pin 3 E-STOP, pin 4 ALERT and pin 8 GND. Pins 5–7 are spare. All four connectors share one pinout, so any node can be plugged into any port, and a single cable design serves the whole team. This supports requirements 3.1 and 4.3: assembly is simple, and parts can be replaced without a full teardown.

### Alert Signal (R5, R7, R10, R11 and TP4–TP7)

Each ALERT line has a 10 kΩ pull-up to +5 V, so it reads high when the line is idle or a node is unplugged. A node signals an urgent event, such as an overload or slip, by pulling its line low. The hub can respond on an interrupt-on-change without waiting for a UART message. Each line also has a test point for debugging. This supports requirements 2.4 and 2.10: faults are handled quickly so the actuator is not damaged.

### Emergency Stop (SW1, R1, TP2)

SW1 pulls the shared **E-STOP** net low through a 10 kΩ pull-up (R1). The net is read by RB5 and also wired to pin 3 of every teammate connector. Every node therefore sees an emergency stop at the same moment, in hardware, even if the hub's firmware has stopped running. This is the team's "hardwired safety line" design decision, and it supports requirements 2.4 and 6.9 (enforced limits to prevent motor burnout).

### Status LED Output (D1–D5, R2, R4, R6, R8, R9)

Each LED is driven straight from a PIC pin through a 220 Ω resistor, which limits the current to 15 mA or less. That is well within the pin's drive rating. BOARD_3_LED (RF7) can also be switched over to the CCP1 PWM output using Peripheral Pin Select, so it can fade in and out ("breathe"). The white LED (D1) shows system status, and D2–D5 show the state of each teammate node. A user can see at a glance which node has failed, which supports requirement 1.1 (feedback to the user).

### 16×2 Character LCD (DS1, NHD-0216K1Z-NSW-BBW-L)

* **4-bit parallel interface:** DB4–DB7 connect to RB0–RB3, E to RC6 and RS to RD4. DB0–DB3 are not connected. Using 4-bit mode saves four pins compared with 8-bit mode.
* **R/W is tied to GND:** the display is write-only. The firmware waits a fixed delay after each command instead of reading the busy flag, which saves another pin.
* **Contrast is set from a microcontroller pin instead of a trim pot:** RA2 drives V0 through R12 (1 kΩ), with C5 (0.1 µF) to filter noise. The current firmware holds RA2 low, which gives full contrast. Because R12 and C5 form a low-pass filter, RA2 could later output PWM to adjust the contrast in firmware. Nothing has to be adjusted by hand on the board.
* **Backlight:** pins 15/16 connect to +5 V and GND. The module has a built-in series resistor, so no external resistor is needed.
* **C4 (0.1 µF):** decouples the LCD's supply. TP3 and TP10 provide probe points.

### Debugging Push-Button and Debug Pins (SW2, R3, J7, J10–J12)

SW2 is a spare user button on RF5 with a 10 kΩ pull-up (R3). It is used to step through test modes during bring-up. Four debug pins (RF4, RE1, RE0, RC1) go to single-pin sockets J7 and J10–J12, where an oscilloscope or logic analyzer can capture timing. This supports requirement 2.12 (the user should not have to debug deep electromechanical issues).

## Pin Table

| PIC Pin | Net | Function | Direction |
| --- | --- | --- | --- |
| RC2 / RC3 | C1_UART_TX / C1_UART_RX | UART1 to Connector C1 (J6). As built, RX is RC4 (see Board Rework) | Out / In |
| RA3 / RA4 | C2_UART_TX / C2_UART_RX | UART3 to Connector C2 (J1) | Out / In |
| RD0 / RD1 | C3_UART_TX / C3_UART_RX | UART4 to Connector C3 (J13) | Out / In |
| RF0 / RF1 | C4_UART_TX / C4_UART_RX | UART5 to Connector C4 (J14) | Out / In |
| RC5, RC7, RD3, RF2 | C1–C4_ALERT | ALERT from each node (10 kΩ pull-up) | In |
| RB5 | ESTOP | E-Stop button and shared E-STOP line | In |
| RB0, RB1, RB2, RB3 | DB4, DB5, DB6, DB7 | LCD data (4-bit) | Out |
| RC6 / RD4 | LCD_E / LCD_RS | LCD enable / register select | Out |
| RA2 | LCD_CONTRAST | LCD V0 through R12/C5 (held low for full contrast) | Out |
| RA0 | STATUS_LED | White status LED (D1) | Out |
| RD6, RD7, RF7, RF6 | BOARD_1–4_LED | Node status LEDs (D2–D5); RF7 can also be CCP1 PWM | Out |
| RF5 | DEBUGGING_PB | Debug push-button (SW2) | In |
| RF4, RE1, RE0, RC1 | DEBUGGING_PIN1–4 | Debug test pins (J7, J10–J12) | Out |
| RA1, RA5, RA6, RA7, RC0, RD2, RD5, RE2 | SPARE_GPIO J16–J23 | Spare, broken out to headers | — |
| RC4 | SPARE_GPIO J24 | As built: UART1 RX (see Board Rework) | In |
| VTG | +5V | Target power from the board's regulator | Power |
| VOFF | J8 / J9 jumper to GND | Turns off the Nano's on-board regulator | — |

## Board Rework (As Built)

Two problems were found while testing the manufactured board. Both were fixed without making a new PCB:

* **J6 pin 2 (C1_UART_RX, RC3) does not connect.** UART1's receive input was moved to **RC4** with Peripheral Pin Select (`U1RXPPS = 0x14`). RC4 is brought out on the spare-GPIO header J24.
* **J24 also had a bad connection.** The incoming TX wire is soldered straight to the RC4 pin on the Curiosity Nano instead. The IR proximity board now uses this path, at 115200 baud.

Because of this, the motor (grip actuation) board is connected to **Connector C4 (UART5, RX = RF1)**. The firmware recognizes each board by the content of its messages, so the boards do not have to be plugged into specific ports. The KiCad schematic still shows the original routing. The changes are recorded here and in the [Microcontroller Code](../07-Microcontroller-Code/Microcontroller-Code.md) page.

## How the Design Meets the Requirements

| Requirement | How the schematic meets it |
| --- | --- |
| 1.1 Feedback to the user | The LCD shows status text, and five LEDs show system and node status |
| 2.4, 2.10, 6.9 Protect the actuator | The hardwired E-STOP reaches every node, and the ALERT lines give each node a fast fault path |
| 2.12 Easy debugging | Test points on power and every ALERT line, four debug pins, a debug button and spare GPIO headers |
| 2.17 5 V rail from 9 V input | The L7805CV produces 4.8–5.2 V from the 9 V supply |
| 3.1, 4.3 Simple assembly and repair | All four node connectors are identical, and all parts are through-hole or modules |
| 6.4 Over-current protection at 1.5 A or less | The 500 mA fuse F1, plus the reverse-polarity diode D6 |

## Resources

The schematic as a PDF download is available [*here*](Subsystem%20Schematic%20Design.pdf), and the zip of the KiCad project [*here*](schematicZip.zip).
