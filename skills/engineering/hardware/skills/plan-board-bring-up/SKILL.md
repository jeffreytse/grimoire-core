---
name: plan-board-bring-up
description: Use when first powering a new or revised PCB, writing a first-article checklist, or preparing a board for manufacturing test — designing test points, programming and serialization, and end-of-line tests — especially when the current plan is "plug it into USB and see if the LED blinks".
source: IPC-2221B "Generic Standard on Printed Board Design" (test point and testability guidance); IEEE 1149.1 (JTAG boundary scan); Horowitz & Hill, "The Art of Electronics" (3rd ed., 2015) — debugging prototypes; Bob Pease, "Troubleshooting Analog Circuits" (1991); Texas Instruments and Analog Devices application notes on board bring-up and power sequencing; wedsamuel1230/embedded-engineering-skills board-bringup-and-production-test (MIT)
tags: [board-bring-up, first-article, design-for-test, production-test, embedded, pcb, manufacturing]
related: [design-power-rail, diagnose-embedded-bus-failure, diagnose-mcu-hard-fault, design-hardware-safe-state, review-pcb-signal-integrity]
---

# Plan Board Bring Up

Bring up a new board in a fixed order — unpowered checks, current-limited power, rails, clocks and reset, programming, buses, actuators last — and design the same checks into test points and an end-of-line test so someone else can build, program, and verify the product.

## Why This Is Best Practice

**Adopted by:** Staged, current-limited power-up is standard practice in hardware teams and vendor bring-up application notes; IPC-2221 includes testability guidance for test points and probe access; IEEE 1149.1 boundary scan exists because untestable boards are unmanufacturable at volume.
**Impact:** Powering a first article without a current limit can destroy the only prototype on a solder bridge or reversed part. Boards without test access can only be judged by "does the firmware boot", which cannot locate a fault or screen production defects.
**Why best:** Each bring-up step assumes the previous passed, so faults are isolated to one subsystem at a time. Designing for test before layout costs a few pads; retrofitting it costs a board revision.

Sources: IPC-2221B; IEEE 1149.1; Horowitz & Hill (2015); Pease (1991); wedsamuel1230/embedded-engineering-skills

## Steps

### 1. Design for test before layout freeze

Every rail, reset, boot strap, clock, and key bus gets a labeled, probe-accessible test point — not under a connector or shield. Add a ground point for scope clips, keep the programming/debug header reachable with the enclosure fitted, and decide whether production uses flying probe (needs pads, not vias), a bed-of-nails fixture, or boundary scan.

### 2. Unpowered checks

Visual inspection for orientation of polarized parts and solder bridges. Measure resistance from each rail to ground: a near-zero reading is a short to find before power, not after.

### 3. Current-limited power-up

Use a bench supply with the current limit set just above the expected idle draw. Bring up rails one domain at a time if possible. An unexpected current is a stop, not something to wait out; check for hot parts by touch or thermal camera.

### 4. Rails, clocks, reset

Measure each rail at its test point against tolerance, at no load and at maximum load. Check sequencing order and ramp time, the oscillator running at the right frequency, and the reset line releasing.

### 5. Program and identify

Program via the production path (SWD/JTAG/bootloader), verify by read-back or image hash, and confirm the firmware reports its identity (version, board revision, reset reason) over a console — not an LED blink.

### 6. Buses and peripherals, then actuators

Scan and exercise each interface with a known datasheet transaction. Enable motors, heaters, relays, and radios last, after verifying their safe default state.

### 7. Write the end-of-line test

Turn the bring-up into a scripted production test: rail and current limits, bus presence, calibration read-back, serialization (MCU unique id or written serial, recorded outside the firmware), and the safe state on fault. Each step has numeric pass/fail limits and logs results per unit.

## Rules

- Never first-power a board without a current limit.
- Every rail, reset, and bus has a labeled test point.
- Each step has a numeric pass criterion recorded per board.
- Actuators and high-energy loads are enabled last.
- Programming verifies the written image, and units are serialized with the mapping stored outside firmware.
- Provisioning jigs log unit ids, never private keys.

## Examples

**Short caught early:** The 3.3 V rail measured 2 Ω to ground before power — a reversed tantalum capacitor. Without the unpowered check, the first power-up would likely have destroyed it and possibly the regulator.

**Production escape closed:** Units passed functional test but failed in the field on I²C. The end-of-line test added a rail measurement under radio-transmit load, catching an undersized LDO lot that browned out during bursts.

## Common Mistakes

- **Powering from USB first** with no current limit or measurement.
- **Judging the board by "firmware boots"** instead of measured rails and clocks.
- **Test points inside connector shadows** or under shields.
- **No serialization**, so field returns cannot be traced to a build or test record.
- **Enabling actuators** before confirming safe default states.

## When NOT to Use

- Feature-level firmware test strategy — this skill covers physical build and production test.
- Debugging a specific failing bus or fault after bring-up — use `diagnose-embedded-bus-failure` or `diagnose-mcu-hard-fault`.
