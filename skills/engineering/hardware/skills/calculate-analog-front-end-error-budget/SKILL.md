---
name: calculate-analog-front-end-error-budget
description: Use when designing or reviewing the analog chain between a sensor and an ADC — bridge, RTD, thermocouple, shunt, photodiode — choosing amplifiers, references, and ADC resolution, or when a design misses its accuracy target and the proposed fix is "use a higher-resolution ADC".
source: Analog Devices, "A Designer's Guide to Instrumentation Amplifiers" (Kitchin & Counts, 3rd ed., 2006); Analog Devices, "Linear Circuit Design Handbook" (Zumbahlen, 2008) — error budgets and sensor signal conditioning; Texas Instruments, "Analog Engineer's Pocket Reference" (Kay & Claypool); Horowitz & Hill, "The Art of Electronics" (3rd ed., 2015), ch. 5 and 8; JCGM 100:2008 (GUM) — combining uncertainty components; wedsamuel1230/embedded-engineering-skills analog-front-end-design (MIT)
tags: [analog-design, error-budget, instrumentation-amplifier, adc, precision-measurement, sensor-interface]
related: [design-sensor-calibration, calculate-measurement-uncertainty, design-power-rail, review-pcb-signal-integrity]
---

# Calculate Analog Front End Error Budget

Write the signal chain stage by stage, refer every error source — offset, gain error, drift, noise, CMRR, reference, quantization — to the input in the same units, combine them, and spend design effort only on the dominant term.

## Why This Is Best Practice

**Adopted by:** Error budgeting is the standard method in ADI's and TI's precision design guides (instrumentation amplifier guide, Linear Circuit Design Handbook, Analog Engineer's Pocket Reference) and in Horowitz & Hill; the GUM provides the rule for combining independent components.
**Impact:** Designs that skip the budget routinely buy expensive ADCs while a cheap reference's drift or a bridge's common-mode rejection dominates the error. Unbudgeted designs miss accuracy targets only after boards are built.
**Why best:** Referring all errors to the input makes them comparable and exposes the one term that matters. It also distinguishes errors calibration can remove (initial offset and gain) from those it cannot (drift, noise, nonlinearity).

Sources: Kitchin & Counts (2006); Zumbahlen (2008); TI Analog Engineer's Pocket Reference; Horowitz & Hill (2015); JCGM 100:2008

## Steps

### 1. Write the chain and the target

`sensor → excitation → amplifier/PGA → filter → ADC ← reference`. For each stage record gain, input/output range, source impedance, bandwidth. State the target: total error at the input (e.g. ±0.5 °C, ±0.1% FS) over temperature range and lifetime, and the measurement bandwidth.

### 2. Pick topology by sensor

- Resistive bridge (strain, pressure): instrumentation amplifier or delta-sigma ADC with PGA; **ratiometric** excitation and reference so excitation drift cancels.
- RTD: ratiometric 3- or 4-wire measurement; limit excitation current to keep self-heating small.
- Thermocouple: low-drift in-amp, cold-junction compensation, input bias current return path.
- Shunt: current-sense amplifier with common-mode range for the shunt location; Kelvin connections.
- Photodiode/high impedance: transimpedance or electrometer buffer, guarding.

### 3. List every error source per stage

Sensor tolerance and nonlinearity; excitation/reference initial error and drift (ppm/°C); amplifier offset, offset drift, gain error, gain drift, bias current × source impedance, CMRR × common-mode voltage, noise density × √bandwidth (plus 1/f noise in the band); resistor tolerance and tempco mismatch; ADC offset, gain, INL, noise, and quantization (LSB/√12).

### 4. Refer to input and combine

Convert each term to input-referred units at the worst-case temperature. Separate:
- **Calibratable** (initial offset and gain) — removed by calibration, leaving calibration residual.
- **Non-calibratable** (drift over temperature, noise, nonlinearity, long-term drift).
Report both a worst-case sum and a root-sum-square (independent terms) total.

### 5. Attack the dominant term

Rank terms by share of the total. If ADC quantization dominates, a better ADC helps; if reference drift dominates, go ratiometric or use a better reference; if CMRR dominates, change topology or the in-amp; if noise dominates, reduce bandwidth or average. Re-run the budget after each change.

### 6. Protect the budget in layout

Separate analog returns from motor, radio, and switching currents; place anti-alias filters before the ADC; guard high-impedance nodes; keep thermocouple junctions isothermal; use the ADC's own reference for ratiometric designs.

### 7. Verify against a reference

Measure the built chain against a reference standard at several points and temperatures; compare residuals with the budget. A budget is a prediction until measured.

## Rules

- Every stage has numbers; a stage without numbers is a gap.
- All terms are input-referred in the same units before combining.
- Distinguish calibratable from non-calibratable errors.
- Improve only the dominant term, then re-budget.
- Ratiometric designs share excitation and reference.

## Examples

**Bridge with the wrong fix:** A 2 mV/V load cell with 5 V excitation (10 mV full scale) was read by a 12-bit ADC through a gain-of-128 PGA with a separate 2.5 V reference. The budget showed reference drift (≈50 ppm/°C over 40 °C ≈ 0.2%) dominated; a 24-bit ADC would not help. Switching to ratiometric excitation cancelled it, leaving amplifier offset drift as the next term.

**Thermocouple:** Total error target ±1 °C; the budget showed cold-junction sensor accuracy (±0.5 °C) consumed half of it, so a better cold-junction sensor placed on the isothermal block was the first change.

## Common Mistakes

- **Buying ADC bits** when quantization is not the dominant term.
- **Ignoring bias current × source impedance** on high-impedance sensors.
- **Non-ratiometric bridges** with a drifting reference.
- **Adding worst-case and RSS inconsistently** or omitting drift over temperature.
- **Treating calibration as removing all error**, including drift and noise.

## When NOT to Use

- Calibration procedures and storage — use `design-sensor-calibration`.
- Digital signal integrity on fast buses — use `review-pcb-signal-integrity`.
- Formal measurement uncertainty statements for lab results — use `calculate-measurement-uncertainty`.
