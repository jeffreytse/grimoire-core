---
name: review-pcb-signal-integrity
description: Use when reviewing a PCB layout or schematic for fast digital nets — SPI, SDRAM, Ethernet, USB, MIPI, high-speed clocks — deciding whether a trace needs termination, checking crosstalk, return paths, plane splits, differential pairs, and decoupling placement, or when a bus works on short wires but fails on the board.
source: Howard Johnson & Martin Graham, "High-Speed Digital Design — A Handbook of Black Magic" (1993); Eric Bogatin, "Signal and Power Integrity — Simplified" (3rd ed., 2018); Henry Ott, "Electromagnetic Compatibility Engineering" (2009); IPC-2141A (controlled impedance circuit boards); wedsamuel1230/embedded-engineering-skills signal-integrity-review (MIT)
tags: [signal-integrity, pcb-layout, termination, crosstalk, return-path, decoupling, high-speed-design]
related: [plan-emc-precompliance, design-power-rail, plan-board-bring-up, diagnose-embedded-bus-failure]
---

# Review PCB Signal Integrity

Review each fast net by its edge rate and length — not its clock frequency — to decide termination, then check its return path, spacing, and the decoupling of the parts that drive it, recording the basis for every verdict.

## Why This Is Best Practice

**Adopted by:** Johnson & Graham's *High-Speed Digital Design* and Bogatin's *Signal and Power Integrity* are the standard references for board-level SI; their rules — transmission-line behavior set by rise time, return current following the reference plane, crosstalk scaling with spacing over height — are taught across the industry and built into SI tools.
**Impact:** Unterminated long traces ring, causing double-clocking on SPI or SDRAM; signals crossing plane splits radiate and pick up noise; poorly placed decoupling causes ground bounce. These faults are intermittent and board-revision-specific, making them expensive to debug after fabrication.
**Why best:** Reviewing by clock frequency misses that a 2 ns edge behaves the same at 1 MHz as at 100 MHz. Edge-rate-based critical length plus return-path checks finds the real problems on paper.

Sources: Johnson & Graham (1993); Bogatin (2018); Ott (2009); IPC-2141A; wedsamuel1230/embedded-engineering-skills

## Steps

### 1. List the nets in scope with their real edge rates

For each fast net: driver and receiver part, the driver's actual rise time (from datasheet or IBIS model, at the configured drive strength), trace length, layer, and stackup (dielectric height and εr).

### 2. Compute critical length

Propagation delay on FR-4 is roughly 6–7 ps/mm (inner layers slower than outer). A rule of thumb: a trace is a transmission line when its one-way delay exceeds about 1/6 of the rise time (some sources use 1/4 to 1/2; state which). Nets above that need controlled impedance and termination.

### 3. Choose termination by topology

- Point-to-point: series resistor at the driver so driver impedance + R ≈ trace impedance (often 22–33 Ω).
- Multi-drop or bus: parallel/Thevenin or AC termination at the far end (costs DC current), or daisy-chain with short stubs.
- Differential: matched differential impedance (e.g. 90 Ω USB, 100 Ω Ethernet/LVDS), termination at the receiver if not internal.

### 4. Check the return path

Each fast signal needs an unbroken reference plane directly beneath it. Crossing a split or void, or changing layers without a nearby ground (stitching) via, leaves the return current with no defined path. This is the most common and most damaging SI/EMI error.

### 5. Check crosstalk and pair geometry

Keep aggressor-to-victim spacing at about 3× the dielectric height to the reference plane (the "3W"-style rule) or add a guard trace stitched to ground. Differential pairs: constant spacing, matched length within the interface's skew budget, symmetric vias.

### 6. Check decoupling

A small capacitor at each power pin with the shortest loop to the plane (via-in-pad or adjacent vias), plus bulk capacitance for load steps. One large capacitor does not cover high-frequency current. Beware ferrite beads between rails resonating with the decoupling.

### 7. Record verdicts and verify on hardware

For each net: driver, receiver, edge, length, reference plane, termination, verdict, and basis (rule of thumb, simulation, or measurement). A layout review is design evidence; measure the worst nets at the receiver with a high-bandwidth probe on the first article.

## Rules

- Decide by edge rate and length, never clock frequency alone.
- Every fast net has a continuous reference plane; layer changes get a ground via nearby.
- Termination matches topology.
- Decoupling is placed at the pin with minimal loop inductance.
- Each verdict records its basis; rule-of-thumb verdicts are confirmed by measurement.

## Examples

**SPI double-clocking:** A 10 MHz SPI clock ran 85 mm on a 4-layer board from an MCU with ~2 ns edges. At ~6.5 ps/mm the delay is ~0.55 ns, above 1/6 of the rise time (~0.33 ns), so the net behaves as a transmission line. Ringing on SCK caused occasional extra clocks. A 22 Ω series resistor at the driver eliminated it.

**Plane split:** An Ethernet pair routed over a split between analog and digital ground planes failed emissions and had packet errors. Rerouting over continuous ground fixed both.

## Common Mistakes

- **"It's only 10 MHz, no termination needed"** with nanosecond edges.
- **Routing over plane splits** or through ground voids.
- **Layer changes without return vias.**
- **Decoupling caps placed far away** with long, thin traces.
- **Matching pair length but not spacing** or reference plane continuity.

## When NOT to Use

- System-level EMC test planning and connector protection — use `plan-emc-precompliance`.
- Multi-gigabit SerDes (PCIe, 10G+) channels — need full field-solver and channel simulation (S-parameters, eye diagrams), beyond rule-of-thumb review.
- Analog precision paths — use `calculate-analog-front-end-error-budget`.
