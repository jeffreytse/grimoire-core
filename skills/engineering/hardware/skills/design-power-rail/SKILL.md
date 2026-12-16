---
name: design-power-rail
description: Use when choosing and sizing a regulator for a board rail — LDO, buck, boost, buck-boost, or power ORing — or when a rail overheats, drops out under load, resets the MCU during radio or motor bursts, or rings on hot-plug.
source: Texas Instruments application reports — "Basic Calculation of a Buck Converter's Power Stage" (SLVA477) and "Understanding the Terms and Definitions of LDO Voltage Regulators" (SLVA079); Analog Devices/Linear Technology application notes on switcher layout (AN136 "PCB Layout Considerations for Non-Isolated Switching Power Supplies"); Erickson & Maksimović, "Fundamentals of Power Electronics" (3rd ed., 2020); Horowitz & Hill, "The Art of Electronics" (3rd ed., 2015), ch. 9; wedsamuel1230/embedded-engineering-skills power-rail-design (MIT)
tags: [power-supply, ldo, buck-converter, regulator, thermal-design, inrush, embedded-hardware]
related: [calculate-battery-power-budget, plan-board-bring-up, review-pcb-signal-integrity, plan-emc-precompliance]
---

# Design Power Rail

Specify a rail as a set of simultaneous numbers — input range, output tolerance, peak load and load step, ripple, dissipation, inrush, and fault behavior — then choose the topology and components that satisfy all of them at the worst case.

## Why This Is Best Practice

**Adopted by:** Regulator vendors' design guides (TI, Analog Devices) all work from worst-case input, peak load, and thermal resistance; power-electronics texts (Erickson & Maksimović) derive ripple and saturation limits; switcher layout notes from ADI/LT identify the hot loop as the primary layout constraint.
**Impact:** Rails sized for average load brown out the MCU during radio bursts; LDOs dropping several volts overheat into thermal shutdown; inductors that saturate at peak current cause runaway ripple; bad switcher layout fails EMC regardless of schematic.
**Why best:** Checking each parameter in isolation (e.g. "the regulator is rated 1 A") passes designs that fail when two worst cases coincide. A worst-case rail spec catches that on paper.

Sources: TI SLVA477, SLVA079; ADI AN136; Erickson & Maksimović (2020); Horowitz & Hill (2015); wedsamuel1230/embedded-engineering-skills

## Steps

### 1. Write the rail spec

Input voltage range (including ripple, cable drop, transients), output voltage and tolerance, average and **peak** current, load-step size and slew, allowed ripple and noise, ambient temperature, sequencing and power-good needs, and the source (battery, USB, adapter).

### 2. Pick the topology

| Condition | Topology |
|---|---|
| Vin always above Vout, small drop, low dissipation, noise-sensitive load | LDO |
| Vin above Vout, dissipation `(Vin−Vout)·I` beyond what the package can shed | Buck |
| Vin below Vout | Boost (check startup into load, output disconnect) |
| Vin crosses Vout (e.g. Li-ion to 3.3 V) | Buck-boost / SEPIC |
| Two sources for one rail | Ideal-diode ORing or power mux |

### 3. Check the LDO at the worst case

Dropout at peak current and minimum input (including ripple). Dissipation `P = (Vin,max − Vout) × I` times the real board thermal resistance `θJA` plus ambient must stay below the junction limit with margin. Quiescent current matters for battery designs.

### 4. Size the switcher

Duty cycle from Vin/Vout; inductor ripple current (typically 20–40% of load); **inductor saturation current above the peak switch current** at maximum load and maximum input; output capacitance and ESR for ripple and load-step; input capacitance for input ripple current. Check efficiency at your actual load, not the datasheet's best point.

### 5. Lay out the hot loop

Input capacitor, switch, and ground return form a tight loop on one layer with a solid ground plane under it. Keep the switch node small and away from sensitive traces; route feedback away from the inductor.

### 6. Handle inrush and faults

Inrush from charging load capacitance: add soft-start or a current-limited load switch. Define behavior on short circuit, input loss, reverse polarity, back-feed from a battery, and hot-plug; add reverse-polarity protection, over-voltage clamps, and current limiting as explicit parts, and account for each one's voltage drop.

### 7. Verify on the board

Measure output under the real load step (radio transmit, motor start) with a scope, ripple with a short ground spring, and component temperatures at maximum ambient.

## Rules

- Size for peak current and worst-case input, not averages.
- LDO dissipation is a thermal calculation with the real `θJA`.
- Inductor saturation current must exceed peak current with margin.
- The switcher hot loop is minimized before anything else in layout.
- Fault behavior is defined before layout, not discovered in the field.
- Verify with a scope under the actual load profile.

## Examples

**Hot LDO:** 12 V to 3.3 V at 300 mA in SOT-23 dissipates 2.6 W — far beyond what a SOT-23 can shed on a typical board. Replaced with a small synchronous buck; dissipation dropped to a few hundred milliwatts.

**Radio-burst resets:** An ESP32 board reset during Wi-Fi association. Peak current during transmit far exceeded the average the LDO was sized for, and output capacitance was too small for the load step. A larger output capacitor and an LDO with more headroom fixed it; confirmed by scope capture of the rail during transmit.

## Common Mistakes

- **Sizing from the MCU's average current**, ignoring radio and motor peaks.
- **Trusting "1 A rated"** without dropout and thermal checks.
- **Inductor chosen by inductance only**, saturating at peak load.
- **Large loop area** in switcher layout, causing EMC failures.
- **No inrush control**, tripping upstream USB or adapter protection on hot-plug.

## When NOT to Use

- Sizing battery capacity and runtime — use `calculate-battery-power-budget`.
- Precision references and analog excitation — use `calculate-analog-front-end-error-budget`.
- Mains-isolated (offline) supplies — these need safety standards (IEC 62368-1) and specialist design.
