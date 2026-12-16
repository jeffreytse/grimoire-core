---
name: design-generative-art-system
description: Use when creating algorithmic or generative art in code (p5.js, Processing, three.js, shaders, Python) and outputs look like random noise, can't be reproduced after you find a good one, have no controls to explore variations, or the code is a pattern from a tutorial rather than an expression of an idea.
source: Matt Pearson, "Generative Art — A Practical Guide Using Processing" (Manning, 2011); Casey Reas & Ben Fry, "Processing — A Programming Handbook for Visual Designers and Artists" (MIT Press, 2nd ed., 2014); p5.js reference — randomSeed() and noiseSeed() (p5js.org); Art Blocks artist documentation — deterministic hash-seeded outputs; Tyler Hobbs, essays on generative art practice (tylerxhobbs.com); anthropics/skills algorithmic-art (Apache-2.0)
tags: [generative-art, creative-coding, p5js, seeded-randomness, parametric-design, algorithmic-art, reproducibility]
related: [design-digital-art-workflow, design-data-visualization]
---

# Design Generative Art System

Write a short statement of the system's idea, express it as rules and forces rather than a picked pattern, make every output reproducible from a seed, expose the tunable parameters, and curate by exploring the seed and parameter space.

## Why This Is Best Practice

**Adopted by:** Generative artists working on long-form platforms such as Art Blocks build deterministic, hash-seeded algorithms whose every output must stand on its own; Pearson's and Reas & Fry's texts teach creative coding as systems of rules with controlled randomness; p5.js and Processing provide `randomSeed`/`noiseSeed` for exactly this purpose. Anthropic's algorithmic-art skill encodes the same philosophy → seeded algorithm → parameter explorer workflow.
**Impact:** Unseeded randomness means the best output you ever saw is gone on refresh. Without exposed parameters, exploring the system's range means editing code for each change. Without a governing idea, results read as decoration — the "random dots and Perlin noise" look.
**Why best:** Picking a technique from a menu ("let's do a flow field") produces tutorial-like work. Starting from an idea, then choosing processes that express it, gives coherence; seeds and parameters turn one sketch into an explorable series you can curate.

Sources: Pearson (2011); Reas & Fry (2014); p5.js reference; Art Blocks docs; Hobbs essays; anthropics/skills algorithmic-art

## Steps

### 1. Write the system's idea

Name it in a word or two and describe in a few paragraphs how it behaves: what processes, forces, or rules; how it evolves; where order and chaos meet. If there's a brief, find the subtle conceptual thread in it — a reference people familiar with the subject will feel without it being literal.

### 2. Choose processes that express the idea

Derive the algorithm from the idea, not from a catalogue:
- Organic emergence → accumulation, growth, constrained random walks, feedback.
- Mathematical beauty → ratios, harmonics, precise geometry.
- Controlled chaos → bounded variation, thresholds, phase transitions.

### 3. Seed everything

All randomness flows from one seed (`randomSeed(seed); noiseSeed(seed);`, or a PRNG seeded from a hash). Same seed + same parameters = identical output, always. Avoid unseeded sources (`Math.random()`, time) in the drawing path.

### 4. Expose parameters, not pattern types

Ask "what qualities of this system should be tunable?" — quantities, scales, speeds, probabilities, ratios, angles, thresholds, palette. Collect them in one `params` object; drive the whole sketch from it.

### 5. Build an explorer

Controls for the parameters (sliders, color pickers as the work needs), seed display, previous/next/random seed, jump-to-seed, regenerate, reset. A gallery of thumbnails across seeds helps judge range.

### 6. Tune for craft

Balance complexity against visual noise; choose a deliberate palette rather than random RGB; keep hierarchy and flow within randomness; keep animation smooth.

### 7. Curate across seeds

Look at many seeds. If a large share are weak, tighten parameter ranges or rules rather than cherry-picking one good output. Record seeds and parameter sets of selected pieces.

## Rules

- Idea first, technique second.
- One seed controls all randomness; outputs are reproducible.
- Parameters are named qualities of the system, centralized.
- Judge the system across many seeds, not one lucky render.
- Palette and composition are designed, not randomized wholesale.

## Examples

**"Tidal memory" brief for a coastal museum:** Idea — sediment layered by repeated tides. System — particles advected by a slowly phase-shifting noise field, depositing translucent strata; tide period and deposit opacity as parameters. Seed 4127 selected for the print; parameters saved alongside.

**Fixing irreproducibility:** A sketch used `Math.random()` for particle starts and p5's `random()` elsewhere; a favorite render couldn't be recreated. Routing all randomness through seeded `random()` made every output recoverable from its seed.

## Common Mistakes

- **Starting from a technique** ("flow field") with no idea behind it.
- **Unseeded randomness** anywhere in the drawing path.
- **Magic numbers scattered** through code instead of a params object.
- **Fully random palettes** that clash.
- **Cherry-picking** one seed from a system that mostly produces weak outputs.

## When NOT to Use

- Hand-made digital illustration or painting — use `design-digital-art-workflow`.
- Data visualization, where position and color must encode data faithfully rather than express an aesthetic.
- Procedural content for games, where gameplay constraints dominate the design.
