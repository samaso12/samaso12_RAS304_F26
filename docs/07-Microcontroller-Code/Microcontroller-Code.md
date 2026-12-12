---
title: Microcontroller Code
---

## Overview

This page holds the firmware used to verify the **Bus Master & UI Node (Board 1)** hardware. The code runs on the PIC18F57Q43 Curiosity Nano. It was written in MPLAB X with the XC8 compiler (v3.10), and the peripheral drivers were generated with MCC. The system clock is the 64 MHz internal oscillator.

The firmware tests every subsystem on the board:

* **Four UARTs:** receive messages from the teammate nodes.
* **ALERT lines and E-Stop:** read as hardware inputs.
* **16×2 LCD:** shows the live system status.
* **Five LEDs:** show the state of each node.
* **Debug push-button:** switches the LCD to a status screen.

**Download the MPLAB X project (packaged with MPLAB X's Package command): [RAS304_TEAM_104_MPLABX.zip](RAS304_TEAM_104_MPLABX.zip)**

## What the Code Does

### Main loop

1. **E-Stop has priority.** If the E-STOP line (RB5) is low, the firmware turns off all LEDs and shows `!!! E-STOP !!!` / `SYSTEM STOPPED` on the LCD. It holds that state, while still receiving UART data, until the button is released.
2. **Receive from all four nodes.** The four UARTs are polled continuously. The PIC18F57Q43 UART buffers only 2 bytes and stops after an overflow, so the firmware also keeps polling during anything slow, such as LCD writes or debounce delays.
3. **Combine the alerts.** Each node's alert is true if it reported an alert over UART **or** pulled its ALERT line low. The ALERT lines have 10 kΩ pull-ups, so they are active-low.
4. **Update the LEDs and the LCD.** The LCD redraws at most 10 times a second when new data arrives, and every 250 ms otherwise, so a node that stops talking shows `----`.

### Messages from the teammate nodes

| Node | Message it sends | What the hub does with it |
| --- | --- | --- |
| Grip actuation (motor) | `FORWARD 50%`, `REVERSE 100%`, `STOPPED` (every 2 s) | LCD shows `M:FWD50` / `M:REV100` / `M:STOP`. BOARD_1_LED flashes at about 4 Hz while the motor runs |
| Force sensing | `F:<0–4095>` (10 Hz) | LCD shows `F:2048`. BOARD_2_LED turns on when the reading is 800 or more |
| Slip (accelerometer) | `shake detected, level=<mg>` (every 250 ms while shaking, 9600 baud) | LCD shows `SLIP! 1234 mg`. BOARD_3_LED turns on |
| IR proximity | `OBJECT DETECTED` / `OBJECT CLEARED` (115200 baud, on change only) | BOARD_3_LED fades in and out ("breathes") using CCP1 PWM routed to RF7 with PPS |

Each message is recognized by its **content**, so a node can be plugged into any connector. The original `KEY:VALUE` protocol (`M:F`, `F:<n>`, `A:1`, `T:<text>` and so on) is also still accepted.

### Automatic baud-rate detection

The teammate boards do not all use the same baud rate. Each UART starts at 9600 baud. If bytes arrive but no valid message is decoded within 2.5 s, the firmware tries the next rate in this order: 9600, 115200, 19200, 38400, 57600. It locks onto the first rate that produces a valid message. After 3 s of silence an unlocked UART returns to 9600. UART1, which carries the IR board, is fixed at 115200 because that board only sends when its state changes.

### Interfacing with 3.3 V boards

All inputs that come from other boards are set to **TTL input levels**: the four RX pins, the four ALERT lines and E-STOP. A 3.3 V teammate board can then drive the 5 V hub reliably. The four RX pins also have weak pull-ups enabled, so an unplugged RX line idles high instead of producing junk bytes.

### LCD driver

The LCD runs in 4-bit mode on RB0–RB3 (DB4–DB7), with E on RC6 and RS on RD4. R/W is tied to ground, so the driver sends each byte as two nibbles and then waits a fixed delay instead of reading the busy flag. RA2 is held low, which gives full contrast on V0.

## Pin and Peripheral Configuration (MCC)

| Peripheral | Pins | Connector / Use |
| --- | --- | --- |
| UART1 | TX RC2, RX **RC4** (moved by PPS from RC3; see rework notes below) | C1 (J6); IR board as built |
| UART3 | TX RA3, RX RA4 | C2 (J1) |
| UART4 | TX RD0, RX RD1 | C3 (J13) |
| UART5 | TX RF0, RX RF1 | C4 (J14); motor board as built |
| GPIO in (TTL) | RC5, RC7, RD3, RF2 | C1–C4 ALERT (active-low) |
| GPIO in (TTL) | RB5 | E-STOP (active-low) |
| GPIO in | RF5 | Debug push-button (active-low) |
| GPIO out | RB0–RB3, RC6, RD4, RA2 | LCD data, E, RS, contrast |
| GPIO out | RA0, RD6, RD7, RF6 | Status LED, Board 1, 2, 4 LEDs |
| CCP1 PWM / GPIO | RF7 | Board 3 LED ("breathing") |
| TMR0 | — | Free-running millisecond timebase (polled) |
| TMR2 | — | CCP1 PWM period (about 3.9 kHz, 10-bit duty) |

## Settings for Testing

`main.c` has compile-time switches near the top for bench testing without the teammates' boards:

| Setting | Values | Purpose |
| --- | --- | --- |
| `TEST_MODE` | 0 normal · 1 UART loopback · 2 inject | Mode 1 sends test messages out of each TX pin. Jumper each TX pin to its RX pin to test the real receive path. Mode 2 feeds the test messages straight to the parser, with no wiring. In both test modes, each press of the debug button sends the next test message. |
| `DIAG_MODE` | 0 / 1 | Shows the raw UART traffic from one board on the LCD: the byte count, the number of framing errors and the last 5 bytes in hex |
| `AUTO_BAUD` | 0 / 1 | Turns automatic baud-rate detection on or off |
| `MOTOR_RX_ON_J24`, `MOTOR_CH`, `IR_CH` | — | Select which UART each node uses on the reworked board |

## Using the Code to Verify the Hardware

| Hardware check | How to check it with this firmware |
| --- | --- |
| Microcontroller programmability | The project builds in MPLAB X and is programmed over USB through the Curiosity Nano's on-board debugger |
| LCD (DS1) | The main screen shows live force, motor and slip readings |
| LEDs (D1–D5) | Each LED lights for its node's alert, the motor LED flashes and the IR LED fades in and out |
| E-Stop (SW1) | Pressing it immediately shows the E-STOP screen and turns off the LEDs |
| Debug button (SW2) | Pressing it shows the `DEBUG STATUS` screen with `ALERT DETECTED` or `NO ALERTS` |
| ALERT lines (C1–C4, pin 4) | Grounding pin 4 of any connector lights that node's LED and the status LED |
| UART links (C1–C4, pins 1–2) | `TEST_MODE 1` loopback on each connector, then live messages from the teammates' boards |
| Ribbon ground (pin 8) | Use a multimeter to check continuity from pin 8 of each connector to board ground |

## Board Rework Handled in Firmware

* **J6 pin 2 (RC3) does not connect.** UART1 RX was moved to RC4 with PPS (`U1RXPPS = 0x14`). RC4 is on the spare header J24.
* **J24 also had a bad connection.** The IR board's TX wire is soldered straight to the RC4 pin on the Curiosity Nano.
* **The motor board is wired to Connector C4 (UART5, RX = RF1).** RF1 is also the Curiosity Nano's USB virtual COM port line, so the USB serial terminal should not be used while the motor board is connected.

The hardware changes are also recorded on the [Schematic](../04-Schematic/schematic.md) page.

## Known Limitations

* The force alert threshold (800 counts) is a placeholder until the team agrees on a final value.
* The ALERT lines and E-STOP are polled in the main loop instead of using interrupts. Polling is fast enough here because the loop never blocks.
