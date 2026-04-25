# Nordic Design Principles — Deep Reference

## Table of contents

1. [Color theory](#color-theory)
2. [Typography](#typography)
3. [Spacing and whitespace](#spacing-and-whitespace)
4. [Layout](#layout)
5. [Motion](#motion)
6. [Accessibility](#accessibility)
7. [Dark mode](#dark-mode)
8. [Content voice](#content-voice)
9. [Imagery and iconography](#imagery-and-iconography)
10. [Anti-patterns](#anti-patterns)

---

## Color theory

Nordic color philosophy emerges from the relationship between long dark winters and the craving for natural light. Interfaces should feel like a well-lit Scandinavian room in winter: bright but not harsh, warm but not heavy.

### Foundation palette construction

Build the palette in layers:

**Layer 1 — Base (60-70% of surface area)**
The background tones. These set the emotional temperature of the entire interface.
- Warm Nordic: off-whites derived from natural materials — parchment, linen, oat, birch. Hex range: `#FAF9F6` to `#F2EFEA`
- Cool Nordic: pure whites and blue-grays — snow, stone, steel. Hex range: `#FAFAFA` to `#F5F5F5`
- Never use `#FFFFFF` as the primary background unless using Helsinki Clarity dialect. Pure white is clinical. Warm it even 2-3 degrees.

**Layer 2 — Text (25-35% of visual weight)**
Text colors carry the information. Nordic text is never pure black (`#000000`).
- Warm text: `#1A1816` to `#2C2824`. Charcoal with a brown/amber undertone.
- Cool text: `#0A0A0A` to `#121212`. Near-black with neutral undertone.
- The gap between primary and secondary text should be at least 30% lightness difference for hierarchy to feel effortless.

**Layer 3 — Accent (5-10% of surface area maximum)**
Nordic accent colors are restrained. One accent color, used consistently across the entire interface. The accent draws attention precisely because it's rare.
- Choose an accent that has a natural or material quality — terracotta, sage, ocean, clay, amber, moss, stone blue
- Avoid neon, electric, or candy-saturated colors unless the Stockholm Precision dialect specifically calls for a bold brand accent (Spotify green, Klarna pink)
- Generate the full accent ramp: 50 (background tint at 8-10% opacity), 100, 200, 400 (the main accent), 600 (darkened for hover), 800-900 (text on accent backgrounds)

**Layer 4 — Semantic colors**
Success, warning, danger, and info states. These must exist but should feel part of the palette, not bolted on.
- Desaturate standard semantic colors by 10-20% to match the overall restraint
- Success: sage or muted green, not electric green
- Warning: amber or warm ochre, not bright yellow
- Danger: brick or muted red, not fire engine red
- Info: slate blue or steel, not electric blue

### Contrast rules

WCAG AA minimum (4.5:1 for normal text, 3:1 for large text) is non-negotiable. The challenge with muted Nordic palettes is maintaining this while keeping the aesthetic.

Techniques:
- Use darker text stops (800-900) on light accent backgrounds rather than the accent's own mid-tone
- For light text on dark backgrounds, use the 100 stop, not pure white
- Test every text/background combination. Muted palettes create more contrast failures than saturated ones.
- Interactive elements (links, buttons) need 3:1 contrast against surrounding text to be distinguishable

---

## Typography

Nordic typography is where hierarchy happens. Without bold colors competing for attention, type size, weight, and spacing carry the entire information architecture.

### Font selection criteria

**Display fonts** should have:
- Clean, geometric or humanist construction
- Distinctive character that identifies the product — the font IS the brand personality
- Clear difference from the body font to create hierarchy without relying on color
- Wide range of weights available (at minimum: light, regular, medium, bold)

**Body fonts** should have:
- Excellent readability at 14-16px
- Generous x-height (lowercase letters are tall relative to caps)
- Clear distinction between similar characters (Il1, O0, rn/m)
- Good rendering across operating systems and screen densities

**Never use for Nordic UI:**
- Arial, Helvetica (too generic, no character)
- Inter as the sole font (overused in AI-generated interfaces — exception: paired with a distinctive display font in Stockholm dialect)
- Roboto (too Google-specific)
- Comic Sans, Papyrus, Impact (obviously)
- Any font with decorative serifs for body text — serifs in Nordic UI are for display only (Copenhagen Warmth) or avoided entirely

### Type scale

Use a modular scale with a ratio between 1.2 (minor third) and 1.333 (perfect fourth). Nordic scales tend toward the tighter end — dramatic size jumps feel un-Nordic.

Recommended scale (base 16px, ratio 1.25):
```
xs:    12px  — captions, labels, metadata
sm:    14px  — secondary text, table content
base:  16px  — body text
md:    20px  — lead paragraphs, card titles
lg:    24px  — section headings
xl:    32px  — page titles
2xl:   40px  — hero headings (Copenhagen/Stockholm)
3xl:   48px  — display (Stockholm Precision only)
```

Helsinki Clarity compresses the top of the scale — rarely going above 32px. Copenhagen Warmth expands it — 48px display text is comfortable. Stockholm Precision uses the full range.

### Line height

- Body text: 1.6-1.7 (generous, airy, easy to read)
- Headings: 1.15-1.25 (tighter, more impactful)
- Captions/labels: 1.4-1.5

### Letter spacing

- Body: 0 to 0.01em (natural)
- Headings: -0.01 to -0.02em (slightly tight, more cohesive)
- Uppercase labels: 0.06 to 0.12em (expanded, a defining Nordic detail)
- Never track body text wider than 0.02em — it reduces readability

### Weight as hierarchy

Nordic design uses weight changes more than color changes for emphasis:
- Regular (400) for body text
- Medium (500) for emphasis and interactive labels
- Semibold (600) for headings (Helsinki)
- Bold (700) for headings (Stockholm only)
- Light (300) for display text (Copenhagen only — creates elegance at large sizes)

---

## Spacing and whitespace

Whitespace is the defining visual characteristic of Nordic UI. It is not empty — it is a deliberate structural element that creates calm, directs attention, and signals quality.

### The whitespace philosophy

In Scandinavian interior design, rooms feel spacious because they contain fewer objects with more space between them. The same principle applies to interfaces:
- Fewer elements per screen, with more breathing room
- Generous padding inside containers
- Clear separation between content groups
- Margins that feel luxurious, not wasteful

### Spacing scale

Use a 4px base unit. Generate the scale:
```
0:    0px
1:    4px    — micro gaps (icon to text)
2:    8px    — tight gaps (related items in a row)
3:    12px   — compact gaps (list items, form fields)
4:    16px   — default gap (card content, between paragraphs)
5:    20px   — comfortable gap
6:    24px   — section padding, card padding (compact)
8:    32px   — card padding (standard), group separation
10:   40px   — section gaps (compact)
12:   48px   — section gaps (standard)
16:   64px   — major section breaks
20:   80px   — page section padding
24:   96px   — hero section vertical padding
```

### Density by dialect

- **Copenhagen**: most spacious. Hero sections: 96px+ vertical padding. Card padding: 28-32px. Use the upper end of every range.
- **Stockholm**: balanced. Hero: 64-80px. Card: 20-24px. Structured grid with consistent gutters.
- **Helsinki**: most compact. Hero: 48-64px. Card: 16-20px. Efficient use of space without feeling cramped.

### The 60% rule

A good Nordic screen should be roughly 60% whitespace and 40% content at desktop widths. If your layout feels dense, remove content before reducing spacing.

---

## Layout

### Grid system

- 12-column grid at desktop (1024px+)
- 8-column at tablet (768px-1023px)
- 4-column at mobile (<768px)
- Gutter: 16-24px depending on dialect
- Max content width: 1080-1200px. Nordic layouts do not stretch to fill ultrawide screens.

### Content width for readability

- Body text measure (line length): 55-75 characters. This is non-negotiable — longer lines reduce reading speed and comprehension.
- For a 16px font, this means max-width on text blocks of roughly 580-680px.
- Full-width text at desktop widths is an anti-pattern.

### Asymmetry and breathing room

Nordic layouts often use asymmetric grids — a wider content column with a narrower sidebar or empty margin. This creates visual interest without decoration:
- 7/12 + 5/12 (content + supporting)
- 8/12 + 4/12 (content + narrow sidebar)
- 6/12 + 6/12 only when two items are genuinely equal

### Navigation patterns

- Top navigation is standard. Minimal items (4-6 max).
- Side navigation for complex apps (dashboards, admin panels).
- Navigation labels are short, clear, lowercase or sentence case. Never ALL CAPS in nav.
- Active state: subtle — a 2px bottom border or background tint. Not a color explosion.

---

## Motion

Nordic motion is restrained, purposeful, and organic. It serves comprehension, not entertainment.

### When to animate

- **Page transitions**: fade + subtle translateY on route changes
- **Element entrances**: staggered fade-up on page load for content blocks
- **State changes**: smooth transitions for hover, focus, active states
- **Micro-interactions**: button press feedback, toggle switches, checkbox fills
- **Loading states**: subtle skeleton shimmer or gentle pulse, never spinning logos

### When NOT to animate

- Decorative animations (floating elements, parallax backgrounds, particle effects)
- Attention-seeking bounces, shakes, or elastic effects
- Scroll-triggered animations on every element (one or two key moments per page, max)
- Navigation transitions (nav items should respond instantly)

### Duration guidelines

```
Instant:    0ms          — hover color changes on simple elements
Fast:       100-150ms    — button press, toggle, checkbox
Normal:     200-300ms    — page element transitions, dropdown open
Gentle:     400-500ms    — page entrance, modal appear
Slow:       600-800ms    — complex staggered reveals (Copenhagen only)
```

### Easing

- Entrance: `ease-out` or `cubic-bezier(0.0, 0.0, 0.2, 1)` — arrives decisively, doesn't linger
- Exit: `ease-in` or `cubic-bezier(0.4, 0.0, 1, 1)` — leaves without fuss
- Continuous: `ease-in-out` for loops or ongoing states
- Never: `linear` (feels mechanical), `bounce`/`elastic` (feels playful in a way that undermines Nordic calm)

### Stagger pattern for page load

A defining Nordic detail: content blocks enter sequentially with 50-80ms delays.

```css
.content-block {
  opacity: 0;
  transform: translateY(12px);
  animation: fadeUp 500ms ease-out forwards;
}
.content-block:nth-child(1) { animation-delay: 0ms; }
.content-block:nth-child(2) { animation-delay: 60ms; }
.content-block:nth-child(3) { animation-delay: 120ms; }

@keyframes fadeUp {
  to { opacity: 1; transform: translateY(0); }
}
```

---

## Accessibility

Scandinavian design was born from the democratic ideal that good design is for everyone. Accessibility is not a compliance checkbox — it is the foundational philosophy.

### Non-negotiable requirements

- **WCAG AA contrast**: 4.5:1 for normal text, 3:1 for large text (18px+ or 14px bold+). Test every combination.
- **Semantic HTML**: use the correct elements. `<button>` not `<div onclick>`. `<nav>` not `<div class="nav">`.
- **Keyboard navigation**: every interactive element reachable via Tab. Logical tab order. Visible focus indicators.
- **Focus indicators**: styled, visible, consistent. Use a 2px outline with 2px offset in the accent color: `outline: 2px solid var(--accent); outline-offset: 2px;`
- **Screen reader text**: visually hidden labels for icon-only buttons. `aria-label` on interactive elements without visible text.
- **Reduced motion**: always wrap entrance animations in `@media (prefers-reduced-motion: no-preference)`. Users who request reduced motion get instant state changes.
- **Color independence**: never use color alone to convey information. Add icons, text, or pattern to reinforce meaning.

### Nordic-specific accessibility considerations

Muted color palettes are the primary risk area. Specifically:
- Light gray text on off-white backgrounds often fails AA. Always verify.
- Accent colors at their mid-range (400 step) often fail on white backgrounds. Use 600+ for text.
- Dark mode with warm dark backgrounds: ensure sufficient contrast between background levels.
- Placeholder text in inputs: use a color that passes 4.5:1 contrast OR ensure the label is always visible (floating label pattern is preferred).

### Touch targets

- Minimum 44x44px for touch targets (buttons, links, form controls)
- Minimum 36x36px for non-critical interactive elements
- 8px minimum gap between adjacent touch targets

---

## Dark mode

In Scandinavia, winter means 6-8 hours of daylight. The relationship with darkness is intimate and nuanced. Nordic dark mode is not "light mode with colors inverted" — it is a separately designed surface that embraces darkness as a natural state.

### Design principles for dark mode

1. **Warm darks, not pure black.** `#0A0A0A` is the darkest acceptable primary background in Copenhagen. `#111111` for Helsinki. Pure `#000000` is never used — it creates too harsh a contrast boundary and feels lifeless.

2. **Elevation through lightness.** In light mode, elevated surfaces are white against a gray page. In dark mode, elevated surfaces are lighter grays against a dark page. Elevation = lighter, not darker.

3. **Reduce accent saturation.** Vibrant accent colors feel harsh on dark backgrounds. Desaturate accents by 10-15% in dark mode, or lighten them slightly to maintain readability without glowing.

4. **Increase border visibility.** Borders that work at 8% opacity in light mode may need 12-15% opacity in dark mode. Borders are more important in dark mode because shadow cues are invisible.

5. **Soften text.** Primary text in dark mode should not be pure white. Use `#E8E4DD` (warm) or `#EEEEEE` (cool) to reduce eye strain.

6. **Rethink imagery.** Full-color photography can feel jarring on dark backgrounds. Consider reducing image saturation or adding a subtle dark overlay in dark mode.

### Implementation pattern

```css
:root {
  --bg-primary: #FAF9F6;
  --bg-secondary: #F2EFEA;
  --text-primary: #2C2824;
  --text-secondary: #6B6560;
  --accent: #B4704A;
  --border: rgba(44, 40, 36, 0.08);
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg-primary: #1C1A17;
    --bg-secondary: #252220;
    --text-primary: #E8E4DD;
    --text-secondary: #9C9690;
    --accent: #C4856A;
    --border: rgba(232, 228, 221, 0.1);
  }
}
```

Always provide a manual toggle in addition to system preference. The toggle state should persist (localStorage or cookie).

---

## Content voice

Nordic voice is an extension of the visual principles: clear, direct, warm, and respectful of the user's intelligence.

### Voice principles

1. **Say less, mean more.** Every word earns its place. If a heading works in 3 words, don't use 6.
2. **Be direct, not blunt.** "Your payment didn't go through" is direct. "PAYMENT FAILED" is blunt.
3. **Respect intelligence.** Don't over-explain. The user doesn't need "Click the button below to proceed to the next step." They need "Continue."
4. **Warm ≠ casual.** Copenhagen voice is warm but not slangy. Stockholm voice is confident but not aggressive. Helsinki voice is direct but not cold.
5. **No marketing speak.** "Revolutionary AI-powered platform" → "A smarter way to manage your finances." Remove every superlative, every "leveraging," every "cutting-edge."

### Specific patterns

**Page titles**: One clear noun phrase or short sentence. "Your dashboard" / "Account settings" / "Find your next home"

**Section headings**: Describe what the section does, not what it is. "Track your spending" not "Financial Overview Module"

**Button text**: Verb-first, 1-3 words. "Save changes" / "Send invite" / "Download report". Never "Click here."

**Empty states**: Guide the next action. "No projects yet. Create your first one." Not "Nothing to display."

**Loading states**: Brief or silent. A skeleton UI or subtle spinner. Never "Please wait while we load your data..."

**Error messages**: What happened + what to do. "We couldn't save your changes. Check your connection and try again." Not "Error 500: Internal Server Error."

**Confirmation messages**: Confirm what happened. "Changes saved." Not "Your changes have been successfully saved to our servers!"

---

## Imagery and iconography

### Photography

- Natural light, muted color grading, real environments (not stock-photo-perfect)
- Desaturated 5-15% from camera output
- Consistent color temperature across all images in a product
- People should look real: diverse, natural expressions, not posed catalog shots

### Iconography

- Stroke-based icons, 1.5-2px weight, consistent across the set
- Rounded line caps and joins for Copenhagen, square for Helsinki, either for Stockholm
- Recommended icon sets: Lucide (excellent for Nordic), Phosphor, Heroicons (outline variant)
- Never mix icon sets in a single product
- Icon size: 16px for inline, 20px for navigation, 24px for feature highlights. Consistent per context.

### Illustration

- Flat, geometric illustration style if illustration is needed
- Limited palette (2-3 colors from the design tokens)
- Abstract or spatial rather than figurative
- Used sparingly — Nordic UI prefers typography and whitespace over illustration

---

## Anti-patterns

Things that break the Nordic aesthetic regardless of dialect:

1. **Gradients as decoration.** A gradient background, gradient text, gradient buttons. These signal "2018 SaaS landing page" not "Nordic design."
2. **More than one accent color at the same visual weight.** One accent. If a second color is needed, it should be a desaturated variant or a semantic color.
3. **Emoji as UI elements.** Emoji in content (messaging, social) is fine. Emoji as feature icons, section markers, or status indicators is not Nordic.
4. **Card shadows without purpose.** If everything has a shadow, nothing is elevated. Shadows should appear only on truly elevated elements (dropdowns, modals, popovers).
5. **Rounded everything.** 999px border-radius on every rectangle. Pills are for small badges and buttons, not cards and containers.
6. **Centered body text.** Center alignment is for short headlines and hero text. Body paragraphs are always left-aligned.
7. **Decorative borders and dividers.** Ornamental rules, fancy separators, gradient borders. A 0.5px solid line or whitespace is the only separator.
8. **Busy footer.** Nordic footers are minimal: essential links, copyright, maybe a newsletter signup. Not a sitemap.
9. **Hero carousels and auto-play.** Static hero with one clear message. Carousels dilute attention and undermine the "every element earns its place" principle.
10. **Hover effects that transform layout.** Hover should change color, opacity, or add a subtle translate. It should never resize, reflow, or restructure content around the element.
