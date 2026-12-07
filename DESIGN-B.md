<!-- stardust:provenance
  amendedBy: stardust:prototype (variant B render, 2026-10-15) — reconciled § Colors orange, Large-Orange Rule, Layout sequence and on-coffee hover with the built home-B-proposed.html (direction.md § Variant B wins over the pre-build draft); pre-amendment copy at stardust/.work/variant-b/DESIGN-B.md
  writtenBy: stardust:direct
  writtenAt: 2026-10-15T08:54:36Z
  againstInput: "uplift presales redesign — three variants per stardust/direction.md"
  againstDirection: stardust/direction.md
  variant: B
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
  synthesizedInputs: ["heading-xl 56px computed step"]
  stardustVersion: 0.29.1
  mode: target (Mode A, brand-faithful)
-->
---
name: "Dunkin' Creamers — Variant B (coffee-brown ground amplified)"
description: "What if Dunkin’ coffee brown, today only text and a hover, became the ground the cream pours onto?"
colors:
  dunkin-pink: "#c63663"
  dunkin-orange: "#ef6a00"
  coffee-brown: "#3e342f"
  white: "#ffffff"
  dot-grey: "#efefef"
typography:
  heading-xxl:
    fontFamily: "DunkinSans-ExtraBold, Arial, sans-serif"
    fontSize: "clamp(48px, 5.3vw, 76px)"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "normal"
  heading-xl:
    fontFamily: "DunkinSans-ExtraBold, Arial, sans-serif"
    fontSize: "56px"
    fontWeight: 400
    lineHeight: 1.05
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
  section: "64px"
  section-tablet: "48px"
  section-mobile: "32px"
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
  button-on-coffee:
    backgroundColor: "{colors.white}"
    textColor: "{colors.coffee-brown}"
    typography: "{typography.label}"
    rounded: "{rounded.primary}"
    padding: "0 40px"
    height: "48px"
  button-on-coffee-hover:
    backgroundColor: "{colors.coffee-brown}"
    textColor: "{colors.white}"
  band-coffee:
    backgroundColor: "{colors.coffee-brown}"
    textColor: "{colors.white}"
    typography: "{typography.body-lg}"
  band-coffee-display:
    textColor: "{colors.dunkin-orange}"
    typography: "{typography.heading-lg}"
---

# Design System: Dunkin' Creamers — Variant B (coffee-brown ground amplified)

## Overview

**Creative North Star: "Cream Poured on Coffee"**

The same menu-board system with one captured trait foregrounded: Dunkin' coffee brown. Today it is only ink and a hover fill — 51 text uses, never a ground. Here it becomes the single deep band the page pours into, the cup the cream lands in.

The flat stack of white, orange and pink bands becomes a coffee-and-cream sequence. The hero stays white over orange, the recipes stay on pink, and the loyalty pitch and the retail locator merge into one full-bleed coffee band, split in two, with white copy, orange display caps and white pills. The captured cream-drip edge marks the white→coffee seam once. Orange leaves every band ground except the hero and keeps its two loud jobs: the hero ground (carrying only the coffee WHERE TO BUY pill) and display caps. Saucer grey drops to a utility neutral. Type, scale and density stay as in A; the bet is colour proportion and one merged band.

**Key Characteristics:**
- Coffee brown promoted from ink to ground: one full-bleed coffee band (white text 12.09:1).
- Orange restricted to the hero ground and display caps ≥ 28px (no other orange band; no body text on orange).
- White pills with coffee labels on coffee; pink pills on white only.
- Cream-drip edge relocated to the white→coffee seam, once, at native width.
- Same three-step ladder (76 → 40 → 28px) and balanced density (64 / 48 / 32px) as A.

## Colors

Cream on coffee: the captured pink, orange and white, re-weighted so coffee brown — the brand's own ink — becomes the one deep ground.

### Primary
- **Dunkin' Pink** — role *Go Pink* (`dunkin-pink`, #c63663): CTA fill on white grounds, the recipe-band ground, tagline and recipe titles. Never on coffee (2.37:1).

### Secondary
- **Dunkin' Orange** — role *Menu-Board Orange* (`dunkin-orange`, #ef6a00): The hero lower ground only (carrying the packshot and the coffee WHERE TO BUY pill; no text sits on orange — the "See the flavors" link is pink on white under the lede) and display caps ≥ 28px on white or coffee. No other band is orange in B.

### Neutral
- **Coffee Brown** — role *Coffee Ground* (`coffee-brown`, #3e342f): Promoted: the one full-bleed coffee band (loyalty + find-a-store), plus all running text, nav links and pill hovers.
- **White** — role *Cup White* (`white`, #ffffff): Page ground, cards, header, footer, seasonal band; white text and white pills on coffee.
- **Dot Grey** — role *Saucer Grey* (`dot-grey`, #efefef): Utility neutral only — the hover tint of white pills on coffee, hairlines.

### Named Rules
**The Band Rule.** Sections are flat full-bleed colour bands, one message per band. No gradients, no tints, no ramp steps as fills.

**The Pink-Means-Go Rule.** On white grounds every call to action is a pink pill that turns coffee on hover. Off white, the pill changes to the colour that clears 3:1 against its ground — never pink on orange (1.64:1) or pink on coffee (2.37:1).

**The Large-Orange Rule.** Orange carries text only as DunkinSans-ExtraBold at 28px or larger: orange caps on white (3.12:1) or coffee (3.88:1), or white caps on orange (3.12:1). Body copy and sub-lines never sit on orange or in orange. In B no text sits directly on orange at all (direction.md § Variant B, "Orange leaves all text grounds"): the hero's secondary link is pink on white (improvements #1, #5).

**The One Cup Rule.** Coffee brown is a ground exactly once per page — one full-bleed band. A second coffee band dilutes it back into a theme colour.

## Typography

**Display Font:** DunkinSans-ExtraBold (with Arial, sans-serif)
**Body Font:** DunkinSans-Medium (with Arial, sans-serif)
**Label/Mono Font:** DunkinSerif-Bold for the tagline and recipe meta (with Georgia, serif)

**Character:** Unchanged from A — the chunky rounded sans and the soft serif. On coffee, the orange ExtraBold caps read warmer and louder than they ever did on white.

### Hierarchy
- **Display** (DunkinSans-ExtraBold, clamp(48px, 5.3vw, 76px), 1.0): the hero h1 only, orange on white, authored in caps.
- **Headline** (ExtraBold, 40px, 1.1, uppercase): one h2 per band (seasonal, flavours, recipes) and one per half of the coffee band (orange on coffee, 3.88:1).
- **Title** (ExtraBold, 28px, 1.29, uppercase): recipe titles (h3), flavour names.
- **Tagline** (DunkinSerif-Bold, 28px, 1.33): the hero lede paragraph in pink (no longer an h3).
- **Label** (ExtraBold, 18px / nav 16px, uppercase): CTAs, nav, tags, footer column heads.
- **Body** (DunkinSans-Medium, 16–18px, 1.5): sub-lines and pitches, white on coffee or coffee on white; 14px footer links.
- **Meta** (DunkinSerif-Bold, 14px): recipe time · serves.
- **Legal** (DunkinSans-Medium, 10px / 20px): copyright and legal links, as captured.

Scale: 76 → 40 → 28px (same ladder as A — B moves colour proportion, not type).

### Named Rules
**The Shout Rule.** Display and label text is uppercase DunkinSans-ExtraBold. Mixed case is reserved for the serif aside and small body copy.

**The Family-Is-The-Weight Rule.** Each Dunkin' cut is its own family at 400. Never set numeric font-weight; switch family instead. DunkinSans-Display/Book are not available.

## Layout

Header → hero (white over orange, packshot straddling the seam, coffee CTA pill alone in the orange band; "See the flavors" on white) → flavour row (line-up first, PRODUCT.md principle 3) → pink recipe band (static three-up, no drips) → seasonal band on white → cream-drip seam → one coffee band split in two (loyalty half first, find-a-store half second; stacks on mobile in the same order) → footer. Same shell, container, spacing base and 64 / 48 / 32px section padding as A.

## Elevation & Depth

Flat. Depth comes from the one deep coffee band against white and pink, and from the packshot over the hero seam. Card lift stays on recipe cards.

### Shadow Vocabulary
- **Card lift** (`box-shadow: rgba(0,0,0,0.16) 25px 25px 40px 0px`): recipe cards only.

## Shapes

As A: square surfaces, pill controls. The cream-drip edge appears once, as the white edge pouring into the coffee band (≤ 875px native width, centred, never upscaled); recipe cards drop it.

## Components

### Buttons
- **Shape:** full pill (40px radius on 48px height; 100px on the nav CTA).
- **Primary:** Dunkin' Pink fill, white label, on white grounds; hover coffee.
- **On coffee:** white fill, coffee label (12.09:1); hover coffee fill, white label, 2px white inset ring (saucer grey read ≈ 1.1:1 against white — invisible).
- **On orange (hero):** coffee fill, white label; hover white.
- **Hover / Focus:** 300ms ease-in-out; coffee focus ring on light grounds, white ring on coffee and orange.

### Cards / Containers
- **Corner Style:** square (0). **Background:** white card on the pink band. **Shadow:** card lift. **Border:** none. **Internal Padding:** 24px / 32px.

### Navigation
- As A: white in-flow header, coffee links, pink retail pill.

### Coffee Band (signature component)
- One full-bleed coffee band, split in two: loyalty pitch and START EARNING TODAY! first, find-a-store and WHERE TO BUY second. White DunkinSans copy, orange ExtraBold heads ≥ 28px, white pills with coffee labels; the Extras logo as the mark; QR code from 768px.

## Do's and Don'ts

### Do:
- **Do** set every headline and CTA in DunkinSans-ExtraBold, uppercase.
- **Do** keep a real outline: one h1, one h2 per band, h3 per card; the serif tagline is a lede paragraph.
- **Do** serve recipe photos as `<img srcset>` (WebP/AVIF) with descriptive alt text, at ≈ 400 CSS px in a static row.
- **Do** let the hero packshot straddle the white→orange seam in the first viewport.
- **Do** keep WHERE TO BUY in the header and in the hero on every variant.
- **Do** pour the white into the coffee band with the cream-drip edge, once.

### Don't:
- **Don't** round cards or photos. Only interactive elements are rounded (pills, circles).
- **Don't** introduce gradients, glassmorphism, side stripes or gradient text. None exist in the brand.
- **Don't** open modals or interstitials on load; seasonal drops live in the page.
- **Don't** make the header sticky; the captured header scrolls away.
- **Don't** use any colour outside the five captured roles or any face outside the three Dunkin' families.
- **Don't** invent stats, claims, quotes or retailer names; mark gaps `[data-placeholder]`.
- **Don't** set pink pills or pink text on coffee (2.37:1).
- **Don't** ground any band but the hero in orange in B, and never put body or sub-line text on it.
