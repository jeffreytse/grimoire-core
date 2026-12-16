---
name: design-structured-content-model
description: Use when designing or refactoring content types in a headless CMS (Sanity, Contentful, Strapi, Payload) or any structured-content store — fields are named after layout (heroBigText, threeColumnSection, redButton), content is copy-pasted between pages, editors pick colors and font sizes, or a redesign or new channel would force a content migration.
source: Sara Wachter-Boettcher, "Content Everywhere" (Rosenfeld Media, 2012); Ann Rockley and Charles Cooper, "Managing Enterprise Content" (2nd ed., 2012); Carrie Hane and Deane Barker, "Designing Connected Content" (New Riders, 2018); Karen McGrane, "Content Strategy for Mobile" (A Book Apart, 2012); sanity-io/agent-toolkit content-modeling-best-practices (MIT)
tags: [content-modeling, headless-cms, structured-content, information-architecture, content-reuse, taxonomy]
related: [design-information-architecture, design-data-model, design-documentation-architecture, design-api-schema-variants]
---

# Design Structured Content Model

Model content by meaning and purpose rather than appearance — typed documents, references for shared content, embedded objects for content that only exists within a parent, and deliberate taxonomies — so the same content survives redesigns and serves any channel.

## Why This Is Best Practice

**Adopted by:** The structured-content approach (often called COPE, "create once, publish everywhere", from NPR's API work) is the foundation of headless CMS platforms and is taught in *Content Everywhere*, *Designing Connected Content*, and *Managing Enterprise Content*; Sanity's official content-modeling skill applies the same principles.
**Impact:** Presentation-shaped models (`BigHeroText`, `LeftSidebar`) must be migrated on every redesign, cannot feed apps, email, or voice, and leave editors making design decisions. Copy-pasted content drifts — prices, bios, and legal text end up with several versions.
**Why best:** Separating what content *is* from how it *looks* puts layout decisions in the front end where they belong, and a single source of truth with references keeps shared content consistent everywhere it appears.

Sources: Wachter-Boettcher (2012); Rockley & Cooper (2012); Hane & Barker (2018); McGrane (2012); sanity-io/agent-toolkit content-modeling-best-practices

## Steps

### 1. Inventory the content, not the pages

List the real things the organization publishes (product, person, event, article, FAQ, location) and their attributes. Pages are views assembled from these, not the model itself.

### 2. Name types and fields by meaning

Apply the redesign test: "If we rebuilt the site from scratch, would this name still make sense?" `headline`, `callToAction`, `features`, `relatedContent` pass; `bigHeroText`, `blueBox`, `threeColumnFeatures`, `mobileImage` fail. Remove fields for font size, color, and column count.

### 3. Decide reference vs embed for each relationship

| Reference when the content... | Embed when the content... |
|---|---|
| is reused in many places (author, product, testimonial) | is unique to its parent (page-specific hero) |
| needs to be managed in one place | does not make sense alone (SEO metadata, address) |
| has its own publish lifecycle | should be a snapshot that must not change later |
| must stay in sync everywhere | is simpler to edit inline |

### 4. Reuse deliberately

- Shared documents for reusable blocks (CTAs, FAQs, legal notices).
- Shared field sets for repeated groups (SEO, social metadata).
- Central taxonomy documents referenced from every type that is tagged.

### 5. Design taxonomies

- Flat tags for loose, many-to-many labels; hierarchical categories for navigation (keep depth shallow); faceted dimensions (color, size, audience) for filtering.
- Use the audience's vocabulary, not internal jargon. Decide who may create new terms.

### 6. Keep rich text structured

Use portable/structured rich text with semantic marks and typed embedded blocks instead of raw HTML, so content can render to web, apps, and plain text.

### 7. Optimize for editors and validate

Group fields, write help text, add validation (required fields, lengths, allowed references) and previews. Never model secrets (API keys, tokens) as content fields — anyone with read access, and every export, sees them.

### 8. Test with real content and a second channel

Enter real examples, then render them in a second context (app card, RSS, email). Anything that cannot be rendered sensibly reveals presentation leaking into the model.

## Rules

- Content is data, not pages — model meaning, not layout.
- One source of truth per piece of content; reference instead of copying.
- NEVER encode colors, sizes, or column counts as content fields.
- NEVER store secrets in content.
- PREFER structured rich text over HTML blobs.

## Examples

**Landing pages:** A model with `heroBigText`, `heroBackgroundColor`, and `threeColumnFeatures` was replaced by `headline`, `image` (with responsive crops), and `features[]` (references to `feature` documents). The redesign to a two-column mobile-first layout needed no content migration.

**Author bios:** Each article embedded the author's name and bio; a job-title change required editing 300 articles. Authors became `person` documents referenced from articles.

**Product filters:** Free-text tags like "red", "Red", and "crimson" broke filtering. Introduced `color`, `size`, and `material` facet documents referenced from products, with editor-controlled term creation.

## Common Mistakes

- **Page-builder sprawl** — dozens of layout blocks that each mirror one design variant.
- **References for everything**, making simple page-specific content painful to edit.
- **Deep category trees** nobody can navigate.
- **Duplicating content per locale or channel** instead of using localized fields or variants.
- **Skipping editor experience** — no help text, no validation, no preview.

## When NOT to Use

- Designing navigation and labeling of a product's UI — use `design-information-architecture`.
- Relational schemas for transactional application data — use `design-data-model`.
- Organizing technical documentation sites — use `design-documentation-architecture`.
