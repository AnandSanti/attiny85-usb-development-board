# ATtiny85 USB Development Board

A compact USB-connectable development board built around the **ATtiny85** (marked ATtiny25-20S in the schematic footprint) using **V-USB** software USB. The board is a USB-stick form factor that plugs directly into a host port, similar in concept to a Digispark.

USB signalling is handled in firmware on `PB3` (D+) and `PB4` (D-), with two 3.6 V zener diodes clamping the data lines to USB-compliant 3.3 V logic levels and 68 Ω series resistors for line impedance.

<p align="center">
  <img src="docs/pcb-3d.png" width="640" alt="3D render of the assembled board">
</p>

## Features

- ATtiny85 (SOIC-8) microcontroller
- Native USB-A edge connector (software USB via V-USB)
- Onboard status LED on `PB1`
- Two ISP/GPIO breakout headers (`J1`, `J2` — 1x04)
- 3.6 V zener line-clamping + 68 Ω series resistors on D+/D-
- 1.5 kΩ pull-up (`R4`) on D- for low-speed USB device detection

## Schematic

<p align="center">
  <img src="docs/schematic.png" width="720" alt="Schematic">
</p>

| Ref | Value | Purpose |
|-----|-------|---------|
| U1 | ATtiny85 | MCU |
| U2 | USB-A | Host connector |
| C1 | 100 nF | VCC decoupling |
| R1, R2 | 68 Ω | USB D+/D- series resistors |
| R3 | 330 Ω | LED current limit |
| R4 | 1.5 kΩ | D- pull-up (USB device detect) |
| D1, D3 | 3V6 zener | D+/D- level clamp to 3.3 V |
| D2 | LED | Status indicator |
| J1, J2 | 1x04 header | ISP / GPIO breakout |

## PCB

<p align="center">
  <img src="docs/pcb-layout.png" width="640" alt="PCB layout">
</p>

Single/double-layer board designed in KiCad 9.0. See [`hardware/`](hardware/) for source files and [`fabrication/`](fabrication/) for manufacturing outputs.

## Repository layout

```
attiny85-usb/
├── hardware/       KiCad source (.kicad_sch, .kicad_pcb, .kicad_pro, libraries)
├── fabrication/    Gerbers, drill files, BOM, pick-and-place (generated output)
├── firmware/       V-USB firmware source
├── docs/           Schematic, layout, and 3D render images
├── .gitignore
├── LICENSE
└── README.md
```

## Programming

The ATtiny85 has no bootloader by default. Flash the V-USB firmware over ISP using the `J1`/`J2` header with a programmer such as USBasp or an Arduino-as-ISP.

Fuse settings must enable the correct clock source for V-USB timing (typically 16.5 MHz using the internal PLL/oscillator with calibration). Verify against your V-USB configuration before flashing.

## Building the hardware

1. Open `hardware/ATtiny_85_USB.kicad_pro` in KiCad 9.0 or later.
2. Regenerate fabrication outputs into `fabrication/` if you modify the design.

## License

Hardware is released under [CERN-OHL-P v2](LICENSE). See the LICENSE file for details.

## Acknowledgements

USB stack based on [V-USB](https://www.obdev.at/products/vusb/index.html) by Objective Development.
