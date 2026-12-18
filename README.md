# Precision ADC Front End

A 4-layer, 24-bit voltage measurement board. Two **OPA2387** zero-drift op-amps buffer a differential input, an RC filter band-limits it, and an **ADS1220** delta-sigma ADC digitizes it against an external **REF5025** 2.5 V reference. A host MCU reads it over SPI.

Designed in **KiCad 10**.

![3D render](docs/images/render-iso.png)

| | |
|---|---|
| **Status** | Design complete (schematic, layout, fab outputs). Not yet ordered. |
| **Board** | 51.5 x 27 mm, 4 layers, 1.6 mm FR-4, 28 parts |
| **Input** | Differential, ±2.5 V full scale (gain 1). Each input must stay between 0 V and 3.3 V. Tie IN- to GND for a single-ended 0 to 2.5 V input. |
| **Resolution** | 24-bit, up to 2000 samples/s, 50/60 Hz rejection at 20 samples/s |
| **Power** | 5 V from the host header |
| **Interface** | SPI (mode 1) + DRDY on an 8-pin header |
| **Checks** | ERC 0 errors. DRC 0 errors, 0 warnings, 0 unconnected. Schematic and PCB netlists match. |
| **Schematic** | [docs/schematic.pdf](docs/schematic.pdf) |
| **3D model** | [docs/board.glb](docs/board.glb) |
| **Fab files** | [fab/Precision-ADC-Frontend-gerbers.zip](fab/Precision-ADC-Frontend-gerbers.zip) (Gerbers + drill, also unzipped in [fab/gerbers/](fab/gerbers/)) |

## Firmware note: input mux is 0110, not 0000

To keep the analog pair on the top layer with no crossing, the buffered IN+ signal lands on the ADC's **AIN1** pin and IN- lands on **AIN0** (the schematic net names AIN0/AIN1 follow the filter side, not the chip pins). Set the ADS1220 **MUX[3:0] = 0110** (AINP = AIN1, AINN = AIN0) so a positive input reads positive. With the default 0000 every reading comes out with the wrong sign.

Suggested register 0 for this board: `0x61` (MUX 0110, gain 1, PGA bypassed).

## Block diagram

```
 J2 screw terminal       10k + BAV199          OPA2387        1k / 47n / 4.7n        ADS1220
 IN+ ─────────────► [series R + clamps] ─► [follower A] ─► [RC filter] ─► AIN1 pin ─┐
 IN- ─────────────► [series R + clamps] ─► [follower B] ─► [RC filter] ─► AIN0 pin ─┤
                                                                                     │  SPI + DRDY
 J3 spare input: AIN2 / AIN3 / GND ──────────────────────────────────────────────────┤ ──────────► J1
                                                                                     │
 REF5025 (2.5 V) ─────────────────────────────────────────────────── REFP0 / REFN0 ──┘

 J1 +5 V ─► LP5907 3.3 V LDO ─► +3.3VA (AVDD, op-amps, reference)
                              └► ferrite bead ─► +3V3 (DVDD)
```

## Design decisions

**ADS1220, PGA bypassed.** A delta-sigma ADC samples very fast at low resolution, then a digital filter averages down to a slow, very precise result. At 20 samples/s it rejects 50 Hz and 60 Hz mains hum at the same time. The PGA is bypassed (gain 1 to 4) so the input range reaches the full ±2.5 V and the input common mode can go rail to rail. The catch is that with the PGA bypassed the ADC inputs are switched capacitors, which is why the buffer exists.

**OPA2387 buffers.** With the PGA bypassed, each conversion pulls small charge kicks from whatever drives the input. A high-impedance source would droop and read low. The followers give the ADC a stiff, low-impedance drive. The OPA2387 is zero-drift (offset of a few µV that barely moves with temperature, almost no 1/f noise) and rail-to-rail in and out on a single 3.3 V supply. KiCad has no OPA2387 symbol, so the pin-compatible OPA2333 symbol is used with the value changed.

**Input protection.** 10 kΩ series resistors (R1, R2) and BAV199DW low-leakage diode clamps to +3.3VA and GND (D1). If the input goes past a rail, the diode conducts and the resistor limits the current, so the op-amp inputs never see more than a diode drop outside the rails. The BAV199 is chosen for its picoamp-level leakage, so the clamps don't add error on a precision input.

**RC filter (R3/R4 1 kΩ, C9 47 nF differential, C10/C11 4.7 nF common-mode, all C0G).** The digital filter can't remove noise near the modulator's sampling frequency, because it aliases back down. The differential cutoff is about 1.6 kHz and the common-mode cutoff about 34 kHz. The differential cap is 10x the common-mode caps so that mismatch between C10 and C11 doesn't turn common-mode noise into a differential error. The caps also supply the ADC's sampling charge. C0G is used because its capacitance doesn't change with voltage or temperature.

**REF5025 external reference.** Every reading is input divided by reference, so reference drift shows up directly in the result. The REF5025 is a low-noise reference with single-digit ppm/°C drift, much tighter than the ADC's internal 2.048 V. It runs from +3.3VA (it needs 2.7 V minimum). C7 on the NR pin filters its noise, and C6 is the 10 µF output cap from the datasheet's typical application.

**Power.** One LP5907 low-noise LDO makes 3.3 V from the host's 5 V. The analog rail (+3.3VA) feeds AVDD, the op-amps and the reference. The digital rail (+3V3, DVDD) comes off the same LDO through a ferrite bead (FB1), so digital switching current is kept out of the analog rail. Every IC has a 0.1 µF cap right at its supply pin.

**4-layer stackup.**

| Layer | Use |
|---|---|
| F.Cu | Components and signal routing (whole analog path) |
| In1.Cu | Solid GND plane, unbroken under the whole board |
| In2.Cu | +3.3VA power plane |
| B.Cu | A few short jumps (CS, SCLK, +3V3). The whole analog path stays on F.Cu with no vias. |

The ground plane is one piece, not split. Analog parts sit on the input side and the SPI header and digital rail sit on the other, with the ADC straddling the boundary. Return current follows the path right under its trace, so as long as digital traces never route through the analog area, digital return current stays out of it too. The +3.3VA plane gives every analog supply pin a short via to power.

**Rules.** 0.2 mm clearance, 0.25 mm default tracks, 0.4 mm for power nets (+5V, +3.3VA, +3V3, VREF), 0.6/0.3 mm vias.

## Connectors

| J1 (host, 8-pin 2.54 mm) | | J2 (screw terminal) | | J3 (spare, 3-pin) | |
|---|---|---|---|---|---|
| 1 | +5V | 1 | IN+ | 1 | AIN2 |
| 2 | GND | 2 | IN- | 2 | AIN3 |
| 3 | SCLK | 3 | GND | 3 | GND |
| 4 | DIN | | | | |
| 5 | DOUT | | | | |
| 6 | CS (10k pull-up) | | | | |
| 7 | DRDY | | | | |
| 8 | GND | | | | |

AIN2/AIN3 on J3 go straight to the ADC with no buffer, filter or protection. Use them only with low-impedance sources inside 0 to 3.3 V, or with the PGA enabled.

## Renders

| Top | Bottom |
|---|---|
| ![Top](docs/images/render-top.png) | ![Bottom](docs/images/render-bottom.png) |

![Schematic](docs/images/schematic.png)

## Testing plan

- Short IN+ to IN- to GND and log readings to measure the noise floor (µV RMS).
- Apply a known voltage to check gain and offset.
- Log for an hour to see drift.

## Repo layout

```
hardware/   KiCad project (.kicad_pro, .kicad_sch, .kicad_pcb) + rayan_parts library
docs/       schematic PDF and PNG, renders, 3D model (board.glb)
fab/        Gerber + drill files and zip
firmware/   host MCU code to read the ADS1220 over SPI (to do)
sim/        LTspice files for the buffer and RC filter (to do)
```

## References

- [ADS1220 datasheet (TI SBAS501)](https://www.ti.com/lit/gpn/ads1220)
- [OPA2387 datasheet](https://www.ti.com/lit/gpn/opa2387)
- [REF5025 datasheet](https://www.ti.com/lit/gpn/ref5025)
- [LP5907 datasheet](https://www.ti.com/lit/gpn/lp5907)
