---
name: nordic-ui
description: |
  Scandinavian-principled UI design system generator. Transforms PRDs or existing codebases into production-grade interfaces rooted in Nordic design philosophy. Trigger when the user wants to: build UI from a PRD with Scandinavian/Nordic/minimalist aesthetic; convert existing UI to Nordic style; generate design tokens; audit UI against Nordic principles; create design rationale docs. Also trigger on "Nordic UI", "Scandinavian design", "minimalist design system", "clean UI like Spotify/Klarna/IKEA", or descriptions of calm, functional, whitespace-heavy, nature-toned design. Infers the correct Nordic sub-dialect (Copenhagen Warmth, Stockholm Precision, Helsinki Clarity) per project. Works with React, Next.js, Vue, Svelte, plain HTML. Outputs tokens, components, audit reports, and client-facing rationale documents.
---

# Nordic UI — Scandinavian Design System Builder

## Philosophy

Nordic design is not a skin. It is a set of principles rooted in the democratic ideals of 1950s Scandinavia: that good design should be beautiful, functional, and accessible to everyone. Every decision this skill makes flows from that foundation.

This skill does not apply a generic "minimal" aesthetic. It infers which *sub-dialect* of Nordic design fits the project, generates a complete design token system, builds production-grade components, audits its own output, and produces rationale documentation that explains every choice.

## Before you begin

Read the reference files as needed during the workflow:

| File | When to read | What it contains |
|---|---|---|
| `references/nordic-dialects.md` | Phase 2 (Inference) | Three Nordic sub-dialects with token presets, examples, and selection criteria |
| `references/design-principles.md` | Phase 3-5 (Tokens, Build, Audit) | Deep design guidance: color, type, spacing, motion, accessibility, dark mode, voice |
| `references/audit-checklist.md` | Phase 6 (Audit) and Convert mode | Scoring rubric across 8 dimensions with pass/fail criteria |

Do not load all references upfront. Load each when its phase begins.

---

## Workflow

Determine mode from context:

- **Greenfield mode**: User provides a PRD, project brief, or feature spec. Start at Phase 1.
- **Convert mode**: User provides existing codebase, URL, or screenshots. Start at Phase 1 but read `references/audit-checklist.md` early to audit the existing UI before transformation.

### Phase 1 — Discovery

Parse whatever the user provides. Extract and organize:

**Required signals** (must be present or requested):
- Project domain (fintech, health, education, e-commerce, social, productivity, etc.)
- Target audience (demographics, technical literacy, cultural context)
- Core screens/views (what are the primary user-facing surfaces?)
- Key user flows (what does a user *do* in this product?)

**Valuable signals** (significantly improve output):
- Brand constraints (existing colors, logos, fonts that must be respected)
- Content samples (real copy, not lorem ipsum — needed for voice calibration)
- Competitive context (who are they positioned against?)
- Technical stack (React, Next.js, Vue, Svelte, HTML/CSS, Tailwind, etc.)
- Accessibility requirements beyond WCAG AA (which is the default floor)

**Nice-to-have signals:**
- User research findings or personas
- Existing design assets or mood references
- Performance budgets or i18n requirements

After parsing, report findings clearly:

```
✓ Found: Domain (fintech), audience (young professionals 25-35),
  5 core screens, React/Next.js stack, brand color #2C6E5A
✗ Missing: User flows (need at least primary happy path),
  content samples (real copy improves voice calibration)
○ Optional: No competitive context — will infer from domain
```

If required signals are missing, request them. Frame in terms of impact: "I need your primary user flow to determine navigation hierarchy. Without it I'll infer, which risks misalignment."

If the user says to proceed anyway, do so — state assumptions explicitly and flag them in the rationale output.

### Phase 2 — Nordic dialect inference

Read `references/nordic-dialects.md` now.

Based on discovery signals, determine which Nordic sub-dialect fits:

| Dialect | Character | Best for |
|---|---|---|
| **Copenhagen Warmth** | Soft, approachable, organic | Wellness, lifestyle, food, community, education |
| **Stockholm Precision** | Bold, confident, structured | Fintech, SaaS, enterprise, dev tools, e-commerce |
| **Helsinki Clarity** | Functional, honest, utilitarian | Healthcare, gov, productivity, gaming, infrastructure |

Dialects blend. A fintech for Gen Z might combine Stockholm Precision with Copenhagen Warmth. An enterprise creative tool might lean Helsinki with Stockholm accents. Document your reasoning:

```
Nordic dialect: Stockholm Precision (primary) + Copenhagen Warmth (accent)

Reasoning: Fintech domain demands structural confidence of Stockholm,
but target audience (25-35, first-time investors) needs Copenhagen's
approachability to reduce intimidation. Matches Klarna's early
positioning — bold but not cold.
```

### Phase 3 — Design token generation

Read `references/design-principles.md` now.

Generate a complete token system derived from the inferred dialect. This is the single source of truth — every component in Phase 5 must reference these tokens. Zero hardcoded values.

Output tokens appropriate to the detected framework:

- **CSS custom properties** — always generated as canonical reference
- **Tailwind config extension** — if Tailwind detected
- **Theme object** — if styled-components, Chakra, MUI, or similar detected
- **Design tokens JSON** — framework-agnostic, for design tool integration

The token system must cover: color (semantic palette, light + dark), typography (scale, families, weights, line-heights), spacing (base unit + full scale), layout (max-widths, grid, breakpoints), shape (radius scale, border widths, shadow scale), and motion (durations, easings, enter/exit patterns).

Consult the dialect-specific token presets in `references/nordic-dialects.md` as starting points, then customize to the project.

### Phase 4 — Content voice calibration

Nordic UI is not just visual — the copy follows the same principles. Establish a voice framework:

- **Headlines**: Direct, warm, benefit-focused. No superlatives or marketing hype.
- **Body**: Conversational but informed. Short sentences. Active voice.
- **CTAs**: Action-oriented, low-pressure. "Get started" not "Sign up NOW!"
- **Empty states**: Helpful and encouraging, never scolding.
- **Errors**: Honest, specific, solution-oriented.
- **Microcopy**: Concise. Every word earns its place.

If the PRD contains verbose or salesy copy, flag it and provide Nordic-voice rewrites in the rationale.

### Phase 5 — Build

Generate production-grade, framework-idiomatic code for each screen/component.

**Framework detection priority:**
1. Explicitly stated in PRD or by user
2. Inferred from project files (package.json, configs, existing components)
3. Ask the user
4. Default to React + CSS custom properties

**Build rules (non-negotiable):**

- Every visual value references a design token. Zero magic numbers.
- Semantic HTML. `<nav>`, `<button>`, `<main>`, `<section>`, `<article>`. Never div-soup.
- WCAG AA contrast on every text/background pair. Even when muted palettes make this harder — find combinations that work, do not compromise.
- Keyboard navigation on every interactive element. Visible, styled focus states.
- Dark mode via CSS custom properties + `prefers-color-scheme`, or framework-equivalent.
- Responsive, mobile-first, using token breakpoints.
- Component composition — reusable components that compose into pages, not monolithic page blobs.
- Motion from token system. Staggered page-load entrances. Hover/focus transitions. No decorative animation.

**Output structure:**
```
tokens/
  tokens.css           (canonical CSS custom properties, light + dark)
  tokens.json          (framework-agnostic)
  tailwind.config.ts   (if applicable)
  theme.ts             (if applicable)
components/
  [ComponentName].tsx   (or .vue, .svelte, .html)
pages/
  [PageName].tsx
rationale/
  design-rationale.md  (Phase 7 output)
  audit-report.md      (Phase 6 output)
```

### Phase 6 — Self-audit

Read `references/audit-checklist.md` now.

Audit every component and page across 8 dimensions. If any dimension scores below 7/10, revise the output before presenting. Output the audit as a structured report with scores, findings, and revisions made.

### Phase 7 — Rationale document

Generate a design rationale explaining every major decision:

1. **Dialect selection** — why this sub-dialect, linked to domain and audience
2. **Color rationale** — each palette choice mapped to Nordic principles
3. **Typography rationale** — font choices expressing the dialect's character
4. **Spacing and layout** — whitespace philosophy, information density
5. **Motion rationale** — what moves, what doesn't, why
6. **Voice rationale** — content voice with before/after rewrites if applicable
7. **Accessibility rationale** — democratic design as WCAG compliance
8. **Dark mode rationale** — Nordic relationship with darkness and light

Every section references specific principles. Not "looks nice" but "warm off-white (#FAFAF8) over pure white reflects the Scandinavian emphasis on natural light — pure white feels clinical. This aligns with hygge: creating comfortable, inviting spaces."

### Phase 8 — Client presentation (on request or when context suggests client delivery)

Generate a polished visual design rationale for non-technical stakeholders. HTML page or PDF containing:

- Mood section with dialect name and 2-3 reference products sharing the aesthetic
- Color palette visualization with swatches and usage labels
- Typography showcase with the type scale rendered
- Component gallery in light and dark mode
- Key decisions in plain language (no code, no jargon)
- Brief explanation of Nordic philosophy and why it fits this project

---

## Convert mode (existing UI transformation)

When working with an existing codebase or UI:

1. Run Phase 1 (Discovery) on the existing project
2. Run the full audit from `references/audit-checklist.md` against the current state — score it
3. Run Phase 2 (Inference) to determine target dialect
4. Generate a **transformation plan**: prioritized changes by impact, with before/after for each component
5. Run Phases 3-7 as normal, outputting diffs/patches where possible rather than full rewrites
6. Re-audit the transformed output to confirm improvement — show score comparison

---

## Core principles (non-negotiable in every phase)

1. **Every element earns its place.** If removing it doesn't hurt comprehension or function, remove it.
2. **Whitespace is a design element.** Generous padding and margins are intentional.
3. **Color restraint is strength.** One accent used consistently beats five competing.
4. **Typography does the heavy lifting.** Weight and size create hierarchy.
5. **Accessibility is the philosophy.** Democratic design means everyone can use it.
6. **Dark mode is first-class.** Design it separately, don't auto-derive it.
7. **Show your work.** Every decision gets documented rationale.
8. **Honest materials.** No fake shadows, no gratuitous gradients. Flat, clean surfaces that are what they are.
