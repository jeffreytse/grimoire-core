---
name: design-hardware-safe-state
description: Use when firmware controls something that can hurt people or damage property — motors, heaters, valves, relays, chargers, lasers — and you need to define what happens on a fault, design the watchdog and supervisor chain, or review a claim that "the watchdog makes it safe" or that a product meets a SIL, PL, or Class B software requirement.
source: IEC 61508 (functional safety of E/E/PE safety-related systems); ISO 13849-1:2023 (safety of machinery — safety-related parts of control systems); IEC 60730-1 Annex H (software classes for automatic electrical controls); Nancy Leveson, "Engineering a Safer World" (MIT Press, 2011); Jack Ganssle, "Great Watchdog Timers for Embedded Systems"; wedsamuel1230/embedded-engineering-skills safety-hazard-analysis (MIT)
tags: [functional-safety, safe-state, watchdog, hazard-analysis, embedded, iec-61508, fault-tolerance]
related: [apply-fmea-analysis, diagnose-mcu-hard-fault, plan-board-bring-up, design-power-rail, plan-emc-precompliance]
---

# Design Hardware Safe State

For every hazard a device can cause, define a physical safe state, make the path to it independent of the failure that triggers it, and prove it by injecting the fault — rather than trusting firmware and a watchdog to stop the hazard.

## Why This Is Best Practice

**Adopted by:** IEC 61508 and ISO 13849-1 require hazards to be identified, a safe state defined, and safety functions with diagnostic coverage and independence matching the required integrity; IEC 60730 Annex H defines software class requirements for appliance controls; Leveson's STAMP work shows accidents arise from control-loop assumptions, not only component failures; Ganssle's watchdog guidance explains why a watchdog kicked from a timer interrupt detects almost nothing.
**Impact:** "Firmware stops" is not a safe state — a crashed MCU can leave a heater or motor driver latched on. Watchdogs fed from every task or from an ISR keep running while the application is dead. Untested safe states fail exactly when needed.
**Why best:** Physical safe states (de-energized, spring-closed, braked) do not depend on software running. Independent detection and fault-injection evidence turn safety from a belief into a demonstrated property.

Sources: IEC 61508; ISO 13849-1:2023; IEC 60730-1 Annex H; Leveson (2011); Ganssle, watchdog guidance; wedsamuel1230/embedded-engineering-skills

## Steps

### 1. List hazards

For each hazard: what can hurt whom (burn, crush, fire, electric shock, chemical release), the causes (sensor failure, stuck output, firmware hang, power loss, comms loss), severity, and current controls. Use `apply-fmea-analysis` for systematic cause coverage. A low risk priority number is a reason to prioritize, never a reason to delete a hazard.

### 2. Define the safe state physically

Write it in hardware terms: "heater SSR open", "valve closed by spring", "motor braked and driver disabled", "laser shutter closed". Prefer de-energize-to-safe designs so loss of power or control is itself safe.

### 3. Make the path to safety independent

Ask "if X has failed, what still brings us to the safe state?":
- Firmware hang → hardware watchdog resets MCU; outputs default safe on reset (pull resistors, not firmware init).
- MCU dead or clock lost → external supervisor or windowed watchdog IC removes the output enable.
- Sensor failure → plausibility checks (range, rate, redundancy) plus an independent hardware limit (thermal fuse, bimetal cutout, hardware comparator).
- Output stuck (welded relay, shorted FET) → a second series element controlled independently.

### 4. Design the watchdog chain properly

| Stage | Detects |
|---|---|
| Task monitor (software) | A starved or deadlocked task: each task checks in; a monitor feeds the watchdog only if all checked in within their deadlines |
| Internal hardware watchdog (ideally windowed) | Firmware stopped or running too fast |
| External supervisor | MCU or clock dead, rail out of range |
| Hardware output inhibit | Final element cannot be driven without an independent enable |

Never feed the watchdog from a timer ISR or from every task independently.

### 5. Define recovery

After a fault: latched (requires manual reset), automatic re-arm after a verified condition, or limited retries. Automatic re-arm after an unexplained fault repeats the hazard.

### 6. Prove it by fault injection

For each hazard, inject the cause on real hardware: disconnect the sensor, short it, hang a task, halt the CPU via debugger, stop the clock, brown out the rail, hold the bus. Measure that the physical output reaches the safe state within the required time.

### 7. Be honest about integrity claims

A SIL, PL, or Class B/C claim requires the architecture (e.g. 1oo1, 1oo2), diagnostic coverage, development process, fault-injection evidence, and independent assessment defined by the standard. If those are absent, record the claim as unsupported.

## Rules

- Safe states are physical, not "firmware stops".
- Outputs default safe on reset and power loss, by hardware.
- Detection of each failure is independent of that failure.
- One watchdog owner with defined deadlines; never kick from an ISR.
- Every safe state is demonstrated by fault injection with timing.
- Safety integrity claims need the standard's full evidence.

## Examples

**Stuck heater:** A 3D-printer-style heater controller relied on firmware thermal runaway detection. A firmware hang with the MOSFET on would overheat. Fix: thermistor plausibility checks in firmware, an external watchdog that drops the heater enable, and a thermal cutoff in series with the heater.

**Useless watchdog:** The watchdog was refreshed in the 1 ms SysTick ISR. Fault injection (deadlocking the control task) left the motor running. A task-monitor pattern now feeds the watchdog only when all critical tasks check in.

## Common Mistakes

- **"The watchdog makes it safe"** without asking what the outputs do during and after reset.
- **Feeding the watchdog from an ISR** or from every task.
- **Outputs driven by firmware init** to the safe level, leaving them undefined until then.
- **Single relay** as both control and safety element.
- **Claiming SIL/PL compliance** from coding style alone.

## When NOT to Use

- Products with no hazardous energy or actuation — normal reliability practice suffices.
- Certified safety products — this skill supports, but does not replace, a full IEC 61508/ISO 13849 lifecycle with an assessor.
- Diagnosing a specific crash — use `diagnose-mcu-hard-fault`.
