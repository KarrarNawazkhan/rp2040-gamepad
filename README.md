# RP2040 USB-C Game Controller

A custom 2-layer PCB design for a USB-C HID game controller built around the **Raspberry Pi RP2040** microcontroller. Inspired by the classic Sega Genesis 3-button layout, designed end-to-end in KiCad 9 — from datasheet study through fabrication-ready output.

> **⚠️ Status:** Design complete, DRC clean, fabrication files generated. Hardware fabrication and bring-up pending.

---

## Overview

This project takes the official [RP2040 datasheet](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf) and turns it into a manufacturable PCB. The board provides 8 button inputs over USB-C and is designed to enumerate as a standard HID gamepad on any host PC.

### Features

- **8 digital button inputs:** D-pad (Up / Down / Left / Right) + Action buttons (A / B / C) + Start
- **USB-C device-mode** connection to host PC
- **BOOTSEL button** for drag-and-drop firmware flashing
- **3-pin SWD header** (2.54mm pitch) for programming and debug
- **2 LED indicators:** Power (always on) and User (GPIO25-controlled)
- **ESD protection** on USB data lines (USBLC6-2SC6)
- **2-layer PCB**, hand-solderable footprints (0805 passives, SOIC/SOT packages — except the QFN-56 RP2040)

---

## Specifications

| Parameter | Value |
|---|---|
| Microcontroller | Raspberry Pi RP2040 (QFN-56) |
| Flash memory | 2 MB QSPI (Winbond W25Q16JV) |
| Operating voltage | 3.3 V (regulated from USB 5 V) |
| External crystal | 12 MHz (USB-grade) |
| Connector | USB-C, device mode |
| PCB layers | 2 |
| Design rules | JLCPCB-compatible |
| DRC status | 0 violations, 0 unconnected nets, 0 warnings |
| Board statistics | 183 pads, 74 vias, 655 routed segments, 55 nets |

---

## Design Decisions

This section documents the engineering choices made during the design — both for my own reference and for anyone reading this who might be learning PCB design.

### Active-low buttons with internal pull-ups

The naive approach is one external pull-up resistor per button (8 total). Instead, I tied each button between a GPIO and GND, and rely on the **RP2040's internal pull-up resistors** (~50-80 kΩ) which can be enabled in firmware. This eliminates 8 external components and reduces BOM cost without any functional drawback.

### USB-C device-mode (UFP) signaling

USB-C requires Rd pull-down resistors on both CC1 and CC2 pins to advertise "I am a device" to the host. The USB-IF specification value for default 3 A signaling is **5.1 kΩ ±10%**. Both CC pins get their own resistor — never shared, because the host uses CC orientation detection.

### Separate Power netclass

Default signal traces are 0.15 mm — narrow enough to escape between the QFN-56's 0.4 mm pin pitch. Power nets (VBUS, +3V3, GND) carry higher current and benefit from wider traces. I created a dedicated **Power netclass at 0.3 mm** and assigned it to the relevant nets, keeping the design rule checker honest about both requirements.

### External 12 MHz crystal

The RP2040 requires a stable external reference for accurate USB timing — internal RC oscillators aren't precise enough for USB 2.0 specs. 12 MHz is the standard reference for the on-chip PLLs that derive the 48 MHz USB clock and the 125 MHz system clock. Crystal load capacitors were sized based on the crystal's specified load capacitance.

### USBLC6-2SC6 ESD protection

USB connectors are physically exposed and vulnerable to electrostatic discharge from handling. The USBLC6-2SC6 provides TVS-diode ESD protection on both D+ and D− lines with low capacitance (~3 pF) that doesn't degrade USB 2.0 Full-Speed signal integrity.

### Ground via copper pour, not traces

Ground was implemented as a **full bottom-layer copper pour** rather than routed traces. This provides:
- Lowest possible impedance return paths for high-speed signals
- Better EMI behavior
- Simpler routing of everything else

---

## GPIO Assignment

| GPIO | Function |
|---|---|
| GPIO2 | D-pad Up |
| GPIO3 | D-pad Down |
| GPIO4 | D-pad Left |
| GPIO5 | D-pad Right |
| GPIO6 | A button |
| GPIO7 | B button |
| GPIO8 | C button |
| GPIO9 | Start button |
| GPIO25 | User LED |

All button inputs are active-low. Internal pull-ups must be enabled in firmware (e.g., `gpio_pull_up()` in the Pico SDK).

---

## Bill of Materials

| Ref | Qty | Component | Footprint |
|---|---|---|---|
| U1 | 1 | RP2040 microcontroller | QFN-56, 7×7 mm, 0.4 mm pitch |
| U2 | 1 | AP2112K-3.3 LDO regulator | SOT-23-5 |
| U3 | 1 | W25Q16JV 2 MB QSPI flash | SOIC-8 |
| U4 | 1 | USBLC6-2SC6 ESD protection | SOT-23-6 |
| J1 | 1 | USB-C receptacle (16-pin) | HRO TYPE-C-31-M-12 |
| J2 | 1 | 3-pin SWD header (2.54 mm) | Through-hole |
| Y1 | 1 | 12 MHz crystal | SMD 3225, 4-pin |
| SW1 | 1 | BOOTSEL button | 6 mm THT tactile |
| SW2–SW9 | 8 | Game buttons | 6 mm THT tactile |
| D1, D2 | 2 | LEDs (power, user) | 0805 |
| R1 | 1 | 10 kΩ (RUN pull-up) | 0805 |
| R2, R3 | 2 | 5.1 kΩ (CC pull-downs) | 0805 |
| R4 | 1 | 1 kΩ (BOOTSEL series) | 0805 |
| R5, R6 | 2 | 1 kΩ (LED current limit) | 0805 |
| C1, C2 | 2 | 1 µF (LDO bypass) | 0805 |
| C3 | 1 | 1 µF (DVDD bypass) | 0805 |
| C4–C9 | 6 | 100 nF (RP2040 decoupling) | 0805 |
| C10, C11 | 2 | 27 pF (crystal load) | 0805 |

See [`docs/bom.csv`](docs/bom.csv) for the full BOM. Manufacturer part numbers and supplier links will be added in v1.1.

---

## Tools Used

- **KiCad 9** — schematic capture, PCB layout, ERC/DRC verification, Gerber generation
- **Target fab house:** JLCPCB (design rules tuned for their 2-layer process)

---

## Project Structure

```
rp2040-gamepad/
├── README.md                       # This file
├── LICENSE
├── hardware/
│   ├── RP2040_GAMEPAD.kicad_pro    # KiCad project file
│   ├── RP2040_GAMEPAD.kicad_sch    # Schematic source
│   ├── RP2040_GAMEPAD.kicad_pcb    # PCB layout source
│   ├── sym-lib-table               # KiCad library tables
│   ├── fp-lib-table
│   └── fab/                        # Fabrication output
│       ├── *.gbr                   # Gerber files (9 layers)
│       ├── *.drl                   # Drill files (PTH + NPTH)
│       └── *.gbrjob                # Gerber job file
└── docs/
    ├── schematic.pdf               # Schematic as PDF
    ├── pcb_3d_render.png           # 3D render of the assembled board
    └── bom.csv                     # Bill of materials
```

---

## How to Build This Board

If you want to fabricate this design yourself:

1. **Download the fab folder** — all 9 Gerbers, 2 drill files, and the job file
2. **ZIP them together** into a single archive
3. **Upload to JLCPCB** (or any similar fab) — quote is typically $5 for 5 boards
4. **Order components** from DigiKey, Mouser, or LCSC using the BOM
5. **Assemble** — solder the QFN-56 first (hardest), then SMD ICs, then passives, then through-hole parts
6. **Flash firmware** — hold BOOTSEL while plugging into USB; the board will mount as a removable drive. Drag a `.uf2` firmware file onto it.

A firmware repository will follow in a separate project. The Pico SDK's HID examples are a good starting point.

---

## Known Limitations / Future Work

- **Hardware untested.** The board has been designed and DRC-verified but not yet fabricated or brought up. Functional verification is the next planned step.
- **BOM lacks sourced part numbers.** A v1.1 release will add manufacturer part numbers and DigiKey/Mouser/LCSC links to the BOM.
- **No silkscreen button labels.** Buttons are only labeled by reference designator (SW2–SW9). A v2 should silkscreen the actual button functions.
- **No mounting holes.** Board has no holes for enclosure mounting. A v2 should add four corner M3 mounting holes.
- **Firmware not included.** This repository contains the hardware design only.

---

## What I Learned From This Project

For full transparency on the engineering journey:

- **Datasheet interpretation matters more than CAD tools.** The hard part isn't drawing schematics — it's understanding what circuitry the chip actually needs and why.
- **Footprint verification is critical.** During final review I caught that my SWD header footprint had been set to 1.0 mm pitch when it should have been 2.54 mm — corrected before submission, but a real reminder to verify every footprint against its physical part.
- **Trace netclasses save time and prevent errors.** Setting up separate Power and Signal netclasses early made it impossible to accidentally use a thin trace for VBUS.
- **DRC catches what you miss.** I rely on it now, but it doesn't catch everything — DRC will not tell you a footprint is the wrong size.
- **3D rendering helps catch mechanical issues** that 2D layout doesn't reveal — like a component sitting too close to a connector body.


---

## About

Designed by **Karrar Nawaz** as part of a hardware portfolio targeting Hardware Validation Engineer roles. MS in Electrical Engineering.

This project was originally completed as a take-home design assignment to demonstrate end-to-end PCB design capability — from datasheet study through fabrication-ready output.
