---
title: Resources
---

## Overview

This page collects the source files for the **Bus Master & UI Node**, so the board can be rebuilt, reprogrammed or modified.

## Microcontroller Code

* **Final MPLAB X project** (PIC18F57Q43, XC8 v3.10, MCC-generated drivers): [RAS304_TEAM_104_MPLABX.zip](RAS304_TEAM_104_MPLABX.zip)
* The [Microcontroller Code](../07-Microcontroller-Code/Microcontroller-Code.md) page explains what the firmware does.

## CAD Files for 3D-Printed Parts

This subsystem has **no 3D-printed parts**. The Bus Master & UI Node is a single PCB with its LCD and connectors mounted directly on it. The gripper's mechanical CAD is on the team website.

## Electronics Design Files

| File | Description |
| --- | --- |
| [KiCad project (schematic and PCB)](../04-Schematic/schematicZip.zip) | Full KiCad project, including custom footprints |
| [Schematic PDF](../04-Schematic/Subsystem%20Schematic%20Design.pdf) | High-resolution schematic |
| [PCB layout PDF](../06-PCB%20Design/PCB_DESIGN.pdf) | PCB layout |
| [Gerber and drill files](../06-PCB%20Design/Mason_Sakiya_Team104.zip) | The files sent for manufacturing |
| [Block diagram source](../01-Block-Diagram/Block-Diagram-Source.zip) | Editable SVG and the script that generates it |
| [Power budget spreadsheet](../05-Power-Budget/Power-Budget-Sakiya.xlsx) | Course-template power budget with live formulas |

## Datasheets for the Major Components

* [PIC18F57Q43 Curiosity Nano (DM164150)](https://www.microchip.com/en-us/development-tool/DM164150)
* [NHD-0216K1Z-NSW-BBW-L LCD](https://newhavendisplay.com/content/specs/NHD-0216K1Z-NSW-BBW-L.pdf)
* [L7805CV regulator (DigiKey page with datasheet)](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805CV/585964)
