# MOSAIC Design Specification

The MOSAIC Design Document, and the published design data it references.

| File | Contents |
|---|---|
| `MOSAIC_Design_Document_Rev1.0.pdf` | The MOSAIC Design Document, revision 1.0, as a PDF: the design philosophies and the rules every MOSAIC board, module, frame part, and program must follow, including the stacking header pinout and board layout. |
| `Stacking_Header_Pinout.csv` | The 80 pins of the two core-board stacking headers: signal, MicroMod pad, whether boards can share it, core or optional, how many processors support it, the rule for its use, and the ESP32 and RP2040 connections. |
| `MicroMod_Processor_Compatibility.csv` | For 61 of the 80 stacking header pins, the pin that each of the eight SparkFun MicroMod processors (Artemis, Teensy, ESP32, RP2040, SAMD51, nRF52840, STM32, Alorium Sno) connects to it. It leaves out the ground and main power pins (GND, BATT_RAW, VSYS, 3V3, and QWIIC_3V3), which are the same for every processor. |

Header 1 is the 2 × 20 header on the south edge of a core board. Header 2 is the two 2 × 10 headers on the north edge: pins 1 to 20 are in the first part and pins 21 to 40 in the second. A `#` at the end of a signal name means the signal is active low.

The stacking headers are provisional (MOSAIC Design Document, Section 5): the header part has not been chosen and the design has not been built or tested, so these files may change. Each change will be recorded in the commit history and in a new revision of the design document.

Licensed under the MIT License (see `LICENSE`).
