# Dual Rail Power Supply

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Hardware: CERN-OHL-W](https://img.shields.io/badge/hardware-CERN--OHL--W--v2-blue.svg)](LICENSE-hardware)

A dual-rail linear bench supply built around the **LM317 / LM337** adjustable
regulator pair. A six-position rotary switch selects **±3.3 V / 5 V / 9 V /
12 V / 15 V**, plus a sixth position for **unregulated ~24 V**. The banana jacks
on the right supply the positive rail, those on the left the negative rail, and
both share a common ground.

![Dual rail power supply — board](docs/images/board_front.jpeg)

## Features

- Six-position selection knob
- Positive / negative 3.3 V, 5 V, 9 V, 12 V, 15 V
- Maximum supply current 1.5 A
- Load regulation < 100 mV
- 230 VAC mains input

## Repository layout

```
hardware/    bill of materials (and fab outputs, if a PCB is ever laid out)
docs/        schematic, datasheets, board + enclosure photos, measurements
```

## Safety

This unit is powered directly from **230 VAC mains**. Line voltage is present on
the input side of the transformer, the fuse, and the switch. Build and service
it only if you are competent with mains wiring: keep the primary side fully
enclosed and insulated, verify the fuse is fitted, and never work on it while
plugged in. Treat the mains section with the respect it deserves.

## Hardware

Key components (full list in [hardware/bom.csv](hardware/bom.csv)):

| Ref | Qty | Part | Value |
|-----|-----|------|-------|
| U1 | 1 | LM317 | Adjustable positive regulator |
| U2 | 1 | LM337 | Adjustable negative regulator |
| T1 | 1 | Transformer | 230 V / 2×15 V, 1 A, 30 VA |
| BR1 | 1 | Bridge rectifier | Full-bridge |
| C1–C4 | 4 | Electrolytic | 3300 µF / 35 V |
| C5–C6 | 2 | Electrolytic | 10 µF / 50 V |
| C7–C8 | 2 | Capacitor | 1 µF / 50 V |
| D1–D4 | 4 | Diode | 1N4007 |
| SW1 | 1 | Rotary switch | 6-position |
| F1 | 1 | Fuse | 1 A |

Regulator datasheets: [LM317](docs/datasheets/lm317_datasheet.pdf) ·
[LM337](docs/datasheets/lm337_datasheet.pdf)

### Schematic

![Schematic](docs/images/schematic.png)

Full-resolution vector: [docs/schematic.pdf](docs/schematic.pdf)

### Board

| Front | Back |
|-------|------|
| ![Board front](docs/images/board_front.jpeg) | ![Board back](docs/images/board_back.jpeg) |

### Enclosure

**Front panel**

| Outside | Inside |
|---------|--------|
| ![Front cover outside](docs/images/front_cover_outside.jpeg) | ![Front cover inside](docs/images/front_cover_inside.jpeg) |

**Back panel**

| Outside | Inside |
|---------|--------|
| ![Back cover outside](docs/images/back_cover_outside.jpeg) | ![Back cover inside](docs/images/back_cover_inside.jpeg) |

## Usage

Select a rail voltage with the rotary switch:

| Position | Output |
|----------|--------|
| 1 | ±3.3 V |
| 2 | ±5 V |
| 3 | ±9 V |
| 4 | ±12 V |
| 5 | ±15 V |
| 6 | Rectified, unregulated (~24 V) |

Right-hand banana jacks = positive rail, left-hand = negative rail, shared
common ground.

### Finished unit

| Front | Back | Internals |
|-------|------|-----------|
| ![front](docs/images/unit_front.jpeg) | ![back](docs/images/unit_back.jpeg) | ![internals](docs/images/unit_internals.jpeg) |

## Measurements

Scope captures of each regulated output:

| 3.3 V | 5 V | 9 V |
|-------|-----|-----|
| ![3v3](docs/images/measurement_3v3.jpeg) | ![5v](docs/images/measurement_5v.jpeg) | ![9v](docs/images/measurement_9v.jpeg) |

| 12 V | 15 V | 24 V |
|------|------|------|
| ![12v](docs/images/measurement_12v.jpeg) | ![15v](docs/images/measurement_15v.jpeg) | ![24v](docs/images/measurement_24v.jpeg) |

## Troubleshooting

**Symptom:** the negative rail sags under load.
**Cause / fix:** a counterfeit LM337 — swap it for a genuine part. Fake
negative regulators are common and often can't hold regulation at rated current.

## License

- **Documentation & design:** MIT — see [LICENSE](LICENSE)
- **Hardware** (schematic, layout): CERN-OHL-W v2 — see [LICENSE-hardware](LICENSE-hardware)
- **Media** (photos, rendered schematic): CC-BY-4.0 — see [docs/LICENSE](docs/LICENSE)
