# SimonDuino

**The SimonDuino Colour Match Game** is a PCB take on the classic Simon colour-matching electronic game, built around an ATmega328P. It's loosely based on the Arduino Nano layout, so it works straight from the Arduino IDE, and since every usual Arduino pin is broken out to headers, it doubles as a fully working ATmega328P Arduino board.

This project was done as part of the *Crash Course Electronics* class in **Andre LaMothe's Arduino and Microcontroller Development course on Udemy. View full project here:** https://workspace.circuitmaker.com/Projects/Details/YusufAtolagbe/yusufsimonduino.

---

## Preview

### 3D render

[![SimonDuino 3D render](images/pcb-3d.png)](images/pcb-3d.png)

*Click the image to open it full size.*

### PCB layout (2D)

[![SimonDuino PCB 2D layout](images/pcb-2d.png)](images/pcb-2d.png)

### Schematic

[![SimonDuino schematic](images/schematic.png)](docs/simonduino-schematic.pdf)

*Click the preview to open the full-resolution schematic PDF.*

---

## Quick links

| What | Where |
|------|-------|
| Full schematic (PDF) | [docs/simonduino-schematic.pdf](docs/simonduino-schematic.pdf) |
| 3D render (full size) | [images/pcb-3d.png](images/pcb-3d.png) |
| PCB layout, 2D (full size) | [images/pcb-2d.png](images/pcb-2d.png) |
| Components list | [Components](#components) |

---

## About the design

This is a more advanced design that eases you into **SMT (surface mount technology)**, using 0805 passives, SOICs and large QFPs.

### Features

- **MCU:** ATmega328P (ATMEGA328P-AU, TQFP-32) with a 16 MHz crystal
- **Power:** battery powered, with an LDO 5V regulator (MIC5219-5.0) and a power indicator LED
- **USB to serial:** FTDI FT231XS-R bridge on a USB mini-B port, with RX and TX indicator LEDs
- **Sound:** IS31AP4991A 1.1 W BTL audio amplifier driving a 2-pin speaker header
- **User I/O:** eight push buttons (Red, Green, Blue, Yellow, Start, Last, Longest, Aux), a difficulty switch, and four colour LEDs (Red, Green, Yellow, Blue)
- **GPIO multiplexing:** the player buttons go through an SN74HC148 priority encoder, so eight buttons only use 3 bits plus a group-select line
- **Programming:** Atmel ICSP header, plus the FTDI bridge with auto-reset for the Arduino bootloader
- **Arduino compatible:** Nano-style pin headers export all the usual Arduino IO pins (D0 to D13, A0 to A7, 5V, 3.3V, GND, VBAT, AREF, RESET)

### Circuit blocks

| Block | Main parts |
|-------|------------|
| Power supply | Battery connector, PMEG3030EP Schottky diode, on/off switch, MIC5219-5.0 LDO, power LED |
| Processing | ATmega328P, 16 MHz crystal, reset button, decoupling, ferrite bead on analog supply |
| USB-serial | USB mini-B, fuse, ferrite bead, FT231XS-R, RX/TX LEDs |
| Player input | 8 tactile buttons, SN74HC148 priority encoder, pull-up resistors |
| Display | 4 LEDs (Red, Green, Yellow, Blue) with current-limiting resistors |
| Audio | IS31AP4991A amplifier, gain set by Rf/Rin, speaker header |
| Headers | Arduino Nano-style pin headers, ICSP port |

---

## Components

| Part | Qty |
|------|-----|
| BLM21AG102SN1D (ferrite bead) | 2 |
| Bourns MF-MSMF050-2 (resettable fuse) | 1 |
| Capacitor 0805 (2012) MLCC | 24 |
| Cree C503B-GCN-CY0C0791 | 4 |
| E-Switch EG1218 | 2 |
| FTDI FT231XS-R | 1 |
| Harwin M20-9980346 | 1 |
| ISSI IS31AP4991A-GRLS2-TR | 1 |
| Keystone Electronics 1294 | 1 |
| Kingbright APT2012EC | 1 |
| Kingbright APT2012SGC | 3 |
| Microchip ATMEGA328P-AU | 1 |
| Microchip MIC5219-5.0YM5-TR | 1 |
| NXP PMEG3030EP,115 | 2 |
| Panasonic ERJ-6ENF1001V | 25 |
| Panasonic EVQ-21405R | 9 |
| TI SN74HC148DR | 1 |
| Samtec TSW-102-22-L-S-RA | 1 |
| TXC 9B-16.000MEEJ-B (16 MHz crystal) | 1 |

Prices and availability for each part can be checked on [Octopart](https://octopart.com).

---

## Repository structure

```
simonduino/
├── README.md
├── docs/
│   └── simonduino-schematic.pdf
└── images/
    ├── pcb-2d.png
    ├── pcb-3d.png
    └── schematic.png
```

---

## Getting started

1. Open the [schematic PDF](docs/simonduino-schematic.pdf) to see the full circuit.
2. Order the parts from the [Components](#components) list.
3. Solder the board. The 0805 passives are a good first step into SMT before moving on to the SOIC and QFP parts.
4. Connect over USB mini-B, pick **Arduino Nano** (or ATmega328P) as the board in the Arduino IDE, and upload your sketch.

---

## Credits

- Course: [Arduino and Microcontroller Development](https://www.udemy.com/) (Crash Course Electronics) by **Andre LaMothe** on Udemy
- Inspired by the classic Simon electronic game
- Schematic drawn in Altium

## License

Add your preferred license here (MIT is a common choice for hardware and code projects).
