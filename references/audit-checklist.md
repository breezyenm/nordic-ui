# Nordic UI Audit Checklist

## Overview

This rubric scores a UI across 8 dimensions of Nordic design quality. Each dimension is scored 1-10. The minimum passing score per dimension is 7/10. The minimum overall passing score is 60/80 (75%).

Use this checklist in two contexts:
- **Self-audit (Phase 6)**: Score your own output before presenting to the user. Revise anything below 7.
- **Convert mode audit**: Score an existing UI to establish baseline, then score the transformation to show improvement.

---

## Dimension 1: Color discipline (10 pts)

| Score | Criteria |
|---|---|
| 9-10 | Single accent color used consistently. Full semantic palette. Warm or cool neutrals consistent throughout. No stray colors. Background has intentional warmth/coolness. |
| 7-8 | Accent color consistent. Minor inconsistencies in neutral tones. Semantic colors present but slightly off-palette. |
| 5-6 | Two accent colors competing. Some hardcoded colors outside the token system. Neutrals inconsistent. |
| 3-4 | Multiple competing accent colors. Gradients used decoratively. Colors feel arbitrary. |
| 1-2 | No discernible color system. Rainbow palette. Pure black text on pure white background. |

**Check:**
- [ ] Is there exactly one primary accent color?
- [ ] Are all neutrals consistently warm OR cool (not mixed)?
- [ ] Are semantic colors (success, warning, danger) desaturated to fit the palette?
- [ ] Is the background intentionally warmed or cooled (not default `#FFFFFF` unless Helsinki)?
- [ ] Are there zero hardcoded color values outside the token system?
- [ ] Does the dark mode have separately designed colors (not auto-inverted)?

---

## Dimension 2: Typography quality (10 pts)

| Score | Criteria |
|---|---|
| 9-10 | Distinctive font pairing. Clear hierarchy through size and weight alone. Consistent scale. Generous line-height. No decorative fonts in body. Proper letter-spacing on uppercase labels. |
| 7-8 | Good font choice. Hierarchy clear. Minor inconsistencies in scale application. |
| 5-6 | Generic font (Inter, Roboto alone). Hierarchy relies on color or decoration rather than size/weight. |
| 3-4 | Multiple unrelated fonts. Inconsistent sizing. Poor line-height. Decorative fonts used for body text. |
| 1-2 | System default fonts. No hierarchy. Hard to read. |

**Check:**
- [ ] Are fonts distinctive and appropriate to the dialect? (Not Arial, not bare Inter)
- [ ] Does hierarchy work with size and weight only? (Cover accent color and test)
- [ ] Is body line-height 1.6-1.7?
- [ ] Is heading line-height 1.15-1.25?
- [ ] Is body text measure (line length) 55-75 characters?
- [ ] Are uppercase labels letter-spaced 0.06em+?
- [ ] Is there a clear type scale with consistent ratios?

---

## Dimension 3: Whitespace and spacing (10 pts)

| Score | Criteria |
|---|---|
| 9-10 | Generous, intentional whitespace. Clear spatial grouping. Consistent spacing scale. Screen feels ~60% whitespace at desktop. Nothing feels cramped. |
| 7-8 | Good whitespace. Minor areas of inconsistent spacing. Overall feels open. |
| 5-6 | Adequate spacing but not generous. Some areas feel crowded. Inconsistent gaps. |
| 3-4 | Dense layout. Elements too close together. Spacing feels arbitrary. |
| 1-2 | Cramped. No clear spacing system. Wall-to-wall content. |

**Check:**
- [ ] Do all spacing values come from a consistent scale (4px base)?
- [ ] Is there generous padding inside cards and containers?
- [ ] Are section gaps large enough to create clear visual separation?
- [ ] Is the page roughly 60% whitespace at desktop widths?
- [ ] Does the spacing increase proportionally with container importance?
- [ ] Are there no orphaned tight gaps next to generous spaces?

---

## Dimension 4: Functional minimalism (10 pts)

| Score | Criteria |
|---|---|
| 9-10 | Every element serves a clear purpose. Nothing decorative without function. Clean, uncluttered screens. Progressive disclosure where appropriate. Removal of any element would reduce comprehension. |
| 7-8 | Mostly minimal. One or two decorative elements that don't add function. |
| 5-6 | Some visual clutter. Decorative borders, dividers, or backgrounds that don't serve hierarchy. Redundant elements. |
| 3-4 | Significant decoration. Gradients, unnecessary illustrations, ornamental elements. Multiple CTAs competing. |
| 1-2 | Cluttered. Many elements with no clear purpose. Visual noise everywhere. |

**Check:**
- [ ] Can any element be removed without losing comprehension or function?
- [ ] Are there decorative gradients, borders, or backgrounds?
- [ ] Are dividers used only where whitespace alone cannot separate?
- [ ] Is each screen focused on one primary action?
- [ ] Are there zero auto-playing carousels or hero sliders?
- [ ] Do cards and components contain only necessary information?

---

## Dimension 5: Accessibility (10 pts)

| Score | Criteria |
|---|---|
| 9-10 | WCAG AA on all text/bg combinations. Semantic HTML throughout. Full keyboard navigation with visible focus states. Color never sole information carrier. `prefers-reduced-motion` respected. Touch targets 44px+. Screen reader compatible. |
| 7-8 | AA contrast met. Semantic HTML mostly correct. Keyboard works. Minor gaps in focus styling or ARIA labels. |
| 5-6 | Some contrast failures. Mix of semantic and div-soup. Keyboard navigation mostly works but focus states invisible. |
| 3-4 | Multiple contrast failures. Poor semantic HTML. Keyboard navigation broken. No ARIA labels. |
| 1-2 | Contrast fails on primary text. Entirely div-based. No keyboard support. Not screen reader compatible. |

**Check:**
- [ ] Does every text/background combination pass WCAG AA (4.5:1 normal, 3:1 large)?
- [ ] Is every interactive element a semantic element (`<button>`, `<a>`, `<input>`, etc.)?
- [ ] Can every interactive element be reached via Tab in logical order?
- [ ] Are focus indicators visible and styled (not browser default blue outline)?
- [ ] Do icon-only buttons have `aria-label` or visually hidden text?
- [ ] Is entrance animation wrapped in `@media (prefers-reduced-motion: no-preference)`?
- [ ] Are touch targets at least 44x44px with 8px gaps?
- [ ] Is color never the sole carrier of meaning (always reinforced with text/icon)?

---

## Dimension 6: Dark mode quality (10 pts)

| Score | Criteria |
|---|---|
| 9-10 | Separately designed dark palette. Warm darks (not pure black). Accent colors adjusted. Text softened (not pure white). Borders recalibrated. Elevation correctly reversed. Manual toggle + system pref. |
| 7-8 | Good dark mode. Minor issues (one or two pure black backgrounds, or accent not adjusted). |
| 5-6 | Functional but auto-derived. Feels like "inverted light mode" in places. Some contrast issues. |
| 3-4 | Dark mode has contrast failures. Pure black backgrounds. Harsh white text. Accents glare. |
| 1-2 | No dark mode, or broken dark mode. |

**Check:**
- [ ] Is the darkest background warmer than pure black (`#000000`)?
- [ ] Is primary text softer than pure white (`#FFFFFF`)?
- [ ] Are accent colors slightly desaturated or lightened for dark backgrounds?
- [ ] Are borders more visible in dark mode (higher opacity)?
- [ ] Does elevation work correctly (lighter = more elevated)?
- [ ] Is there both `prefers-color-scheme` support AND a manual toggle?
- [ ] Does imagery work on dark backgrounds (no harsh bright photos)?

---

## Dimension 7: Content voice (10 pts)

| Score | Criteria |
|---|---|
| 9-10 | All copy follows Nordic voice principles. Direct, warm, concise. No marketing fluff. Microcopy is thoughtful. Error messages are helpful. CTAs are clear verb phrases. Empty states guide next action. |
| 7-8 | Voice mostly consistent. Minor instances of verbose or salesy copy. |
| 5-6 | Mix of Nordic voice and generic web copy. Some superlatives or marketing language. |
| 3-4 | Predominantly generic web copy. "Click here to learn more." "Revolutionary platform." |
| 1-2 | Lorem ipsum or no content consideration. Aggressive marketing tone. |

**Check:**
- [ ] Are headings 5 words or fewer where possible?
- [ ] Are CTAs verb-first, 1-3 words?
- [ ] Are there zero instances of "click here"?
- [ ] Are error messages specific about what happened and what to do?
- [ ] Do empty states guide the user to the next action?
- [ ] Is there zero marketing hyperbole (revolutionary, cutting-edge, leveraging, etc.)?
- [ ] Does the voice match the inferred dialect (warm/bold/direct)?

---

## Dimension 8: Motion and interaction (10 pts)

| Score | Criteria |
|---|---|
| 9-10 | Restrained, purposeful motion. Smooth page entrances with stagger. Consistent hover/focus transitions. No decorative animation. Correct easing curves. Duration appropriate. Reduced motion fallback. |
| 7-8 | Good motion. Minor inconsistencies in timing or easing. All functional. |
| 5-6 | Some unnecessary animation. Inconsistent durations. Missing reduced motion support. |
| 3-4 | Over-animated. Bounce/elastic effects. Parallax or scroll-jacking. Distracting. |
| 1-2 | No motion at all, or every element animated chaotically. |

**Check:**
- [ ] Do page elements enter with a staggered fade-up or similar subtle animation?
- [ ] Are all durations within dialect range (see design-principles.md)?
- [ ] Is easing `ease-out` for entrances, `ease-in` for exits?
- [ ] Are hover/focus transitions consistent across all interactive elements?
- [ ] Are there zero bounce, elastic, or parallax effects?
- [ ] Is all entrance animation in `@media (prefers-reduced-motion: no-preference)`?
- [ ] Do interactive elements have press feedback (scale(0.98) or similar)?

---

## Scoring summary template

```markdown
## Nordic UI Audit — [Project Name]

| Dimension | Score | Notes |
|---|---|---|
| Color discipline | /10 | |
| Typography quality | /10 | |
| Whitespace and spacing | /10 | |
| Functional minimalism | /10 | |
| Accessibility | /10 | |
| Dark mode quality | /10 | |
| Content voice | /10 | |
| Motion and interaction | /10 | |
| **Total** | **/80** | |

### Dimensions below threshold (< 7):
[List each with specific issues and required fixes]

### Strengths:
[What's working well]

### Revision plan:
[Ordered list of changes to bring all dimensions to 7+]
```

---

## Convert mode: before/after comparison

When auditing an existing UI for transformation, run the audit twice:

1. **Baseline audit**: Score the existing UI. Document specific issues per dimension.
2. **Target audit**: After transformation, re-score. Every dimension should improve or maintain.

Present as a comparison:

```markdown
| Dimension | Before | After | Delta |
|---|---|---|---|
| Color discipline | 4 | 9 | +5 |
| Typography quality | 5 | 8 | +3 |
| ... | ... | ... | ... |
| **Total** | **38/80** | **68/80** | **+30** |
```

This gives the user (and their clients) a clear, quantified view of improvement.
