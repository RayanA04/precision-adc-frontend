# Precision ADC Front End

A 4-layer, 24-bit measurement board. An **OPA2387** zero-drift op-amp buffers the input, an RC filter band-limits it, and an **ADS1220** delta-sigma ADC digitizes it against an external **REF5025** 2.5 V reference.

Designed in **KiCad 10**.

| | |
|---|---|
| **Status** | In design. Requirements and block diagram stage. No schematic yet. |
| **Schematic** | (not yet) `docs/schematic.pdf` |
| **Fab files** | (not yet) [fab/](fab/) |

## Planned features

- ADS1220: 24-bit delta-sigma, PGA gain 1 to 128, up to 2000 samples/s, simultaneous 50/60 Hz rejection at 20 samples/s, SPI
- OPA2387 dual op-amp buffer (zero-drift, rail-to-rail in and out)
- Differential RC anti-alias filter at the ADC inputs
- REF5025 2.5 V precision reference
- One unbroken ground plane, analog and digital sections separated by placement
- SPI header to a host MCU

## Block diagram (planned)

```
 Input connector --> [protection] --> [OPA2387 buffer] --> [RC filter] --> ADS1220 AIN
                                                                            |
                                         REF5025 (2.5 V) --> REFP0/REFN0 ---|
                                                                            |
                                         ADS1220 ==SPI + DRDY==> host header
 Power in --> [quiet analog supply] --> AVDD, op-amp, REF5025
          --> [digital supply]      --> DVDD
```

## Start here

Open `hardware/Precision-ADC-Frontend.kicad_pro` in KiCad 10. The project already has:

- an empty schematic and an empty PCB, with the title block filled in
- a **4-layer stackup** (F.Cu, In1.Cu, In2.Cu, B.Cu, 1.6 mm FR-4). Deciding what each inner layer carries (ground, power, signals) is one of the design questions below.
- a project-specific library, `rayan_parts`, for any symbol or footprint you have to draw yourself (same setup as the 433 MHz board)

The files were written in an older KiCad format so they open in any recent version. KiCad 10 upgrades them the first time you save.

## Key parts and why

**ADS1220.** A delta-sigma ADC trades speed for resolution: it samples very fast at low resolution, then a digital filter averages that down to a slow, very precise result. At 20 samples/s the filter rejects 50 Hz and 60 Hz mains hum at the same time, which is most of the noise in a real lab. The built-in PGA lets one board measure tiny signals (strain gauges, thermocouples) and larger ones.

**REF5025 instead of the internal reference.** Every ADC reading is a ratio of input to reference, so any reference error or drift shows up directly in the result. The internal 2.048 V reference drifts about 5 ppm/°C typical. The REF5025 is a dedicated low-noise reference with a tighter, guaranteed drift spec. It needs at least 2.7 V in (0.2 V above its output), so check its supply headroom.

**OPA2387 buffer.** It is zero-drift (chopper-stabilized), so its offset is a few microvolts and barely moves with temperature, and it has almost no low-frequency (1/f) noise. That matters at DC, where precision measurements live. Rail-to-rail input and output lets it work on a single 3.3 V or 5 V supply.

**RC anti-alias filter.** The delta-sigma's digital filter already removes most out-of-band noise, but it can't remove noise near the modulator's sampling frequency, which aliases back down. A simple RC filter handles that. It also absorbs the small current kicks from the ADC's sampling capacitor so they don't disturb the op-amp. The usual form is a differential capacitor across the inputs plus two smaller common-mode capacitors to ground, all C0G type.

## Grounding plan

One unbroken ground plane under the whole board. The analog parts (input, op-amp, filter, reference, ADC analog side) sit together on one side, the digital parts (SPI header, digital supply) on the other, with the ADC straddling the boundary. Return currents follow the path of least impedance directly under their traces, so if digital traces never route through the analog area, digital return current never flows there either. No split.

## Open design questions

- **What is the board measuring?** A load cell, RTD, thermocouple, or general ±voltage input? This decides the input connector, protection, gain and whether excitation is needed. Decide this first.
- **Does the external buffer add value?** With the PGA enabled, the ADS1220's inputs are already high impedance. The buffer earns its place when the PGA is bypassed (gain 1 to 4, where the inputs are switched capacitors) or when the source is very high impedance. Work out which case this board is in.
- With the PGA enabled, the input common-mode voltage has limits that depend on gain. Check them in the datasheet for your input range.
- RC filter values: pick a cutoff, then check that the resistor doesn't add too much noise and that the op-amp is stable driving the capacitor.
- AVDD at 3.3 V or 5 V? The reference must be no larger than AVDD minus AVSS, and the REF5025 needs 2.7 V or more.
- Is 4 layers justified? (A solid ground plane right under the analog parts is the usual reason.)
- How will you test it? Shorted-input noise, a known reference voltage, and a long log of readings.

## Repo layout

```
hardware/   KiCad project (.kicad_pro, .kicad_sch, .kicad_pcb) + rayan_parts library
sim/        LTspice/TINA files for the buffer and RC filter
docs/       schematic PDF, renders, noise measurements
fab/        Gerber + drill zip
firmware/   host MCU code to read the ADS1220 over SPI
```

## References

- [ADS1220 datasheet (TI SBAS501)](https://www.ti.com/lit/gpn/ads1220)
- [REF5025 product page (TI)](https://www.ti.com/product/REF5025)
- OPA2387 datasheet (TI)
