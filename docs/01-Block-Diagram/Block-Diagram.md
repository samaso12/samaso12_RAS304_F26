---
title: Individual Block Diagram
---

## Overview

This block diagram shows the **Bus Master & UI Node (Board 1)** of Team 104's force-sensing smart gripper. It shows how power enters and is regulated on the board, which microcontroller pins drive each peripheral, and how the board connects to the four teammate nodes (Boards 2–5).

The board is the **hub** of the team's hub-and-spoke design. It has one dedicated UART link to each node, a hardwired E-Stop line that reaches every node, and an ALERT line back from each node. A 16×2 LCD and five LEDs show the user what the system is doing.

## Block Diagram

![Individual block diagram for the Bus Master and UI Node, Rev 2](Block-Diagram-Sakiya-Rev2.png)

**Figure 1:** Individual block diagram, Rev 2. The colors mark the signal types: power (red), digital I/O (blue) and UART links to the teammate nodes (green).

## What Changed in Rev 2

The first version of this diagram showed the board powered from a PC USB port. It had no display, and it did not show the protection parts. Rev 2 matches the current schematic and the Component Selection page:

* **Power:** USB power was replaced by a **9 V wall supply** feeding a barrel jack, a 500 mA fuse, a reverse-polarity diode and an **L7805CV** 5 V linear regulator. The course requires a linear regulator, and the team's requirement 2.17 calls for a 9 V input.
* **User interface:** a **16×2 character LCD** was added. It uses a 4-bit parallel interface, and its contrast is set from microcontroller pin RA2 through an RC network instead of a trim pot. Indicator LEDs were also added: one status LED and one LED for each node.
* **Safety and debugging:** the diagram now shows the E-Stop button and how the shared E-STOP line reaches every connector. It also shows the debug push-button and the four debug test pins.
* **Connectors:** each teammate connector is now labelled with its PIC pins and the 8-pin ribbon pinout used by the whole team.
* **As-built rework:** J6's RX line did not connect, so UART1 receive was moved from RC3 to RC4. The [Schematic](../04-Schematic/schematic.md) page explains the change.

## How Each Element Meets the Product Requirements

| Block Diagram Element | Team Product Requirement(s) | How It Helps |
| --- | --- | --- |
| 9 V wall supply → barrel jack | 2.17 (5 V rail from a 9 V input) | Supplies the input voltage the requirement specifies, with enough headroom for a linear regulator |
| 500 mA fuse (F1) | 6.4 (over-current protection at 1.5 A or less) | Opens on a short circuit, protecting the board and the supply |
| Reverse-polarity diode (D6) | 3.1, 3.4 (simple, safe assembly and use) | A supply plugged in with the wrong polarity cannot damage the board |
| L7805CV 5 V regulator | 2.17 (5 V within 4.75–5.25 V) | Holds the rail at 4.8–5.2 V for the MCU, LCD and LEDs |
| PIC18F57Q43 Curiosity Nano | 3.7, 3.8 (works with common control hardware) | Programs over USB with no extra tools, and has five UARTs for the node links |
| 16×2 LCD | 1.1 (feedback to the user) | Shows live force, motor and slip readings, plus E-Stop and alert messages |
| Five indicator LEDs | 1.1, 2.12 (feedback, easy debugging) | Show at a glance which node has an alert or is active |
| E-Stop button and shared E-STOP line | 2.4, 6.9 (protect the actuator, enforce limits) | Stops every node in hardware, even if firmware has frozen |
| ALERT lines with pull-ups | 2.4, 2.10, 2.16 (fast fault handling) | Each node can signal a fault immediately, without a UART message |
| Four identical 8-pin connectors | 3.1, 4.3 (simple assembly, easy replacement) | Any node plugs into any port, and a node can be swapped without tools |
| Debug button, debug pins and spare GPIO | 2.12 (avoid deep electromechanical debugging) | Give quick access for test modes, oscilloscope probing and later fixes |

## Place in the Team Design

This board is **Board 1** in the [Team 104 block diagram](https://ras304-f26-team104.github.io/RAS304-F26-104/06-team-block-diagram/). The planned connections to each teammate node are:

| Hub Connector | Team Node | Teammate | Hub UART (as built) |
| --- | --- | --- | --- |
| Connector 1 (C1, J6) | Board 2: Grip actuation | Emmanuel Garcia | UART1 |
| Connector 2 (C2, J1) | Board 3: Tactile force sensing | Jared Chapman | UART3 |
| Connector 3 (C3, J13) | Board 4: Object proximity (IR) | Joseph Zimmerman | UART4 |
| Connector 4 (C4, J14) | Board 5: Accelerometer slip detection | Aakash Kumar | UART5 |

**The ribbon cable pinout is the same as on the team diagram:** pin 1 is UART hub → node, pin 2 is UART node → hub, pin 3 is E-STOP (hub → node), pin 4 is ALERT (node → hub), pins 5–7 are spare and pin 8 is GND.

**Signal levels shared with the team:**

* **ALERT is active-low.** The hub has a 10 kΩ pull-up on each ALERT line, so a node signals an alert by pulling pin 4 **low**.
* **E-STOP is active-low.** It is pulled low on every connector when SW1 is pressed.

**As-built differences from the team diagram.** The Board 1 box on the team block diagram shows the pin assignments from the original proposal. The board was built from the [schematic](../04-Schematic/schematic.md), which changes the following:

* The connector UART, E-STOP and ALERT pins are those shown in Figure 1 above.
* E-STOP is one shared line on RB5 for all four connectors, not a separate pin for each connector.
* RF0/RF1 are used for Connector 4, not for a host-PC debug UART.
* RA2 is the LCD contrast pin, and the status LED is on RA0.
* The board adds a 16×2 LCD and four node LEDs.
* As built, UART1 receive moved from RC3 to RC4, and the motor node is wired to Connector 4. The firmware recognizes each node by its messages, so any node works on any port.

## Design Decisions

* **One rail only.** Every part on this board runs from 5 V, so a single regulator is enough. Using one rail keeps the parts count and the power budget simple (see the [Power Budget](../05-Power-Budget/Power-Budget.md)).
* **A dedicated UART per node.** The PIC18F57Q43 has five UARTs. Giving each node its own UART avoids the addressing and collision handling a shared bus would need, and each node can be developed and tested on its own.
* **Hardware safety lines.** E-STOP and ALERT are plain wires, not serial messages. An emergency stop therefore reaches every node even if firmware has frozen.
* **Identical connectors.** All four node ports use the same pinout, so any node can be plugged into any port, and a single cable design serves the whole team.

## Resources

* Block diagram source files, zipped (the editable SVG and the Python script that generates it): [Block-Diagram-Source.zip](Block-Diagram-Source.zip)
* Source SVG on its own: [Block-Diagram-Sakiya-Rev2.svg](Block-Diagram-Sakiya-Rev2.svg)
* Previous version (Rev 1): [IndividualBlockDiagramSakiya.jpg](IndividualBlockDiagramSakiya.jpg)
