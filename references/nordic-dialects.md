# Nordic Dialects Reference

## Table of contents

1. [Dialect overview](#dialect-overview)
2. [Copenhagen Warmth](#copenhagen-warmth)
3. [Stockholm Precision](#stockholm-precision)
4. [Helsinki Clarity](#helsinki-clarity)
5. [Blending dialects](#blending-dialects)
6. [Selection decision tree](#selection-decision-tree)

---

## Dialect overview

Nordic design is not monolithic. Three distinct traditions emerged from the cultural, climatic, and industrial histories of the Scandinavian region. Each produces interfaces that are unmistakably Nordic but feel meaningfully different.

The dialects differ across five axes:

| Axis | Copenhagen | Stockholm | Helsinki |
|---|---|---|---|
| Warmth | High — inviting, soft | Medium — confident, clean | Low — honest, direct |
| Density | Spacious, breathing | Structured, gridded | Compact, efficient |
| Color | Warm neutrals, earthy accents | Bold accent on neutral base | Muted palette, functional color |
| Motion | Gentle, organic ease | Crisp, purposeful | Minimal, only when functional |
| Voice | Friendly, conversational | Bold, declarative | Factual, concise |

---

## Copenhagen Warmth

**Character:** Hygge in digital form. Soft edges, warm tones, generous breathing room. Feels like a well-lit Scandinavian café — inviting, calm, unhurried. Prioritizes emotional comfort alongside functionality.

**Reference products:** Vivino, Pleo, Too Good To Go, Lunar, Joe & The Juice app

**Best for:** Wellness and health platforms, food and lifestyle, community and social, education and learning, personal finance (consumer-facing), creative tools for non-technical users

### Token presets

**Color (light mode):**
- Background primary: `#FAF9F6` (warm parchment)
- Background secondary: `#F2EFEA` (oat)
- Background tertiary: `#E8E4DD` (linen)
- Text primary: `#2C2824` (warm charcoal, never pure black)
- Text secondary: `#6B6560` (warm gray)
- Text tertiary: `#9C9690` (muted)
- Accent primary: `#B4704A` (terracotta) or `#5C7A5E` (sage) or `#8B6D4B` (walnut)
- Accent secondary: derive from primary at 15% opacity for backgrounds
- Border default: `rgba(44, 40, 36, 0.08)`
- Border strong: `rgba(44, 40, 36, 0.15)`

**Color (dark mode):**
- Background primary: `#1C1A17` (warm dark)
- Background secondary: `#252220` (warm surface)
- Background tertiary: `#2E2B28` (warm elevated)
- Text primary: `#E8E4DD` (linen)
- Text secondary: `#9C9690`
- Accent: lighten primary accent by 15% for readability

**Typography:**
- Display: DM Serif Display, Fraunces, Lora, or Playfair Display — serif with personality but not ornate
- Body: DM Sans, Outfit, or Satoshi — warm sans-serif with rounded terminals
- Mono: JetBrains Mono or IBM Plex Mono (only if code is involved)
- Scale emphasis: larger display sizes (36-48px headlines), generous line-height (1.6-1.7 body)
- Weight range: 300 (light) to 500 (medium). Avoid bold (700) — use size for emphasis instead

**Spacing:**
- Base unit: 4px
- Component padding: generous. Cards: 24-32px. Sections: 64-96px vertical.
- Element gaps: 12-16px between related elements, 24-32px between groups
- Page margins: 5-8% of viewport width

**Shape:**
- Border radius: 12-16px for cards, 8-10px for inputs/buttons, 999px for pills
- Borders: 0.5-1px, always warm-toned (never pure gray)
- Shadows: subtle warm shadows allowed — `0 2px 8px rgba(44, 40, 36, 0.06)`. Max one level.

**Motion:**
- Easing: `cubic-bezier(0.4, 0, 0.2, 1)` — smooth, organic
- Duration: 250-400ms for transitions, 500-700ms for entrances
- Character: gentle fade-ups, soft scaling. Nothing snaps.

**Voice:**
- Headlines: warm and inviting. "Find your next favorite" not "Discover premium selections"
- CTAs: friendly. "Let's go" / "Try it free" / "Show me"
- Errors: empathetic. "That didn't work — let's try again"

---

## Stockholm Precision

**Character:** The confidence of a well-tailored suit. Clean lines, intentional contrast, bold typography on a minimal canvas. Every pixel deliberate. Feels like a Stockholm design studio — polished, modern, unapologetically bold.

**Reference products:** Spotify, Klarna, Epidemic Sound, Kry, Northvolt, Tink

**Best for:** Fintech and payments, SaaS and enterprise, developer tools, e-commerce, media and entertainment, B2B platforms

### Token presets

**Color (light mode):**
- Background primary: `#FAFAFA` (cool white)
- Background secondary: `#F5F5F5` (light gray)
- Background tertiary: `#EBEBEB` (mid gray)
- Text primary: `#121212` (near-black)
- Text secondary: `#6B6B6B` (neutral gray)
- Text tertiary: `#9C9C9C` (muted)
- Accent primary: bold and singular — `#1DB954` (Spotify green), `#FF5A7E` (Klarna pink), `#2563EB` (precision blue), or `#E84D1A` (signal orange). Pick ONE.
- Accent secondary: accent at 10% opacity for backgrounds
- Border default: `rgba(0, 0, 0, 0.08)`
- Border strong: `rgba(0, 0, 0, 0.16)`

**Color (dark mode):**
- Background primary: `#0A0A0A` (near-black, can go darker than Copenhagen)
- Background secondary: `#141414`
- Background tertiary: `#1E1E1E`
- Text primary: `#F5F5F5`
- Text secondary: `#9C9C9C`
- Accent: same hue, slightly desaturated. Accent-on-dark backgrounds work well here.

**Typography:**
- Display: Syne, Space Grotesk, Clash Display, General Sans, or Cabinet Grotesk — geometric sans with character
- Body: Inter (exception to the "no Inter" rule only when paired with a distinctive display font), Graphik, Söhne, Untitled Sans
- Mono: Berkeley Mono, Geist Mono, JetBrains Mono
- Scale emphasis: strong contrast between display (32-56px) and body (15-16px)
- Weight range: 400 (regular) to 700 (bold). Stockholm uses bold confidently.

**Spacing:**
- Base unit: 4px
- Component padding: structured. Cards: 20-24px. Sections: 48-80px vertical.
- Element gaps: 8-12px between related, 20-24px between groups
- Page margins: 4-6% of viewport width, or fixed 24-48px

**Shape:**
- Border radius: 8-12px for cards, 6-8px for inputs/buttons, 999px for pills/badges
- Borders: 0.5px, neutral
- Shadows: almost never. If used: `0 1px 3px rgba(0, 0, 0, 0.04)`. Prefer borders to shadows.

**Motion:**
- Easing: `cubic-bezier(0.2, 0, 0, 1)` — snappy, intentional
- Duration: 150-250ms for transitions, 300-500ms for entrances
- Character: precise transforms and opacity. Quick, decisive. Staggered reveals for lists.

**Voice:**
- Headlines: bold and declarative. "Your money, your rules" / "Built for scale"
- CTAs: confident. "Get started" / "Start free" / "See plans"
- Errors: direct. "Payment failed. Check your card details."

---

## Helsinki Clarity

**Character:** Engineering-grade honesty. No pretense, no decoration, just the clearest possible path to the user's goal. Feels like a Finnish sauna — stripped down to essentials, functional, surprisingly comfortable in its directness.

**Reference products:** Wolt, Supercell, Replit (Finnish-influenced), Oura, Nokia Health, Kone

**Best for:** Healthcare and medical, government and civic, productivity and project management, gaming and interactive, infrastructure and IoT, developer-facing tools, data-heavy applications

### Token presets

**Color (light mode):**
- Background primary: `#FFFFFF` (pure white — Helsinki doesn't warm it)
- Background secondary: `#F7F7F7` (cool light gray)
- Background tertiary: `#EEEEEE` (mid gray)
- Text primary: `#1A1A1A` (near-black)
- Text secondary: `#5F5F5F` (functional gray)
- Text tertiary: `#8F8F8F` (muted)
- Accent primary: functional, not decorative — `#0066FF` (utility blue), `#00875A` (system green), or `#6B4FBB` (productive purple)
- Accent secondary: accent at 8% opacity for backgrounds
- Border default: `rgba(0, 0, 0, 0.1)`
- Border strong: `rgba(0, 0, 0, 0.2)`

**Color (dark mode):**
- Background primary: `#111111`
- Background secondary: `#1A1A1A`
- Background tertiary: `#222222`
- Text primary: `#EEEEEE`
- Text secondary: `#8F8F8F`
- Accent: maintain same hue and saturation — Helsinki accents are functional and must stay readable

**Typography:**
- Display and body: same family. Helsinki uses one font. Suisse Int'l, Akkurat, GT America, Basis Grotesque, or Instrument Sans
- Mono: Fira Code, Source Code Pro, IBM Plex Mono
- Scale emphasis: moderate contrast. Display (24-36px), body (14-16px). Information density is higher.
- Weight range: 400 (regular) to 600 (semibold). Not light (feels weak), not bold (feels shouty).

**Spacing:**
- Base unit: 4px
- Component padding: efficient. Cards: 16-20px. Sections: 32-56px vertical.
- Element gaps: 8px between related, 16-20px between groups
- Page margins: 3-5% or fixed 16-32px. Helsinki wastes no viewport.

**Shape:**
- Border radius: 4-8px for cards, 4-6px for inputs/buttons, 999px for status badges only
- Borders: 1px, neutral. Helsinki uses borders functionally — to separate, not decorate.
- Shadows: never for decoration. Functional shadow only for dropdowns/popovers: `0 4px 12px rgba(0, 0, 0, 0.1)`

**Motion:**
- Easing: `cubic-bezier(0.25, 0.1, 0.25, 1)` — linear-feeling, no drama
- Duration: 100-200ms for transitions. Entrances optional and fast (200-300ms).
- Character: opacity changes and minimal transforms. No sliding, no scaling. Things appear; they don't arrive.

**Voice:**
- Headlines: factual. "Track your health" / "Manage your fleet" / "Build and deploy"
- CTAs: action-verb-first. "Log in" / "Create project" / "Download report"
- Errors: precise. "Session expired. Log in to continue."

---

## Blending dialects

Most real projects blend two dialects — a primary that sets the overall feel and a secondary that softens or sharpens specific areas.

**How to blend:**

1. **Primary dialect controls:** base colors, typography choice, spacing density, overall motion character
2. **Secondary dialect influences:** accent warmth/coolness, voice tone, specific component treatments (e.g., Copenhagen card styling in a Stockholm layout)

**Common blends:**

| Blend | Effect | Example use |
|---|---|---|
| Stockholm + Copenhagen | Bold structure, warm touch | Consumer fintech, lifestyle e-commerce |
| Helsinki + Stockholm | Functional core, polished surface | Enterprise SaaS, premium dev tools |
| Copenhagen + Helsinki | Warm aesthetic, efficient layout | Health apps, educational platforms |

**Blending rules:**
- Token values come from the primary dialect unless the secondary's value better serves the specific component context
- Typography always comes from the primary — mixing font strategies across dialects creates visual chaos
- Color temperature (warm vs cool neutrals) comes from the primary
- Motion can borrow: a Helsinki-primary project can use Copenhagen entrance animations for onboarding flows where warmth matters

---

## Selection decision tree

Use this when the signals are ambiguous:

```
Is the product consumer-facing or B2B?
├── Consumer → Does it involve money, media, or shopping?
│   ├── Yes → Stockholm Precision
│   └── No → Is it about wellbeing, food, community, or learning?
│       ├── Yes → Copenhagen Warmth
│       └── No → Stockholm Precision (default consumer)
├── B2B → Is the user a developer or technical operator?
│   ├── Yes → Helsinki Clarity
│   └── No → Is it dashboard/analytics heavy?
│       ├── Yes → Helsinki Clarity + Stockholm accent
│       └── No → Stockholm Precision + Helsinki accent
└── Internal tool / Gov / Healthcare
    └── Helsinki Clarity (always)
```

When the decision tree gives a clear answer but your instinct disagrees, trust the instinct — but document why. The tree is a starting point, not a verdict.
