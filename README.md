# DemonEye

A small RGBW accent light for the headlamps of a 2024 Toyota GR86, controlled by WLED. Three RGBW LEDs work as one light source, on a single-layer aluminium board with a heatsink on the back. Designed in KiCad for assembly by JLCPCB.

It can sit in the data line ahead of the matching DRL board: it takes WLED data in and passes it on.

**Status:** v0.5.5.6. The design checks are clean, but this version has not been built or tested. See [before ordering](#before-ordering).

## Specifications

| | |
|---|---|
| LEDs | 3x QLSP06RGBXWAJ (RGBW, 3 x 3 mm), in series for each colour |
| LED controller | WS2814F, one pixel |
| LED drivers | 4x BCR421UFDQ constant-current, one per colour |
| LED current | About 85 mA per colour (estimated; see [LED current](#led-current)) |
| Regulator | 3PEAK TPL8051Q, set to 12.0 V, 450 mA maximum |
| Input | Vehicle 12 V |
| Input current | About 0.37 A with all colours on, 0.09 A with white only |
| Size | 16 x 35.2 mm, 1.6 mm aluminium, one copper layer |
| Heatsink | 20 x 14 x 6 mm aluminium, 7 fins |

## Connector

CN1 is a 6-pin, 1.25 mm PicoBlade-style header (HC-1.25-6PWT, LCSC C2845383). The footprint also matches Molex 53261-0671.

| Pin | Signal | Notes |
|---|---|---|
| 1 | SRH | Headlight-on signal. High turns the LEDs off |
| 2 | +V_BAT | Vehicle 12 V |
| 3 | GND | |
| 4 | D_OUT | Data to the next board |
| 5 | GND | |
| 6 | D_IN | Data from WLED or the previous board |

## How it works

```
+V_BAT --> D5 --> TPL8051Q (12 V) --> Q5 --> LED1 --> LED2 --> LED3 --> BCR421 --> GND
                                       ^                                   ^
                                      SRH                               WS2814F
```

- **Reverse polarity:** D5, a Schottky diode in the input line.
- **Surges:** D1 on the 12 V supply and D2 on SRH. D3 and D4 protect the data lines from static.
- **Headlight cut-off:** Q5 switches the LED supply off when SRH is high. D6 and R11 protect its gate.
- **Dimming:** the WS2814F switches each driver through a small P-channel FET (Q1-Q4).
- **Low battery:** with the engine off (about 12.1 V), the regulator can no longer hold 12 V and its output drops to about 11 V. The LEDs may dim slightly.

### Colour order

The WS2814F outputs are not wired to the colours they are named after:

| WS2814F output | LED colour | Driver |
|---|---|---|
| OUTW (pin 8) | Red | U3 |
| OUTR (pin 1) | White | U6 |
| OUTG (pin 2) | Blue | U5 |
| OUTB (pin 3) | Green | U4 |

By the design notes, this chip takes its data in the order W, R, G, B, so WLED must send **red, white, blue, green**.

## Test points

Bare pads, 0.6 x 0.4 mm. Use a fine probe tip, because the gap between neighbouring pads is only 0.4 mm.

| Location | White | Blue | Green | Red |
|---|---|---|---|---|
| Between LED1 and LED2 | TP1 | TP2 | TP3 | TP4 |
| Between LED2 and LED3 | TP5 | TP6 | TP7 | TP8 |
| Driver side of LED3 | TP9 | TP10 | TP11 | TP12 |

## LED current

Each colour's current is set by a 10 ohm resistor (R4-R7). The BCR421 datasheet curve gives about 85 mA.

That curve was measured with 3.3 V on the driver's enable pin. This board applies 12 V, which is within the 18 V limit but may raise the current to about 100 mA. All four colours would then draw about 427 mA, close to the regulator's 450 mA maximum. Measure this on the first board.

**R4-R7 are over their power rating.** They are 0201 parts rated for 50 mW:

| Condition | Power in each resistor |
|---|---|
| 85 mA (expected) | About 59 mW |
| 100 mA | About 82 mW |
| 0.95 V across the resistor (datasheet typical at 10 mA) | About 90 mW |

Options, best first:

1. One 10 ohm resistor rated for at least 0.125 W, such as a high-power 0402.
2. Two 20 ohm 0201 resistors in parallel, which halves the power in each to about 30-45 mW.

## Heat

**Full brightness is not sustainable in a hot headlamp.** The limit is total board heat, because the LED datasheet allows no current above an 85 °C board temperature.

At 14.1 V, all four colours at 100% make about 4.6 W of heat, and white only makes about 1.2 W.

Estimated highest continuous brightness, with the heatsink fitted and still air around it:

| Air temperature | White only | All colours |
|---|---|---|
| 70 °C | 32% (23-41) | 8% (6-10) |
| 50 °C | 74% (53-96) | 19% (14-24) |
| 25 °C | 100% (91-100) | 32% (23-42) |

These are hand estimates and have not been measured.

- **Set a brightness limit in WLED**, and make sure it survives a reset. The board has no temperature sensor, and the regulator only shuts itself down at about 175 °C, far above the LED limit.
- **Mounting:** the LEDs point down and the heatsink is on top, which suits its fins. Leave about 10 mm of free space above them if possible.
- **Attachment:** use thermal adhesive so vibration cannot shake the heatsink loose.
- **Other parts:** with the board at 85 °C, the regulator, LED drivers and D5 are all estimated to stay within their limits.

### Testing past these limits

Test on the bench, not in the headlamp: the board can get hot enough to damage the plastic housing.

- Do not leave it running unattended.
- Fix a temperature probe to the board next to the LEDs.
- Use a bench supply with its current limit set to about 0.5 A.
- Raise the brightness in steps, and let the temperature settle at each one.
- Record the temperature, current and brightness at each step. A permanent drop in brightness or a colour shift is an early sign of LED damage.

## Board notes

- **No vias.** This is a single-layer aluminium board, so holes are not plated. Copper at the edge of a hole could also short to the metal core.
- **H1** is a non-plated 2.55 mm screw hole with a bare ground ring, which connects the screw to ground.
- **U2 and D5** use footprints made for this project. Do not replace them with the library versions: U2 would lose the ground connection on its centre pad.
- The LED and WS2814F 3D models are scaled look-alikes. Do not rely on them for exact heights.

## Before ordering

- [ ] Replace R4-R7 with parts that can handle the power
- [ ] Regenerate the Gerbers, BOM and placement file. The ones in `jlcpcb/production_files/` are from an older version. **Do not order from them**

### To verify on the first board

- [ ] LED current for each colour, and total input current
- [ ] Regulator output with all colours on, at 12.1 V and 14.1 V in
- [ ] Board temperature against brightness
- [ ] LEDs turn off when SRH is high
- [ ] Colour order in WLED, with the DRL board connected after this one

## Version history

| Version | Notes |
|---|---|
| v0.4.1.3 | Ordered June 2026. Failed design; do not use |
| v0.5.5.5 | Redesign, July 2026. Not known to have been ordered |
| v0.5.5.6 | Test points, screw hole and footprint fixes, converted to KiCad 10 |

## Files

| Path | Contents |
|---|---|
| `DemonEye.kicad_pro` | KiCad 10 project; open this one |
| `DemonEye.kicad_sch` | Schematic |
| `DemonEye.kicad_pcb` | Board |
| `DemonEye_Footprints.pretty/` | Footprints made for this project |
| `GR86_Lighting_Boards_Design_Summary.md` | Detailed design notes for this board and the DRL, July 2026. Where they differ from this README, use the README; for example, they describe an older regulator |
| `jlcpcb/production_files/` | Manufacturing files (out of date) |

## License

Copyright (c) 2026 Robert Kean

This source describes Open Hardware and is licensed under the CERN Open Hardware Licence Version 2 - Weakly Reciprocal (CERN-OHL-W v2). You may use, modify and distribute it, and make products from it, under the terms of that licence. See [LICENSE](LICENSE) for the full text.

This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. See the licence for the applicable conditions.

SPDX-License-Identifier: `CERN-OHL-W-2.0`

Source location: <https://github.com/rhkean/kicad_DemonEye>

This project is not affiliated with or endorsed by Toyota.
