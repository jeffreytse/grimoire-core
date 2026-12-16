---
name: write-yara-rule
description: Use when turning a malware sample, malicious package, or threat-intel IOC set into a YARA or YARA-X detection rule — or reviewing a ruleset that is slow, fires on clean files, or claims to detect a whole category like "ransomware."
source: VirusTotal, YARA documentation — "Writing rules" and performance guidelines (yara.readthedocs.io); VirusTotal YARA-X documentation (virustotal.github.io/yara-x); Florian Roth, "How to Write Simple but Sound YARA Rules" parts 1–3 (Nextron Systems) and YARA performance guidelines (github.com/Neo23x0/YARA-Performance-Guidelines); trailofbits/skills yara-rule-authoring (CC-BY-SA-4.0)
tags: [yara, malware-detection, threat-intelligence, detection-engineering, false-positives, ioc]
related: [write-static-analysis-rule, apply-known-library-identification, apply-isolated-analysis-environment, design-security-logging, apply-static-before-dynamic-analysis]
---

# Write YARA Rule

Target one specific family or behavior, choose distinctive strings that make good search atoms, gate expensive checks behind cheap ones, document the rule in metadata, and test it against both malicious samples and a goodware corpus before deploying.

## Why This Is Best Practice

**Adopted by:** YARA is the de facto pattern-matching standard for malware research, used by VirusTotal (Retrohunt/Livehunt), EDR vendors, incident responders, and public rule repositories; YARA-X is VirusTotal's Rust rewrite and successor. Published guidance from VirusTotal and Nextron's Florian Roth codifies string selection and performance rules.
**Impact:** A rule matching common strings floods analysts with false positives on system files; a rule with poor atoms can slow scanning of millions of files. A precise rule finds new variants of a family across huge corpora.
**Why best:** YARA scans by extracting short atoms (about 4 bytes) from strings to prefilter; distinctive, non-repetitive strings keep scanning fast and precise. Testing on goodware is the only reliable measure of false-positive rate.

Sources: YARA docs (yara.readthedocs.io); YARA-X docs; Roth, "How to Write Simple but Sound YARA Rules" and YARA-Performance-Guidelines; trailofbits/skills yara-rule-authoring

## Steps

### 1. Define the target narrowly

"LockBit 3.0 configuration decryption routine," not "ransomware." One rule per family or behavior.

### 2. Collect samples and goodware

Gather several samples of the family (different builds) and a clean corpus representative of where the rule will run (OS system files, common installers, popular packages).

### 3. Pick distinctive strings

Prefer: unique mutex names, PDB paths, campaign-specific URLs, custom crypto constants, unusual error messages, distinctive code byte sequences (with wildcards for addresses). Avoid: common API names, library strings, short or repetitive byte runs, function names in minified JS (they get mangled).

### 4. Make good atoms

Each string should contain at least 4 distinctive, non-repeating bytes. Avoid leading wildcards and unbounded regexes; anchor regexes on literal prefixes.

### 5. Order the condition cheapest first

`filesize` bounds → magic bytes (`uint16(0) == 0x5A4D` for PE) → string matches with counts (`2 of ($s*)`) → module checks (`pe`, `dex`, `crx`) last.

### 6. Write metadata

Description, author, date, reference (report or hash), sample hashes, and version. Future maintainers need to know what and why.

### 7. Test both ways

Run against all known samples (must match) and the goodware corpus (must not match). Check scan time on a large set. Iterate.

### 8. Deploy and maintain

Version the rule, track hits, and retire or update rules as the family evolves.

## Rules

- One specific family or behavior per rule.
- Every string is distinctive and atom-friendly.
- Cheap conditions first, modules last.
- No deployment without goodware testing.
- Metadata documents source, samples, and purpose.

## Examples

**Weak rule:** `strings: $a = "CreateRemoteThread" $b = "VirtualAlloc" condition: all of them` — fires on thousands of legitimate binaries.

**Sound rule:** PE magic, `filesize < 2MB`, plus two of: the family's unique mutex name, a hard-coded RC4 key, and a PDB path fragment; tested on 40 samples (all match) and 100k clean files (zero hits).

**Malicious npm package:** Combine `"postinstall"` in `package.json` with a specific exfiltration URL and environment-variable harvesting code — no single generic string alone.

## Common Mistakes

- **Category rules** that match "anything suspicious."
- **Common API or library strings** as primary indicators.
- **Short or repetitive strings** that create slow atoms.
- **Skipping goodware testing.**
- **No metadata** — nobody knows why the rule exists a year later.

## When NOT to Use

- Simple hash-based blocking — a hash list is enough.
- Network traffic detection — use IDS signatures (Suricata/Snort).
- Behavioral detection requiring execution — use sandbox or EDR analytics.
- Source-code bug patterns — use `write-static-analysis-rule`.
