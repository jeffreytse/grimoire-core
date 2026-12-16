---
name: diagnose-mcu-hard-fault
description: Use when a microcontroller crashes with a HardFault, panic, or exception, reset-loops, resets after hours in the field, will not boot after flashing, or a debug probe cannot attach — on ARM Cortex-M, ESP32, RISC-V, or similar — and the tempting fix is to reflash, mass-erase, or add delays.
source: ARM, "ARMv7-M Architecture Reference Manual" and "Cortex-M3/M4 Devices Generic User Guide" — fault status registers (CFSR, HFSR, MMFAR, BFAR) and exception stacking; ARM application note AN209 "Using Cortex-M3/M4/M7 Fault Exceptions"; Joseph Yiu, "The Definitive Guide to ARM Cortex-M3 and Cortex-M4 Processors" (3rd ed., 2014); Espressif ESP-IDF docs — panic handler and core dumps; wedsamuel1230/embedded-engineering-skills fault-and-boot-recovery (MIT)
tags: [embedded, hardfault, cortex-m, firmware-debugging, boot-recovery, reset-cause, crash-analysis]
related: [diagnose-embedded-bus-failure, plan-board-bring-up, design-hardware-safe-state, apply-hypothesis-driven-debugging, bisect-regression]
---

# Diagnose MCU Hard Fault

Capture the fault evidence and the exact binary before anything else, decode the fault registers and stacked frame to a cause class, then fix boot or flash problems with the least destructive recovery the target supports.

## Why This Is Best Practice

**Adopted by:** ARM's architecture manuals and AN209 document the fault status registers and stacked exception frame specifically so a crash can be decoded after the fact; Yiu's Cortex-M guide teaches fault-handler capture as standard practice; Espressif ships a panic handler and core-dump facility for the same purpose.
**Impact:** Rebooting, rebuilding, or reflashing first destroys the register state, reset reason, and binary match that identify the cause. Mass-erase and unprotect operations can wipe calibration data, provisioning keys, and device identity irreversibly.
**Why best:** Fault registers usually narrow a crash to a class (bad pointer, stack overflow, unaligned access, invalid instruction, imprecise bus error) and an address. Combined with the exact ELF, this replaces guesswork with a short list of hypotheses.

Sources: ARMv7-M ARM; ARM AN209; Yiu (2014); ESP-IDF fault handling docs; wedsamuel1230/embedded-engineering-skills

## Steps

### 1. Preserve evidence first

Before rebooting or rebuilding, save: the console log or register dump, reset reason register, firmware version, the **exact** ELF and map file that was running (same build, not just same filename), board revision, and build flags. Without the matching ELF, addresses are meaningless.

### 2. Capture faults in firmware

Install a fault handler that copies the stacked frame (R0–R3, R12, LR, PC, xPSR) and the fault registers (CFSR, HFSR, MMFAR, BFAR, plus SP) into memory that survives reset (no-init RAM or flash), and reports them on the next boot. On ESP32, enable core dumps to flash.

### 3. Decode the fault class

On Cortex-M3/M4/M7, read CFSR bits:
- **MemManage** (MMFSR): MPU violation; MMFAR valid if `MMARVALID`.
- **BusFault** (BFSR): `PRECISERR` with valid BFAR points at the bad access; `IMPRECISERR` means the stacked PC is *after* the faulting store (often a write buffer) — disable write buffering temporarily to make it precise; `STKERR`/`UNSTKERR` indicate stack corruption or overflow.
- **UsageFault** (UFSR): `UNDEFINSTR`, `INVSTATE` (bad function pointer, Thumb bit clear), `UNALIGNED`, `DIVBYZERO` (if trapping enabled).
- HFSR `FORCED` means a configurable fault escalated — look at CFSR for the real cause.
Cortex-M0/M0+ lack CFSR; rely on the stacked PC/LR and disassembly. ARMv8-M adds SecureFault.

### 4. Map addresses to code

Use `addr2line -e app.elf <PC>` and `<LR>` on the exact ELF, disassemble around the PC, and check SP against stack bounds. A stacked PC is where the fault was detected, not necessarily where memory was corrupted; use watchpoints to catch the original overwrite.

### 5. Classify resets and boot failures

Read the reset cause: power-on, brown-out, watchdog, software, external pin. A watchdog or brown-out reset is a different investigation from a fault. For non-booting boards: check supply, reset line, boot-mode straps, clock, then image placement (linker address vs. flash offset, vector table location, bootloader slot), image signature, and readout protection state.

### 6. Recover with the least destructive action

Order: connect under reset → reflash application only → bootloader recovery mode → erase affected sectors → mass erase / option-byte unprotect. Before any erase, back up calibration, serial numbers, keys, and user data. Never disable signature or anti-rollback checks to "get it booting".

### 7. Confirm the fix

Reproduce with the fault handler active, apply one fix, and run a soak test that checks for unexpected resets, watchdog events, and heap/stack high-water marks.

## Rules

- Evidence (registers, reset cause, exact ELF) is captured before any reset or rebuild.
- Decode against the exact binary that ran.
- Treat HardFault escalation as a symptom; find the configurable fault underneath.
- Imprecise bus faults require making accesses precise before trusting the PC.
- Use the least destructive recovery; back up irreplaceable data first.
- A debugger connection can halt actuators — put hardware in a safe state first.

## Examples

**Stack overflow:** A device crashed after hours with `STKERR` set and SP just below the task stack. The RTOS stack high-water mark showed a JSON parser using deep recursion on large payloads. Stack size was increased and the parser made iterative; an MPU guard region now faults immediately on overflow.

**Bad function pointer:** `INVSTATE` with PC = 0x08004A10 (even address) — a callback table entry had been overwritten by a buffer overrun in an adjacent array. A data watchpoint on the table caught the overrunning `memcpy`.

## Common Mistakes

- **Reflashing first** and losing the evidence.
- **Symbolizing with a newer build** of the same filename.
- **Trusting the PC for imprecise bus errors.**
- **Mass-erasing a locked board** and wiping calibration or keys.
- **Adding delays** until the crash disappears.

## When NOT to Use

- A peripheral or bus that never responds — use `diagnose-embedded-bus-failure`.
- Power-related resets (brown-out) — investigate the supply with `design-power-rail`.
- Application-level logic bugs with no crash — use ordinary debugging and tests.
