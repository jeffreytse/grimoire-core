---
name: diagnose-embedded-bus-failure
description: Use when an I2C, SPI, UART, CAN, or USB device on an embedded board does not respond, returns garbage, works on the breadboard but not the PCB, works at one speed but not another, or an I2C bus hangs with SDA held low — and the temptation is to swap libraries or reinstall drivers.
source: NXP UM10204 "I2C-bus specification and user manual" (Rev. 7, 2021) — pull-up sizing, bus capacitance, bus clear; Texas Instruments SLVA689 "I2C Bus Pullup Resistor Calculation"; Motorola/NXP SPI block guides (clock polarity and phase modes); Bosch CAN specification 2.0 and ISO 11898-2; USB 2.0 specification ch. 9 (enumeration); wedsamuel1230/embedded-engineering-skills interface-and-bus-debugging (MIT)
tags: [embedded, i2c, spi, uart, bus-debugging, logic-analyzer, oscilloscope]
related: [review-pcb-signal-integrity, plan-board-bring-up, diagnose-mcu-hard-fault, apply-hypothesis-driven-debugging]
---

# Diagnose Embedded Bus Failure

Debug a failing bus layer by layer — power and ground, electrical levels and edges, framing and protocol, then driver and application — proving each layer with the right instrument before moving up.

## Why This Is Best Practice

**Adopted by:** The bus specifications themselves (NXP's I²C manual, ISO 11898 for CAN, USB 2.0 ch. 9) define electrical limits separately from protocol, and vendor application notes (TI SLVA689) show that pull-up and capacitance problems masquerade as software faults. Bring-up practice in hardware teams checks supply and edges before code.
**Impact:** Most "the sensor library doesn't work" reports are wrong pull-ups, wrong address notation, wrong SPI mode, a missing common ground, or a hung bus. Swapping libraries and reflashing wastes days because the fault is electrical.
**Why best:** A logic analyzer proves framing but not voltage margins; a scope proves edges but not protocol meaning. Separating layers and using the right instrument for each localizes the fault in a few measurements.

Sources: NXP UM10204; TI SLVA689; ISO 11898-2; USB 2.0 spec; wedsamuel1230/embedded-engineering-skills

## Steps

### 1. Record the exact configuration

Board revision, MCU pins and peripheral instance, device part number, voltage domains of both ends, bus speed, pull-up population, cable length. Many failures are a different revision's pin map.

### 2. Power, ground, and levels

Measure supply at the device pin (not at the regulator), confirm a shared ground, and confirm logic levels are compatible (3.3 V MCU to 5 V device needs proper level shifting; open-drain buses need shifters designed for bidirectional lines).

### 3. Electrical edges with a scope

- I²C: idle lines high; rise time within spec for the mode (UM10204 limits rise time — 1000 ns standard mode, 300 ns fast mode). Size pull-ups from bus capacitance and rise time; internal MCU pull-ups are usually too weak. Bus reads low constantly = no pull-ups or a device holding SDA.
- SPI: clean edges at the receiver, no ringing that double-clocks (see `review-pcb-signal-integrity`), chip select timing.
- UART: baud error from clock tolerance, idle-high level, RS-232/RS-485 transceiver polarity.
- CAN: 120 Ω termination at both ends (≈60 Ω across CANH–CANL with power off), transceiver powered, all nodes at the same bit rate.

### 4. Framing with a logic analyzer

Decode the transaction and compare with the datasheet: I²C 7-bit vs 8-bit address notation, ACK/NACK, repeated start; SPI mode (CPOL/CPHA), bit order, word size; UART framing and parity. Use the simplest transaction with a known response (a WHO_AM_I/ID register).

### 5. Recover hung buses

An I²C slave holding SDA low mid-byte needs up to nine SCL pulses followed by a STOP (bus clear per UM10204), not an MCU reset. Build this into firmware init and error paths.

### 6. Driver and application

Only after the wire shows correct transactions: initialization order, clock-stretching support, timeouts, DMA buffer lifetime and cache coherency, concurrency (two tasks sharing a bus without a lock), and interrupt priorities.

### 7. Change one thing and record it

Log each intervention and its result. A bus that works at 100 kHz but not 400 kHz is a capacitance/timing finding — fix the hardware or derate the speed knowingly, not by "trying another library".

## Rules

- Prove power and ground at the device before anything else.
- Use a scope for edges and levels, a logic analyzer for protocol — neither replaces the other.
- Check address notation and SPI mode against the datasheet, not example code.
- Implement bus recovery for I²C in firmware.
- Never "fix" an electrical fault with driver reinstalls or reflashing.
- Put actuators in a safe state before probing or scanning buses that control them.

## Examples

**Weak pull-ups:** An I²C sensor worked on a breadboard with short wires but failed on a board with 30 cm of cable at 400 kHz. The scope showed ~900 ns rise times — over the fast-mode 300 ns limit. Replacing the internal pull-ups with 2.2 kΩ externals (sized for the bus capacitance) restored operation.

**Address confusion:** A scanner found the device at 0x68, but the driver used 0xD0 — the datasheet's 8-bit write address. Using the 7-bit address fixed it.

## Common Mistakes

- **Relying on internal pull-ups** for real buses.
- **Mixing 7-bit and 8-bit I²C addresses.**
- **Wrong SPI mode** copied from another device's example.
- **Missing common ground** between boards.
- **Rebooting to clear a hung I²C bus** instead of a bus clear sequence.

## When NOT to Use

- The MCU itself is crashing — use `diagnose-mcu-hard-fault`.
- Designing a new layout for fast buses — use `review-pcb-signal-integrity`.
- Network-level (Ethernet/IP) debugging.
