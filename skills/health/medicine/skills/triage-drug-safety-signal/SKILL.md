---
name: triage-drug-safety-signal
description: Use when a suspected adverse reaction to a marketed drug, device, or supplement surfaces — from case reports, spontaneous-report databases such as FAERS, social media, or a clinician's observation — and someone must decide whether it is a new signal worth escalating, an already-labelled effect, or noise.
source: CIOMS Working Group VIII, "Practical Aspects of Signal Detection in Pharmacovigilance" (2010); EMA, Guideline on Good Pharmacovigilance Practices (GVP) Module IX — Signal Management; Evans, Waller & Davis, "Use of proportional reporting ratios (PRRs) for signal generation from spontaneous adverse drug reaction reports" (Pharmacoepidemiology and Drug Safety, 2001); US FDA FAERS public dashboard disclaimers; WHO-UMC causality assessment system; firecrawl/skills alexandria post-marketing-safety-signal-triage, adverse-event-signal-triage-for-a-marketed-drug, drug-shortage-impact-assessment (ISC)
tags: [pharmacovigilance, signal-detection, adverse-events, drug-safety, faers, disproportionality]
related: [apply-evidence-hierarchy, run-cited-desk-research, design-differential-diagnosis]
---

# Triage Drug Safety Signal

Check the current label first, then weigh spontaneous reports against a comparator, look for confounders and reporting biases, consult literature and other regulators, and classify the signal as labelled, unconfirmed, or worth escalating.

## Why This Is Best Practice

**Adopted by:** Regulators (FDA, EMA, MHRA) and every marketing-authorisation holder run signal management under ICH and GVP Module IX, following the CIOMS VIII framework of detection, validation, prioritisation, and assessment.
**Impact:** Structured triage catches true new risks early while preventing alarm over effects already on the label or artefacts of reporting surges.
**Why best:** Raw report counts are the most common misuse of pharmacovigilance data. Spontaneous reports have no denominator, are subject to stimulated and notoriety reporting, and cannot establish causation; FDA states this explicitly for FAERS.

Sources: CIOMS VIII (2010); EMA GVP Module IX; Evans et al. (2001); FDA FAERS; WHO-UMC

## Steps

### 1. Define the drug–event pair precisely

Generic name (and all brand names), formulation, and the reaction mapped to a standard term (MedDRA preferred term) plus synonyms.

### 2. Read the current label as the baseline

Check boxed warnings, warnings and precautions, and adverse-reactions sections for the event or related terms. A labelled event is not a new signal, but a change in severity, frequency, or population may be.

### 3. Pull spontaneous reports

Query the drug–event pair in the relevant database (FAERS, EudraVigilance public data, VigiBase via VigiAccess). Record report count, seriousness, outcomes, reporter type, time to onset, dechallenge/rechallenge information, and concomitant drugs.

### 4. Compare against a baseline, not zero

Run the same event for one or two comparators in the class, and compute a disproportionality measure such as the proportional reporting ratio (PRR) or reporting odds ratio. Evans et al. proposed a screening threshold of PRR ≥ 2 with chi-squared ≥ 4 and at least 3 cases. Disproportionality flags a hypothesis; it does not measure risk.

### 5. Look for confounders and biases

- **Confounding by indication** — is the event a feature of the disease being treated?
- **Concomitant drugs** known to cause the event.
- **Stimulated reporting** — media coverage, litigation, or a recent label change inflating reports.
- **Duplicates** and literature cases reported more than once.
- **Weber effect** — reporting peaks in the first years after launch.

### 6. Check literature and other regulators

Search case reports and pharmacovigilance studies; check whether other regulators have issued safety communications, restrictions, or withdrawals; list ongoing studies that could capture the event prospectively.

### 7. Assess individual cases where available

For the strongest cases, apply WHO-UMC causality categories (certain, probable, possible, unlikely) using temporal relationship, dechallenge, rechallenge, and alternative explanations.

### 8. Classify and recommend

| Outcome | Meaning | Next step |
|---------|---------|-----------|
| Labelled, no change | Known effect, consistent profile | Routine monitoring |
| Unconfirmed / weak | Few cases, confounded, or no disproportionality | Watch; recheck at a set date |
| Potential signal | Disproportionate, plausible, cases with good information | Request full case series; escalate to safety committee or regulator per procedure |

Write a signal table — event, labelled or not, report count and seriousness, comparator result, published cases — and state plainly that report counts are not incidence.

## Rules

- Label first; it is the baseline.
- Never present report counts as incidence or proof of causation.
- Always compare against a comparator or background.
- Name confounders and reporting biases explicitly.
- Disproportionality generates hypotheses; case assessment and studies test them.
- Escalate through the organisation's pharmacovigilance procedure, not ad hoc.

## Examples

**Suspected pancreatitis with a GLP-1 agonist (illustrative):** Pancreatitis already appears in warnings and precautions. FAERS reports are elevated relative to a DPP-4 comparator, but a spike follows media coverage, and many cases have gallstones or alcohol use recorded. Classification: labelled, no change in pattern; continue routine monitoring and note stimulated reporting.

**Unlabelled skin reaction with a new antiepileptic (illustrative):** Seven serious reports, PRR above screening threshold versus class comparators, three with positive dechallenge, two published case reports, none labelled. Classification: potential signal; request full case series and escalate.

## Common Mistakes

- **"500 reports, so it's dangerous"** — no denominator, no comparator.
- **Ignoring indication** — events caused by the disease attributed to the drug.
- **Missing synonyms** — the event split across several terms.
- **Counting duplicate reports.**
- **Treating absence of reports as proof of safety** for rarely used products.

## When NOT to Use

- Diagnosing an individual patient — use `design-differential-diagnosis` and clinical judgment.
- Medication safety in pregnancy for a specific patient — use `audit-pregnancy-medication-safety`.
- Formal regulatory signal assessment — this is a triage step feeding it, not a replacement.

This supports professional safety review and is not medical advice; patients should consult their clinician or pharmacist about side effects.
