---
name: apply-can-signal-reverse-engineering
description: Use when you need to decode an undocumented CAN bus signal — vehicle speed, RPM, state of charge, door or gear state, a machine sensor — into a DBC definition (ID, start bit, length, byte order, scale, offset) from logged traffic, and the current approach is staring at hex dumps or guessing from forum posts.
source: ISO 11898-1 (CAN data link layer) and Bosch CAN 2.0 specification; Vector Informatik DBC file format documentation; SAE J1939-71 (parameter definitions, for comparison with standardized PGNs); Miller & Valasek, "Adventures in Automotive Networks and Control Units" (2014) — reverse-engineering CAN messages; CSS-Electronics/can-bus-reverse-engineering-skills cansub-reverse-engineering (MIT)
tags: [can-bus, reverse-engineering, dbc, automotive, signal-decoding, data-correlation, embedded]
related: [apply-reverse-engineering-legal-scoping, diagnose-embedded-bus-failure, design-sensor-calibration]
---

# Apply CAN Signal Reverse Engineering

Record bus traffic passively while exciting the target quantity against an independent reference, map bus structure first, identify the field by correlation, then fit scale and offset and verify the decoded signal on a separate log before writing it into a DBC.

## Why This Is Best Practice

**Adopted by:** Automotive security and telematics practitioners (Miller & Valasek's published CAN research, CAN logger vendors such as CSS Electronics) use the same loop: passive capture, change-driven survey, correlation with a known reference, and verification. The DBC format (Vector) is the de facto interchange for decoded signals; J1939 shows how standardized signals are defined (start bit, length, resolution, offset), which proprietary signals follow too.
**Impact:** Guessing fields from hex dumps confuses rolling counters and checksums with real signals, misreads byte order, and produces scale factors that are right at one point and wrong elsewhere. Transmitting on a live vehicle bus while experimenting can cause faults in safety-relevant ECUs.
**Why best:** A reference-driven, correlation-based method turns decoding into a measurable fit with residuals, and verification on held-out data proves the DBC rather than merely making one plot look right.

Sources: ISO 11898-1; Vector DBC documentation; SAE J1939-71; Miller & Valasek (2014); CSS-Electronics/can-bus-reverse-engineering-skills

## Steps

### 1. Scope it legally and safely

Confirm you own the vehicle/machine or have permission, and check local law and contracts (see `apply-reverse-engineering-legal-scoping`). Capture in **listen-only** mode on any multi-node bus; only acknowledge or transmit on an isolated single-node bench setup.

### 2. Classify the target signal

Continuous (speed, RPM, SoC) or discrete (lock state, gear); reproducible while stationary or only while operating. This decides the reference source and the excitation you need.

### 3. Survey the bus structure on a baseline log

With the target not changing, list every ID with its cycle time, DLC, and per-bit change rate. Mark static bits, rolling counters (increment every frame), checksums/CRCs (high-entropy, change every frame), and other changing fields. This shrinks the candidate set and prevents false matches later.

### 4. Capture the target with a time-aligned reference

Record a second log while exercising the target, alongside an independent reference: a diagnostic (OBD-II/UDS) PID, a GPS speed, a test instrument, or a human-recorded value timeline. For continuous signals, record a smooth sweep across the full range (identifies the field) **and** steady holds at known values (calibrates it).

### 5. Identify the field by correlation

For each candidate ID and bit window, test both byte orders (Intel little-endian and Motorola big-endian) and signedness, and correlate the decoded value with the reference. A smooth sweep separates the true field from counters, which also change but do not track the reference. For discrete signals, find bits whose transitions align with the state changes.

### 6. Refine width and fit scale/offset

Extend the field bit by bit until correlation peaks and resolution matches the reference's smallest step. Fit `physical = raw × scale + offset` on the hold points by linear regression; check residuals across the range and look for unit conventions (e.g. 0.01 km/h, 0.25 rpm per bit).

### 7. Verify on held-out data and write the DBC

Decode a different log (different drive, different day) with the new DBC and compare with the reference. Record ID, start bit, length, byte order, signedness, scale, offset, min/max, unit, and the evidence (correlation, residual) for each signal.

## Rules

- Listen-only on live multi-node buses; never inject frames into a vehicle in operation.
- Map counters and checksums before searching for signals.
- Always use an independent, time-aligned reference.
- Test both byte orders and signedness explicitly.
- Calibrate scale/offset on steady holds; identify the field on sweeps.
- A signal is decoded only after verification on a separate log.

## Examples

**Counter trap:** A byte rising steadily during acceleration looked like speed, but it kept increasing at constant speed — a rolling counter. Correlating a smooth speed sweep against GPS identified a 16-bit big-endian field in another ID (scale 0.01 km/h) with near-perfect correlation.

**Byte order:** RPM decoded as little-endian produced sawtooth jumps every 256 counts; decoding the same 16 bits as Motorola order gave a smooth trace matching the OBD-II RPM PID, with scale 0.25 rpm/bit.

## Common Mistakes

- **Transmitting on a vehicle bus** while exploring, triggering ECU faults.
- **No reference**, deciding a field "looks like" speed.
- **Mistaking counters or checksums** for signals.
- **Fitting scale on one point**, or only on a sweep with timing lag.
- **Skipping held-out verification.**

## When NOT to Use

- Signals already defined in a standard (J1939 PGNs, OBD-II PIDs) or in a DBC you are licensed to use — use the documented definition.
- Bypassing immobilizers, emissions controls, or security features — out of scope and often illegal.
- Electrical bus faults (no frames, error frames) — use `diagnose-embedded-bus-failure`.
