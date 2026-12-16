---
name: calculate-battery-power-budget
description: Use when sizing a battery or estimating runtime for a battery-powered or energy-harvesting device — IoT sensor, wearable, tracker, remote logger — or when a device dies far sooner than predicted, sleep current is well above the datasheet, or it works on USB but resets on battery.
source: Texas Instruments and Silicon Labs low-power application notes on battery-life estimation; Nordic Semiconductor Online Power Profiler and power measurement guidance; Energizer and Panasonic battery datasheets (capacity versus load and temperature); David Linden & Thomas Reddy, "Linden's Handbook of Batteries" (4th ed., 2011); wedsamuel1230/embedded-engineering-skills power-and-battery-systems (MIT)
tags: [battery-life, power-budget, low-power, iot, embedded, sleep-current, energy]
related: [design-power-rail, plan-board-bring-up, design-sensor-calibration]
---

# Calculate Battery Power Budget

Model every consumer's current in each operating state with its duty cycle, measure sleep current at the battery, derate the battery for the real load and temperature, and check peak current capability — so runtime and reliability predictions hold in the field.

## Why This Is Best Practice

**Adopted by:** MCU and radio vendors (TI, Nordic, Silicon Labs) publish duty-cycle-based battery-life calculators and profilers; battery manufacturers publish capacity as a function of load current and temperature; *Linden's Handbook of Batteries* is the standard reference for chemistry behavior.
**Impact:** Budgets built from the MCU datasheet's sleep current miss regulator quiescent current, USB-serial bridges, LEDs, and sensor standby — often the majority of sleep consumption. Coin cells rated for hundreds of mAh at microamp loads deliver far less under radio bursts and cold temperatures.
**Why best:** A state-by-state budget, measured at the battery terminals and derated by datasheet curves, exposes the dominant consumer and the peak-current limit before hardware ships.

Sources: TI and Silicon Labs low-power application notes; Nordic power profiling guidance; manufacturer datasheets; Linden & Reddy (2011); wedsamuel1230/embedded-engineering-skills

## Steps

### 1. List operating states and duty cycles

For example: deep sleep, sensor sampling, processing, radio transmit, radio receive/listen, display update. For each: current, duration per event, and events per hour. Include rare but expensive events (network join, OTA update, GPS cold start).

### 2. Include every sleep consumer

MCU sleep, RTC, regulator quiescent current (LDOs and bucks vary widely), voltage dividers for battery measurement (switch them), pull-ups held low, power LED, USB-serial bridge, sensor standby, leakage through protection diodes, and the battery's self-discharge.

### 3. Compute average current

`I_avg = Σ (I_state × t_state) / T_period`, accounting for converter efficiency (`I_battery = P_load / (η × V_battery)`) at each state's load — efficiency at microamp loads can be far below the datasheet's headline figure.

### 4. Derate the battery

Use the capacity at your actual load profile, cutoff voltage, and minimum temperature from the manufacturer curves, not the nominal rating. Subtract self-discharge over the target life. Leave margin (often 20–30%) for aging and unit variation.

### 5. Check peak capability

The battery plus its internal resistance plus bulk capacitance must supply the peak (radio TX, motor start) without the voltage dropping below the brown-out threshold, at the coldest temperature and end of life. Coin cells (CR2032 class) have high internal resistance and cannot source Wi-Fi-class bursts; LiPo cells need C-rate checks.

### 6. Measure at the battery

Use a source-measure unit, power profiler, or a shunt with a high-dynamic-range meter to capture both sleep microamps and active milliamps over a full cycle. Compare with the model state by state; investigate any sleep current above prediction before field trials.

### 7. Plan charging and protection

Match the charger to chemistry and cell count; account for linear charger dissipation; include over-current, over-discharge, and reverse-polarity protection; respect charging temperature limits for lithium cells.

## Rules

- Sleep current is measured at the battery terminals, not read from the MCU datasheet.
- Capacity is derated for load, cutoff, temperature, self-discharge, and aging.
- Peak current is checked against battery internal resistance at worst case.
- Converter efficiency is evaluated at the actual (often tiny) load.
- Rare high-energy events are part of the budget.

## Examples

**Sleep current surprise:** A sensor node predicted 2 years on 2× AA but died in 4 months. Measured sleep current was 180 µA instead of the MCU's 3 µA: an always-on LDO (~50 µA quiescent), a battery-measurement divider (~100 µA), and a sensor left in standby rather than power-down. A low-Iq regulator, switched divider, and sensor power gating brought sleep current to single-digit microamps.

**Coin cell brown-outs:** A BLE beacon on a CR2032 reset during transmit in winter. High internal resistance at low temperature dropped the rail below brown-out during TX peaks. A larger capacitor across the cell bought margin; the final design moved to a chemistry suited to pulse loads.

## Common Mistakes

- **Using the MCU's sleep figure** as the device's sleep current.
- **Nominal capacity** instead of capacity at the real load and temperature.
- **Ignoring network join and retries**, which can dominate energy for poor links.
- **Always-on dividers and LEDs.**
- **Ignoring peak current capability**, especially for coin cells.

## When NOT to Use

- Designing the regulator topology itself — use `design-power-rail`.
- Mains-powered devices where energy is not constrained.
- Battery pack safety certification (UN 38.3, IEC 62133) — needs specialist compliance work.
