<!-- stardust:provenance
  writtenBy: stardust:direct
  writtenAt: 2026-10-15T08:54:36Z
  againstInput: "uplift presales redesign — three variants per stardust/direction.md"
  againstDirection: stardust/direction.md
  variant: C
  readArtifacts:
    - stardust/state.json
    - stardust/direction.md
    - stardust/uplift-improvements.md
    - stardust/uplift-questions.md
    - stardust/current/PRODUCT.md
    - stardust/current/DESIGN.md
    - stardust/current/DESIGN.json
    - stardust/current/_brand-extraction.json
    - stardust/current/brand-review.html
    - stardust/current/pages/home.json
  synthesizedInputs: []
  stardustVersion: 0.29.1
  mode: target (Mode A, brand-faithful)
-->
---
name: "Dunkin' Creamers — Variant C (kinetic display caps)"
description: "What if the shouted two-beat caps moved like a menu board flipping to today’s order?"
colors:
  dunkin-pink: "#c63663"
  dunkin-orange: "#ef6a00"
  coffee-brown: "#3e342f"
  white: "#ffffff"
  dot-grey: "#efefef"
typography:
  heading-xxl:
    fontFamily: "DunkinSans-ExtraBold, Arial, sans-serif"
    fontSize: "clamp(56px, 6.7vw, 96px)"
    fontWeight: 400
    lineHeight: 0.95
    letterSpacing: "normal"
  heading-xl:
    fontFamily: "DunkinSans-ExtraBold, Arial, sans-serif"
    fontSize: "clamp(40px, 3.9vw, 56px)"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "normal"
  heading-lg:
    fontFamily: "DunkinSans-ExtraBold, Arial, sans-serif"
    fontSize: "40px"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: "normal"
  heading-md:
    fontFamily: "DunkinSans-ExtraBold, Arial, sans-serif"
    fontSize: "28px"
    fontWeight: 400
    lineHeight: 1.29
    letterSpacing: "normal"
  tagline:
    fontFamily: "DunkinSerif-Bold, Georgia, serif"
    fontSize: "28px"
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: "normal"
  label:
    fontFamily: "DunkinSans-ExtraBold, Arial, sans-serif"
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: "normal"
  nav:
    fontFamily: "DunkinSans-ExtraBold, Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "normal"
  body-lg:
    fontFamily: "DunkinSans-Medium, Arial, sans-serif"
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "normal"
  body:
    fontFamily: "DunkinSans-Medium, Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "normal"
  body-sm:
    fontFamily: "DunkinSans-Medium, Arial, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.71
    letterSpacing: "normal"
  meta:
    fontFamily: "DunkinSerif-Bold, Georgia, serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: "normal"
  legal:
    fontFamily: "DunkinSans-Medium, Arial, sans-serif"
    fontSize: "10px"
    fontWeight: 400
    lineHeight: 2
    letterSpacing: "normal"
rounded:
  primary: "40px"
  pill-nav: "100px"
  none: "0px"
  circle: "50%"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "40px"
  "2xl": "64px"
  section: "48px"
  section-tablet: "36px"
  section-mobile: "24px"
components:
  button-primary:
    backgroundColor: "{colors.dunkin-pink}"
    textColor: "{colors.white}"
    typography: "{typography.label}"
    rounded: "{rounded.primary}"
    padding: "0 40px"
    height: "48px"
  button-primary-hover:
    backgroundColor: "{colors.coffee-brown}"
    textColor: "{colors.white}"
  button-nav:
    backgroundColor: "{colors.dunkin-pink}"
    textColor: "{colors.white}"
    typography: "{typography.nav}"
    rounded: "{rounded.pill-nav}"
    padding: "10px 24px"
  button-nav-hover:
    backgroundColor: "{colors.coffee-brown}"
    textColor: "{colors.white}"
  nav-link:
    textColor: "{colors.coffee-brown}"
    typography: "{typography.nav}"
  nav-link-hover:
    textColor: "{colors.dunkin-pink}"
  recipe-card:
    backgroundColor: "{colors.white}"
    rounded: "{rounded.none}"
    padding: "24px 32px 32px"
  recipe-title:
    textColor: "{colors.dunkin-pink}"
    typography: "{typography.heading-md}"
  tag-seasonal:
    backgroundColor: "{colors.dunkin-pink}"
    textColor: "{colors.white}"
    typography: "{typography.label}"
    rounded: "{rounded.primary}"
    padding: "6px 20px"
  link:
    textColor: "{colors.dunkin-pink}"
    typography: "{typography.body}"
  button-on-orange:
    backgroundColor: "{colors.coffee-brown}"
    textColor: "{colors.white}"
    typography: "{typography.label}"
    rounded: "{rounded.primary}"
    padding: "0 40px"
    height: "48px"
  button-on-orange-hover:
    backgroundColor: "{colors.white}"
    textColor: "{colors.coffee-brown}"
  band-head:
    textColor: "{colors.coffee-brown}"
    typography: "{typography.heading-xl}"
    padding: "0 0 24px"
---

# Design System: Dunkin' Creamers — Variant C (kinetic display caps)

## Overview

**Creative North Star: "The Menu Board Flips to Your Order"**

The same sections as A, in the same order, with one captured trait made the page's structural voice: DunkinSans-ExtraBold display caps. Today they reach display scale exactly once, in the h1. Here every major band opens with a full-width display-caps head, and the page moves the way a counter menu board does: it flips to today's order.

The bet is motion, in the kinetic-display register. The two-beat h1 unmasks one beat at a time (EXTRA CREAMY. then EXTRA SWEET.); band heads wipe in left to right as they scroll into view; one signage row carries the three captured flavour names; recipe numbers flip like a board before landing. Every move resolves to a readable static end state, without JavaScript and under reduced motion. The serif tagline stays still. Density tightens to the menu-board rhythm (48 / 36 / 24px), within the multi-section floor.

**Key Characteristics:**
- Display caps promoted: 96px h1, 56px band-head strips, 28px titles.
- Kinetic-display register: letter unmask, scroll wipes, one signage marquee, numeral flips.
- Same palette roles and colour rules as A; motion carries the change, not colour.
- Packed density for a menu-board rhythm (48 / 36 / 24px section padding).
- Full prefers-reduced-motion neutralisation and a no-JS static end state.

## Colors

The captured palette exactly as A uses it; in C the colour holds still so the type can move.

### Primary
- **Dunkin' Pink** — role *Go Pink* (`dunkin-pink`, #c63663): As A: CTA fills on white, recipe-band ground, tagline, recipe titles.

### Secondary
- **Dunkin' Orange** — role *Menu-Board Orange* (`dunkin-orange`, #ef6a00): As A: the h1, hero lower ground, seasonal and retail band grounds; display caps ≥ 28px only.

### Neutral
- **Coffee Brown** — role *Coffee* (`coffee-brown`, #3e342f): As A, plus the band-head strips on white grounds.
- **White** — role *Cup White* (`white`, #ffffff): As A; band-head strips on pink and orange bands are white.
- **Dot Grey** — role *Saucer Grey* (`dot-grey`, #efefef): Utility neutral only.

### Named Rules
**The Band Rule.** Sections are flat full-bleed colour bands, one message per band. No gradients, no tints, no ramp steps as fills.

**The Pink-Means-Go Rule.** On white grounds every call to action is a pink pill that turns coffee on hover. Off white, the pill changes to the colour that clears 3:1 against its ground — never pink on orange (1.64:1) or pink on coffee (2.37:1).

**The Large-Orange Rule.** Orange carries text only as DunkinSans-ExtraBold at 28px or larger: orange caps on white (3.12:1) or coffee (3.88:1), or white caps on orange (3.12:1). Body copy and sub-lines never sit on orange or in orange; a link on orange is white ExtraBold ≥ 28px, underlined (improvements #1, #5).

## Typography

**Display Font:** DunkinSans-ExtraBold (with Arial, sans-serif)
**Body Font:** DunkinSans-Medium (with Arial, sans-serif)
**Label/Mono Font:** DunkinSerif-Bold for the tagline and recipe meta (with Georgia, serif)

**Character:** The heavy rounded caps become the structure of the page — the menu-board header over each section — while the serif aside stays static and small.

### Hierarchy
- **Display** (DunkinSans-ExtraBold, clamp(56px, 6.7vw, 96px), 0.95): the hero h1, two beats on two lines; letter unmask per beat.
- **Band head** (ExtraBold, clamp(40px, 3.9vw, 56px), 1.0, uppercase): full-width left-anchored h2 opening each major band; scroll wipe.
- **Headline** (ExtraBold, 40px, 1.1): seasonal-band display line.
- **Title** (ExtraBold, 28px, 1.29, uppercase): recipe titles (h3), flavour names, marquee items.
- **Tagline** (DunkinSerif-Bold, 28px, 1.33): hero lede, static (the register refuses serifs in motion bands).
- **Label / Body / Meta / Legal**: as A; recipe meta numerals carry the flip.

Scale: 96 → 56 → 28px (display caps promoted to band heads); 40px kept for seasonal display.

### Named Rules
**The Shout Rule.** Display and label text is uppercase DunkinSans-ExtraBold. Mixed case is reserved for the serif aside and small body copy.

**The Family-Is-The-Weight Rule.** Each Dunkin' cut is its own family at 400. Never set numeric font-weight; switch family instead. DunkinSans-Display/Book are not available.

## Layout

Identical section sequence to A, plus one signage marquee row (a single line of the three captured flavour names) after the hero/seasonal opening and before the recipes. Each major band (recipes, loyalty, retail) opens with a left-anchored band-head strip instead of a centred h2. Section padding 48px desktop / 36px tablet / 24px mobile; same shell, container and 4px spacing base.

### Motion (kinetic-display)

Register `kinetic-display`, declared in `DESIGN-C.json#extensions.motion`. Letter unmask on the two-beat h1 (120ms between beats, 50ms per letter), scroll-driven left-to-right wipes on band heads, one signage marquee row (speed 30), departure-board flips on recipe numerals; entrance easing `cubic-bezier(0.25, 0.46, 0.45, 0.94)`, expo `cubic-bezier(0.16, 1, 0.3, 1)`, 800ms enters, 110ms stagger. Everything resolves to a static end state under reduced motion and without JS.

**The Readable-At-Rest Rule.** Every animated element has a complete, readable static end state that ships in the HTML. Motion only reveals; it never holds content back from no-JS or reduced-motion visitors.

**The One-Marquee Rule.** At most one signage marquee per page, one row, captured product names only.

## Elevation & Depth

Flat, as A. Depth comes from bands, the packshot over the seam and motion order (what reveals first), not from shadows. Card lift stays on recipe cards.

### Shadow Vocabulary
- **Card lift** (`box-shadow: rgba(0,0,0,0.16) 25px 25px 40px 0px`): recipe cards only.

## Shapes

As A. The clip-path reveals are rectangular wipes that echo the square surfaces; the cream-drip edge stays under recipe photos and never animates.

## Components

### Buttons
- As A: pink pills on white, coffee pills on orange, 300ms colour transitions. Buttons never animate in; they are present at first paint.

### Cards / Containers
- As A. Recipe meta numerals ("5", "1", "10", "12-16" as captured) carry `[data-flip]`; the final value is in the DOM text at all times.

### Navigation
- As A: white in-flow header. No motion in the header.

### Band Head Strip (signature component)
- Full-width, left-anchored display-caps h2 that opens each major band; revealed by a scroll-driven `clip-path` wipe, left to right. Static end state is the plain heading.

### Signage Marquee (signature component)
- One row, sans only, the three captured flavour names repeating; `.marquee__track`, speed 30. Paused on hover/focus, static under reduced motion. No slogans, no invented copy.

## Do's and Don'ts

### Do:
- **Do** set every headline and CTA in DunkinSans-ExtraBold, uppercase.
- **Do** keep a real outline: one h1, one h2 per band, h3 per card; the serif tagline is a lede paragraph.
- **Do** serve recipe photos as `<img srcset>` (WebP/AVIF) with descriptive alt text, at ≈ 400 CSS px in a static row.
- **Do** let the hero packshot straddle the white→orange seam in the first viewport.
- **Do** keep WHERE TO BUY in the header and in the hero on every variant.
- **Do** reveal the h1 one order-beat at a time, 120ms between beats.
- **Do** neutralise every `[data-split]`, `[data-flip]`, `[data-anim]` and `.marquee__track` under `prefers-reduced-motion: reduce`.

### Don't:
- **Don't** round cards or photos. Only interactive elements are rounded (pills, circles).
- **Don't** introduce gradients, glassmorphism, side stripes or gradient text. None exist in the brand.
- **Don't** open modals or interstitials on load; seasonal drops live in the page.
- **Don't** make the header sticky; the captured header scrolls away.
- **Don't** use any colour outside the five captured roles or any face outside the three Dunkin' families.
- **Don't** invent stats, claims, quotes or retailer names; mark gaps `[data-placeholder]`.
- **Don't** use soft long fades; the register reveals hard, like signage.
- **Don't** put the serif in the marquee or animate it anywhere.
- **Don't** push display type past 96px or section padding past 48px — the bet is motion, not size.
