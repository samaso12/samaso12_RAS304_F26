---
title: PCB Design
---

## Overview

This PCB is the **Bus Master & UI Node (Board 1)** of Team 104's force-sensing gripper. It carries the PIC18F57Q43 Curiosity Nano, the 9 V input and 5 V regulator circuit, the 16×2 LCD, five indicator LEDs, the E-Stop and debug buttons, and four identical 8-pin ribbon connectors to the teammate nodes. The circuit is described on the [Schematic](../04-Schematic/schematic.md) page.

![PCB layout for the Bus Master and UI Node](Screenshot 2026-11-24 114751.png)

**Figure 1:** Front of the PCB layout in KiCad, as manufactured.

| Front (KiCad 3D) | Back (KiCad 3D) |
| --- | --- |
| ![KiCad 3D view of the front of the PCB](PCB-3D-Front.png) | ![KiCad 3D view of the back of the PCB](PCB-3D-Back.png) |

**Figure 1b:** KiCad 3D views of the front (with all parts placed) and the back of the board.

## Manufactured PCB

### Before Assembly

| Front (raw PCB) | Back (raw PCB) |
| --- | --- |
| ![Raw PCB, front](PCB-Raw-Front.jpg) | ![Raw PCB, back](PCB-Raw-Back.jpg) |

**Figure 2:** The bare board as received from the manufacturer, before any parts were soldered. The board name `SM_TEAM104` is printed on the silkscreen next to the LCD footprint.

### After Soldering and Testing

| Front (assembled) | Back (assembled) |
| --- | --- |
| ![Assembled PCB, front](PCB-Final-Front.jpg) | ![Assembled PCB, back](PCB-Final-Back.jpg) |

**Figure 3:** The finished board after soldering and testing. It carries the Curiosity Nano (U1), the 16×2 LCD (DS1), the five indicator LEDs, the E-Stop and debug buttons, the four keyed ribbon connectors, the barrel jack, the fuse holder and the L7805 regulator.

## Changes Made After Manufacturing

* **J6 pin 2 (C1_UART_RX, RC3) does not connect.** UART1 receive was moved to RC4 in firmware with Peripheral Pin Select. RC4 is on the spare-GPIO header J24.
* **J24 also had a bad connection.** The incoming wire is soldered straight to the RC4 pin on the Curiosity Nano.

The details are on the [Microcontroller Code](../07-Microcontroller-Code/Microcontroller-Code.md) page.

## Resources

The PCB layout as a PDF download is available [*here*](PCB_DESIGN.pdf). The zip of the KiCad project (schematic and PCB) is [*here*](../04-Schematic/schematicZip.zip), and the zip of the Gerber and drill files is [*here*](Mason_Sakiya_Team104.zip).
