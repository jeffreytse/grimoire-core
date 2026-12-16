---
name: write-concept-storyboard
description: Use when a product concept needs to be communicated or tested as a user story before anything is built — aligning stakeholders, framing a concept review or pitch, or putting an idea in front of users — and slides of features fail to convey why the user would care.
source: IDEO, "The Field Guide to Human-Centered Design" (2015) — storyboards; Jake Knapp, John Zeratsky & Braden Kowitz, "Sprint" (2016) — storyboard step of the Google Ventures design sprint; Bill Buxton, "Sketching User Experiences" (2007); Kevin Cheng, "See What I Mean" (2012); Pixar story spine (Kenn Adams); deanpeters/Product-Manager-Skills storyboard (CC BY-NC-SA 4.0)
tags: [storyboard, concept-validation, product-narrative, ux-design, stakeholder-alignment, low-fidelity-prototype]
related: [write-proto-persona, run-design-sprint, design-user-journey-map, write-prfaq, run-usability-testing]
---

# Write a Concept Storyboard

Tell a product concept as a short sequence of frames following one specific user from their situation, through the problem and its consequence, to using the solution and the life it enables — sketched at low fidelity so it can be critiqued and tested before building.

## Why This Is Best Practice

**Adopted by:** Storyboarding is a standard human-centered design method (IDEO field guide), a formal step of the Google Ventures design sprint, and a recommended low-fidelity sketching technique in interaction design (Buxton).
**Impact:** A story shows the context and motivation that feature lists omit, so stakeholders and test users react to the value of the idea rather than to UI details. It is cheap enough to discard and redo after feedback.
**Why best:** Wireframes and prototypes invite feedback on layout too early; prose specs hide the emotional stakes. A storyboard sits between them — concrete enough to test, rough enough to change.

Sources: IDEO, *Field Guide to Human-Centered Design* (2015); Knapp et al., *Sprint* (2016); Buxton, *Sketching User Experiences* (2007)

## Steps

### 1. Pick one character and one scenario

Use a specific persona (`write-proto-persona`) in a specific situation: "Maya, a freelance designer, the night before a client invoice is due." One story per storyboard.

### 2. Answer the story questions

1. Who is the character and what is their context?
2. What problem or obstacle appears?
3. What happens when it gets worse — the moment the problem really costs them?
4. How do they encounter the solution?
5. What do they do with it, and when do they realize it works?
6. What is life like afterward?

### 3. Lay out six frames

| Frame | Shows |
|-------|-------|
| 1. Character | Who and where, in their normal routine |
| 2. Problem emerges | The trigger or obstacle |
| 3. Stakes | The consequence that makes it urgent |
| 4. Solution appears | How they discover or reach the product, realistically |
| 5. Value moment | Using it and seeing it work |
| 6. After | The improved state, ideally the outcome you would measure |

Three to eight frames is fine; six is a good default. The story spine ("Once upon a time… every day… until one day… because of that… until finally…") is a useful check.

### 4. Write captions, then sketch

One or two sentences per frame describing action and feeling. Sketch with stick figures or simple shapes; show the product only as much as the story needs. Avoid polished visuals that pull attention to UI.

### 5. Test the storyboard

Ask: Would the target user recognize themselves? Is the problem felt, not just stated? Is frame 4 realistic about how they would find the product? Does frame 6 match a measurable outcome?

### 6. Show it to people and listen

Walk stakeholders or target users through it frame by frame; ask what feels true, what is missing, and where they would not behave that way. Revise or abandon the concept based on reactions.

## Rules

- One character, one scenario, one problem per storyboard.
- Problem and stakes before the product appears.
- Low fidelity on purpose.
- Frame 4 must be realistic about discovery and adoption.
- End on an outcome, not a feature.

## Examples

**Invoice-reminder concept:** Six frames show Maya forgetting a client follow-up, cash running short, then an automatic reminder that recovers payment. In testing, freelancers say they would never let a tool email clients without approval, so frame 5 changes to a one-tap review.

**Internal alignment:** A PM storyboards a warehouse picker's shift to explain why scan-free picking matters; executives who had resisted the project grasp the time lost in frame 3 and approve a pilot.

## Common Mistakes

- **Feature tour storyboards** with no problem or stakes.
- **Generic characters** nobody recognizes.
- **Magic discovery** — the user simply "finds" the product.
- **High-fidelity mockups** that invite UI nitpicks.
- **Never showing it to users.**

## When NOT to Use

- Mapping the full current experience across touchpoints — use `design-user-journey-map`.
- Testing interaction details — use a prototype and `run-usability-testing`.
- Defining the product for investment decisions — use `write-prfaq`.
