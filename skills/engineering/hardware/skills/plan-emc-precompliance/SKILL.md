---
name: plan-emc-precompliance
description: Use when an electronic product is heading for EMC certification (FCC Part 15, CE/UKCA, CISPR 32, IEC 61000-4-x immunity) — planning emissions and immunity readiness, choosing connector protection and filters, or running in-house pre-scans — especially when the plan is to "add ferrites at the lab if it fails".
source: Henry Ott, "Electromagnetic Compatibility Engineering" (Wiley, 2009); Clayton Paul, "Introduction to Electromagnetic Compatibility" (2nd ed., 2006); CISPR 32 (multimedia equipment emissions); IEC 61000-4-2 (ESD), 61000-4-4 (EFT), 61000-4-5 (surge), 61000-4-3 and 61000-4-6 (radiated and conducted immunity); FCC 47 CFR Part 15; wedsamuel1230/embedded-engineering-skills emc-precompliance (MIT); aklofas/kicad-happy emc (MIT)
tags: [emc, emi, precompliance, esd-protection, cispr, iec-61000, hardware-design]
related: [review-pcb-signal-integrity, design-power-rail, plan-board-bring-up, design-hardware-safe-state]
---

# Plan EMC Precompliance

Identify the emissions and immunity tests your product's ports imply, design return paths, cable treatment, and connector protection before layout, and pre-scan the real product in its worst-case configuration so the accredited lab confirms rather than discovers.

## Why This Is Best Practice

**Adopted by:** Ott and Paul's EMC texts, and the application notes of every major semiconductor vendor, teach EMC as a design property set by grounding, return paths, and cable interfaces. Test houses widely recommend pre-compliance scanning because formal chamber time is expensive and failures force board respins.
**Impact:** Late EMC failures are among the most common causes of schedule slips in hardware products; fixes available after layout (ferrites, shielding cans, slowing edges in firmware) are weaker and costlier than getting return paths right on the first spin.
**Why best:** Emissions and immunity are both decided mostly by loop areas, return paths, and what happens at cable entry points. Planning by port and pre-scanning the true worst case converts a pass/fail gamble into incremental, measurable risk reduction.

Sources: Ott (2009); Paul (2006); CISPR 32; IEC 61000-4-2/-3/-4/-5/-6; FCC Part 15; wedsamuel1230/embedded-engineering-skills; aklofas/kicad-happy

## Steps

### 1. Name the standards and ports

From the target markets and product category, list the emissions standard (e.g. CISPR 32 / FCC Part 15 class A or B) and immunity tests and levels. Then list every port: power input, each cable (USB, Ethernet, sensor leads, antenna), and enclosure (plastic vs metal). Each port maps to specific tests.

### 2. Fix emissions at the source, in order of leverage

1. **Return path and loop area** — continuous ground plane, no signal crossing a plane split, minimal switcher hot loops.
2. **Cable common-mode current** — most radiated failures leave on cables; common-mode chokes or ferrites at the connector, filtered I/O, chassis bonding at the entry point.
3. **Edges and clocks** — slow edges where timing allows (series resistors, drive strength), spread-spectrum clocking, and compute which harmonic of which clock lands in a failing band.
4. **Shielding** — only after 1–3; a plastic enclosure makes cables and PCB the antennas.

### 3. Protect every external connector

| Threat | Test | First-line protection |
|---|---|---|
| ESD | IEC 61000-4-2 | TVS at the connector, low capacitance for fast data lines, shortest path to chassis/ground |
| Fast transients | IEC 61000-4-4 | Common-mode choke, TVS, keep transient currents off the MCU ground |
| Surge | IEC 61000-4-5 | MOV/GDT + TVS, series impedance, isolation where warranted |
| Conducted/radiated RF | IEC 61000-4-6 / -3 | Filtering at the connector, shielded cables, robust firmware |

Choose clamps by standoff voltage, clamping voltage at the test current, capacitance at the data rate, and energy rating.

### 4. Define immunity performance criteria

For each test, state the acceptable behavior (criterion A: normal operation; B: temporary degradation, self-recovers; C: requires reset/operator). Firmware must detect and recover from glitches (watchdog, bus recovery, state re-validation).

### 5. Pre-scan in the worst-case configuration

Near-field probes to find sources on the board, then a pre-scan with a spectrum analyzer/EMI receiver and antenna or LISN: every cable attached at maximum length, the noisiest operating mode, all radios and motors active. A pre-scan with short cables or idle firmware does not predict the lab.

### 6. Keep margin and iterate

Target several dB of margin below the limit line in pre-scans to cover measurement uncertainty between your setup and the chamber. Record each change and its measured effect.

## Rules

- EMC is designed in before layout; parts added at the lab are a last resort.
- Every external port has a defined protection and filtering strategy.
- Fix return paths and cable common-mode current before adding shielding.
- Pre-scan the true worst-case configuration.
- Pre-scan results are evidence of readiness, never a compliance claim.

## Examples

**Cable radiator:** A device failed radiated emissions at 240 MHz. Near-field probing showed the board was quiet; the emission rode the unshielded sensor cable. The source was the 48 MHz clock's 5th harmonic coupling through a ground connection with high inductance at the connector. A common-mode choke at the connector and a stitched ground pour gave a comfortable margin.

**ESD reset:** Contact ESD on a USB connector shell reset the MCU (criterion C). The TVS was placed far from the connector with a long ground trace. Moving the TVS to the connector and adding firmware USB re-enumeration achieved criterion B.

## Common Mistakes

- **Planning to fix EMC at the lab** with clip-on ferrites.
- **Pre-scanning with short cables** or an idle product.
- **Splitting ground planes** "for noise", creating return-path discontinuities.
- **TVS diodes far from the connector**, letting the ESD current cross the board.
- **Ignoring immunity** until a field failure.

## When NOT to Use

- Per-net termination and crosstalk review — use `review-pcb-signal-integrity`.
- Intentional radiator (radio) certification — needs the radio-specific standards and usually a certified module.
- Electrical safety (insulation, creepage) — separate standards such as IEC 62368-1.
