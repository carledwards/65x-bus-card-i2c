# 65x Bus I²C Utility Card

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

An I²C bridge card for the 65x Bus system.

## Overview

The I²C Utility card provides a bridge between the 65x Bus and I²C peripheral devices. An onboard microcontroller handles I²C communication, presenting a simple mailbox interface to the 6502 CPU. This offloads timing-critical I²C operations from the main processor.

The card uses extended depth (220mm) to provide a large prototyping area for custom I²C-related circuits.

### Features

- MCU-based I²C master (RP2040, ATmega328P, or similar)
- Simple mailbox register interface for 6502
- Qwiic/Stemma QT connector for I²C devices
- Jumper-selectable I/O slot address
- Large prototyping area (~100 × 140 mm)
- Optional DiagModule connector
- Extended 220mm Eurocard depth

## Specifications

| Parameter | Value |
|-----------|-------|
| Board Format | Eurocard 3U, 160mm × 220mm |
| I²C Speed | 100 kHz (standard mode) |
| I²C Voltage | 3.3V |
| Default Address | $8200–$82FF (Slot 2) |
| Connector | Qwiic/Stemma QT (JST-SH 4-pin) |
| Power | +5V from backplane, < 100 mA |

## Mailbox Registers

| Offset | Register | R/W | Description |
|--------|----------|-----|-------------|
| $00 | STATUS | R | Status flags (BUSY, ERROR, ACK) |
| $01 | COMMAND | W | Command byte |
| $02 | ADDR | W | I²C device address (7-bit) |
| $03 | COUNT | R/W | Byte count |
| $04–$0F | DATA | R/W | Data buffer (12 bytes) |

## Hardware

KiCad project files are located in the `/hardware/` directory.

### Status

🚧 **In Development**

## Related

- [65x Bus Specification](https://github.com/carledwards/65x-bus-spec) — Full bus specification and documentation

## License

This work is licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).

You are free to use, modify, and manufacture this design for personal, non-commercial purposes with attribution. Commercial use requires permission from the author.

