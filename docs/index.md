---
title: Welcome
---
<center>
<font size= "6">Sakiya Mason's Datasheet</font><br>
as part of<br>
<font size= "8">End-Effector: Force-Sensing Gripper</font><br>
for<br>
<font size= "5">Team 104 · RAS 304 · Arizona State University</font><br>

<b>Submission: Fall 2026</b>
</center>

![Assembled Bus Master and UI Node PCB](06-PCB%20Design/PCB-Final-Front.jpg)

**Figure 1:** The assembled Bus Master & UI Node (Board 1).

## Introduction

This datasheet documents my individual contribution to Team 104's embedded systems project. The full project is described in the [Team 104 team report](https://ras304-f26-team104.github.io/RAS304-F26-104/).

### Project Summary

Team 104 is building a **robotic gripper end-effector that senses how much force it applies** to the object it is holding. The system has five boards. Each is built on a PIC18F57Q43 Curiosity Nano, and they are connected in a hub-and-spoke layout:

| Board | Teammate | Node | Datasheet |
| --- | --- | --- | --- |
| **Board 1** | **Sakiya Mason** | **Bus Master & UI Node (hub)** | This site |
| Board 2 | Emmanuel Garcia | Grip actuation (motor) | [Emmanuel's datasheet](https://emmanuelgarcia2006.github.io/engarci7_RAS304_F26/) |
| Board 3 | Jared Chapman | Tactile force sensing | [Jared's datasheet](https://jmchapman06.github.io/1238518829_RAS304_F26/) |
| Board 4 | Joseph Zimmerman | Object proximity (IR) | [Joseph's datasheet](https://thespiff.github.io/jmzimme7_RAS304_F26/) |
| Board 5 | Aakash Kumar | Accelerometer slip detection | [Aakash's datasheet](https://iicaros.github.io/akuma501_RAS304_F26/) |

The hub collects data from the four sensing and actuation nodes over a dedicated UART link for each node. The data is used to adjust grip strength, protect fragile objects and recover when an object slips.

### My Contribution

I designed, built and tested **Board 1, the Bus Master & UI Node**:

* **Hub:** one UART link and one ALERT line for each of the four teammate nodes, plus a hardwired E-Stop line that reaches every node.
* **User interface:** a 16×2 LCD that shows live force, motor and slip data, and five indicator LEDs.
* **Power:** a 9 V wall supply, 500 mA fuse, reverse-polarity diode and L7805CV 5 V regulator.
* **Firmware:** reads every node's messages, detects each link's baud rate automatically, and drives the display and LEDs.

I was also one of the team's assignment leaders, which meant checking rubrics and collecting the team's work before each submission.

### Navigating This Datasheet

| Section | What You Will Find |
| --- | --- |
| [01 Block Diagram](01-Block-Diagram/Block-Diagram.md) | How the board is organized and how it meets the team requirements |
| [02 Component Selection](02-Component-Selection/Component-Selection.md) | Comparison tables for each major part, the final choices and the pin table |
| [03 BOM](03-BOM/BOM.md) | Final bill of materials with reference designators |
| [04 Schematic](04-Schematic/schematic.md) | Circuit description, pin table and as-built rework |
| [05 Power Budget](05-Power-Budget/Power-Budget.md) | Worst-case current budget in the course template |
| [06 PCB Design](06-PCB%20Design/PCB-Design.md) | KiCad views and photos of the board before and after assembly |
| [07 Microcontroller Code](07-Microcontroller-Code/Microcontroller-Code.md) | Firmware description and MPLAB X project |
| [08 Hardware V2](08-Hardware-V2/Hardware-V2.md) | What I would improve in a second revision |
| [09 Resources](09-Resources/Resources.md) | All source files in one place |
