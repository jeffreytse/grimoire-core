---
name: design-sensor-calibration
description: Use when an embedded or IoT product turns sensor readings into measurements someone will act on — temperature, pressure, load, current, humidity, gas — designing calibration, filtering, and sampling, or when readings are noisy, drift, disagree between units, or change after a firmware update.
source: JCGM 200:2012 "International Vocabulary of Metrology (VIM)" — calibration and traceability; JCGM 100:2008 "Guide to the Expression of Uncertainty in Measurement (GUM)"; ISO/IEC 17025:2017 — calibration records and traceability; Analog Devices, "The Data Conversion Handbook" (Kester, 2005) — sampling, aliasing, ADC input settling; Smith, "The Scientist and Engineer's Guide to Digital Signal Processing" (1997) — moving average and filter trade-offs; wedsamuel1230/embedded-engineering-skills sensing-and-measurement (MIT)
tags: [sensor-calibration, metrology, adc, filtering, aliasing, embedded, measurement]
related: [calculate-analog-front-end-error-budget, calculate-measurement-uncertainty, plan-board-bring-up, diagnose-embedded-bus-failure]
---

# Design Sensor Calibration

Turn raw sensor readings into traceable measurements by naming the full measurement chain, calibrating against a known reference with stated residual error, storing coefficients with provenance, and choosing sampling and filtering that respect aliasing and latency.

## Why This Is Best Practice

**Adopted by:** The VIM defines calibration as a relationship to a reference with stated uncertainty; ISO/IEC 17025 requires calibration records with traceability; the GUM defines how to state the resulting uncertainty. ADI's *Data Conversion Handbook* documents the sampling and anti-aliasing requirements that make ADC data meaningful.
**Impact:** Uncalibrated or undocumented coefficients produce unit-to-unit disagreement, silent drift after firmware updates that reset calibration, and aliasing that no digital filter can remove. Accuracy claims without a reference cannot be defended to a customer or auditor.
**Why best:** Datasheet "typical" accuracy is not your product's accuracy. A documented calibration with a known reference and residuals is the only way to state what a reading means and keep it true across units, firmware versions, and time.

Sources: JCGM 200:2012 (VIM); JCGM 100:2008 (GUM); ISO/IEC 17025:2017; Kester, *Data Conversion Handbook* (2005); Smith, *DSP Guide* (1997); wedsamuel1230/embedded-engineering-skills

## Steps

### 1. State the accuracy the decision needs

What will the reading drive (an alarm threshold, a billing quantity, a control loop)? Derive the required accuracy, resolution, and response time from that, plus operating temperature range and lifetime.

### 2. Name the chain and log raw data

Sensor part and revision → excitation/reference → gain → ADC (resolution, reference voltage, input range) → digital filter → conversion. Store raw samples alongside processed values during development so calibration and filters can be re-run offline.

### 3. Sample without aliasing

Sample at least twice the highest frequency present *at the ADC input* — not just the frequency of interest — and put an analog anti-alias filter before the ADC; digital filtering after sampling cannot remove aliased noise. Check ADC acquisition time against source impedance; a high-impedance divider needs a buffer or a capacitor sized for settling.

### 4. Pick filters by the property that matters

- Moving average: reduces white noise, adds lag of about half the window.
- Median: rejects isolated spikes, preserves steps, costs a sort.
- Exponential (EMA/IIR): minimal memory, tunable lag, sensitive to outliers.
State the latency the filter adds to any control loop.

### 5. Calibrate against a reference

Warm up for the datasheet time. Measure at two or more known points spanning the range (reference instrument, ice-point bath, calibrated weights, reference gas). Fit offset and gain; add nonlinearity terms only when residuals justify them. Report residual error at each point and over temperature if relevant.

### 6. Store coefficients with provenance

Persist coefficients with a schema version, unit serial, reference instrument and its certificate, date, temperature, and method, in storage that survives firmware updates. Firmware must refuse or flag uncalibrated units rather than silently using defaults.

### 7. Re-validate on change

Re-check calibration after sensor substitution, board revision, supply/reference changes, firmware filter changes, and at a defined interval for drift-prone sensors (electrochemical gas, pH, load cells).

## Rules

- An accuracy claim requires a reference measurement and stated residual.
- Anti-alias filtering happens in analog, before sampling.
- Coefficients are stored with provenance and survive firmware updates.
- Uncalibrated units are detectable, not silently "default calibrated".
- Filter choice states its added latency.

## Examples

**Lost calibration:** A firmware update reformatted the settings partition, resetting load-cell coefficients to defaults; scales read 3% high in the field. Coefficients moved to a dedicated, versioned calibration sector; firmware now reports `UNCALIBRATED` when it is missing.

**Aliased hum:** A pressure reading showed a slow 2 Hz wobble. Sampling at 98 Hz, the 100 Hz ripple from the mains rectifier (2 × 50 Hz) aliased to |100 − 98| = 2 Hz. An RC anti-alias filter before the ADC and sampling synchronized to mains removed it.

## Common Mistakes

- **Trusting datasheet typical accuracy** as product accuracy.
- **Single-point calibration** that fixes offset but not gain.
- **Digital filters used as anti-aliasing.**
- **Coefficients hard-coded** or lost on update.
- **Ignoring warm-up and self-heating.**

## When NOT to Use

- Designing the analog amplifier and reference chain — use `calculate-analog-front-end-error-budget`.
- A sensor that does not respond at all — use `diagnose-embedded-bus-failure`.
- Accredited laboratory calibration procedures — follow ISO/IEC 17025 lab processes.
