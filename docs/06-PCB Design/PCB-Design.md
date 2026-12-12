---
title: PCB Design
---

## Overview

This PCB is the **Bus Master & UI Node (Board 1)** of Team 104's force-sensing gripper. It carries the PIC18F57Q43 Curiosity Nano, the 9 V input and 5 V regulator circuit, the 16×2 LCD, five indicator LEDs, the E-Stop and debug buttons, and four identical 8-pin ribbon connectors to the teammate nodes. The circuit is described on the [Schematic](../04-Schematic/schematic.md) page.

![PCB layout for the Bus Master and UI Node](Screenshot 2026-11-24 114751.png)

**Figure 1:** Front of the PCB layout as manufactured.

## Changes Made After Manufacturing

* **J6 pin 2 (C1_UART_RX, RC3) does not connect.** UART1 receive was moved to RC4 in firmware with Peripheral Pin Select. RC4 is on the spare-GPIO header J24.
* **J24 also had a bad connection.** The incoming wire is soldered straight to the RC4 pin on the Curiosity Nano.

The details are on the [Microcontroller Code](../07-Microcontroller-Code/Microcontroller-Code.md) page.

## Resources

The PCB layout as a PDF download is available [*here*](PCB_DESIGN.pdf). The zip of the KiCad project (schematic and PCB) is [*here*](../04-Schematic/schematicZip.zip), and the zip of the Gerber and drill files is [*here*](Mason_Sakiya_Team104.zip).
