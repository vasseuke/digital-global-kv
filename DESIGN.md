<!-- stardust:provenance
  writtenBy: stardust:direct
  writtenAt: 2026-10-15T08:54:36Z
  againstInput: "uplift presales redesign — three variants per stardust/direction.md"
  againstDirection: stardust/direction.md
  variant: shared-base (tokens = variant A; per-variant files are authoritative)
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
name: "Dunkin' Creamers (target — shared base)"
description: "EXTRA CREAMY. EXTRA SWEET. Brand-faithful target system shared by variants A, B and C (tokens = variant A)."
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
---

# Design System: Dunkin' Creamers (target — shared base)

> Shared site system for the uplift variant set. Tokens equal variant A. Prototype renders each variant from `DESIGN-A.md`, `DESIGN-B.md` and `DESIGN-C.md` (with their `.json` sidecars); only `DESIGN-C.json` carries a motion register.

## Overview

**Creative North Star: "The Donut-Shop Menu Board, Fixed"**

The captured system, kept: a Dunkin' counter rendered in flat colour — white, Dunkin' pink and Dunkin' orange bands, each carrying one shouted message in heavy, rounded, all-caps Dunkin' Sans, with a friendly bold serif for the aside. Nothing is re-imagined; the ten listed weaknesses are fixed.

The fixes are structural hygiene rather than new ideas: the hero ends in an action, the seasonal drop moves from a load-time modal into the page, the carousel becomes a static three-up row, the flavour line-up gets a home-page row, orange stops carrying text it cannot support, the type ladder gets three clear steps (76 → 40 → 28px), and the page gains a real heading outline. Density is balanced: 64px section padding on desktop, under the multi-section floor. Motion is limited to 300ms colour transitions on hover and focus.

**Key Characteristics:**
- Five captured colour roles: Go Pink (CTA), Menu-Board Orange (display caps + grounds), Coffee (ink), Cup White (ground), Saucer Grey (utility only).
- Three Dunkin' families: DunkinSans-ExtraBold (display, labels), DunkinSans-Medium (body), DunkinSerif-Bold (tagline, meta).
- Three-step display ladder: 76px h1 → 40px h2 → 28px h3.
- Pink pills on white; coffee pills on orange (improvement #5).
- Static page; balanced density (64 / 48 / 32px section padding).

## Colors

A loud, warm two-hue system — Dunkin' pink and orange on white, with coffee brown as the ink — used exactly as captured, with orange restricted to large display caps and grounds.

### Primary
- **Dunkin' Pink** — role *Go Pink* (`dunkin-pink`, #c63663): Every CTA fill on white, the recipe-band ground, the serif tagline, recipe titles, the lockup rule and nav hover.

### Secondary
- **Dunkin' Orange** — role *Menu-Board Orange* (`dunkin-orange`, #ef6a00): The hero h1, the hero lower ground (now holding the hero CTA), the seasonal band ground and the retail band ground. Text on orange is white ExtraBold ≥ 28px only.

### Neutral
- **Coffee Brown** — role *Coffee* (`coffee-brown`, #3e342f): All running text, nav links, recipe meta, every pill hover, and the resting fill of any pill that sits on orange.
- **White** — role *Cup White* (`white`, #ffffff): Page ground, header, footer, recipe cards; text on pink, orange and coffee.
- **Dot Grey** — role *Saucer Grey* (`dot-grey`, #efefef): Utility neutral only — hairlines and inactive states. Never a ground for text.

### Named Rules
**The Band Rule.** Sections are flat full-bleed colour bands, one message per band. No gradients, no tints, no ramp steps as fills.

**The Pink-Means-Go Rule.** On white grounds every call to action is a pink pill that turns coffee on hover. Off white, the pill changes to the colour that clears 3:1 against its ground — never pink on orange (1.64:1) or pink on coffee (2.37:1).

**The Large-Orange Rule.** Orange carries text only as DunkinSans-ExtraBold at 28px or larger: orange caps on white (3.12:1) or coffee (3.88:1), or white caps on orange (3.12:1). Body copy and sub-lines never sit on orange or in orange; a link on orange is white ExtraBold ≥ 28px, underlined (improvements #1, #5).

## Typography

**Display Font:** DunkinSans-ExtraBold (with Arial, sans-serif)
**Body Font:** DunkinSans-Medium (with Arial, sans-serif)
**Label/Mono Font:** DunkinSerif-Bold for the tagline and recipe meta (with Georgia, serif)

**Character:** A chunky, rounded, heavy sans gives the doughnut-shop shout; a soft bold serif adds recipe-card warmth. The ladder is now three deliberate steps instead of five sizes within 1.4× of each other.

### Hierarchy
- **Display** (DunkinSans-ExtraBold, clamp(48px, 5.3vw, 76px), 1.0): the hero h1 only, orange on white, authored in caps.
- **Headline** (ExtraBold, 40px, 1.1, uppercase): one h2 per band (seasonal, flavours, recipes, loyalty, retail).
- **Title** (ExtraBold, 28px, 1.29, uppercase): recipe titles (h3), flavour names, the white-on-orange band line.
- **Tagline** (DunkinSerif-Bold, 28px, 1.33): the hero lede paragraph in pink (no longer an h3).
- **Label** (ExtraBold, 18px / nav 16px, uppercase): CTAs, nav, tags, footer column heads.
- **Body** (DunkinSans-Medium, 16–18px, 1.5): sub-lines and pitches; 14px footer links.
- **Meta** (DunkinSerif-Bold, 14px): recipe time · serves.
- **Legal** (DunkinSans-Medium, 10px / 20px): copyright and legal links, as captured.

Scale: 76 → 40 → 28px (improvement #9); heading-xl 56px is a contract-only computed step (√(76×40)), not deployed on home.

### Named Rules
**The Shout Rule.** Display and label text is uppercase DunkinSans-ExtraBold. Mixed case is reserved for the serif aside and small body copy.

**The Family-Is-The-Weight Rule.** Each Dunkin' cut is its own family at 400. Never set numeric font-weight; switch family instead. DunkinSans-Display/Book are not available.

## Layout

A vertical stack of full-bleed bands inside a 1920px shell with 1300px content: header → hero (54/46 copy + packshot over the white→orange seam, CTA in the orange band) → seasonal band → flavour row → pink recipe band (static three-up) → loyalty band (CTA first) → orange retail band → footer. Section padding 64px desktop / 48px tablet / 32px mobile on a 4px spacing base (4, 8, 16, 24, 40, 64). Below 1021px the nav collapses to the hamburger; at ≤ 767px the hero switches to the captured mobile packshot and the QR code is hidden.

## Elevation & Depth

Flat. Depth comes from colour bands and from the packshot overlapping a band seam. One soft offset shadow remains, on recipe cards; the modal shadow retires with the modal.

### Shadow Vocabulary
- **Card lift** (`box-shadow: rgba(0,0,0,0.16) 25px 25px 40px 0px`): recipe cards only.

## Shapes

Binary, as captured: square surfaces, cards, photos and bands (0); pill interactive elements (40px on 48px CTAs, 100px on the nav CTA) and circles (50%). The one organic shape is the cream-drip edge between each recipe photo and its caption, drawn at card width (≤ 875px native, never upscaled).

## Components

### Buttons
- **Shape:** full pill (40px radius on 48px height; 100px on the nav CTA).
- **Primary:** Dunkin' Pink fill, white uppercase DunkinSans-ExtraBold 18px, 0 40px padding.
- **On orange:** Coffee fill, white label (3.88:1 boundary, 12.09:1 label); hover inverts to white with a coffee label.
- **Hover / Focus:** 300ms ease-in-out to Coffee; 3px coffee focus ring offset 3px (white ring on orange or coffee grounds).
- **Secondary:** a descriptive underlined text link, never an outlined button.

### Cards / Containers
- **Corner Style:** square (0).
- **Background:** white card on the pink band.
- **Shadow Strategy:** card lift (see Elevation).
- **Border:** none; the cream-drip edge separates photo and caption.
- **Internal Padding:** 24px top, 32px sides and bottom.

### Navigation
- White in-flow header (not sticky): wordmark, pink rule and COFFEE CREAMERS label at left; uppercase ExtraBold 16px coffee links (pink on hover) with the flavour mega-menu; pink retail pill at right. Hamburger slide-in below 1021px with a full-width pink pill.

### Seasonal Band (signature component)
- The in-page home of the limited-time drop: pink tag, white display caps on the orange ground, white ExtraBold line ≥ 28px, captured packshot. Replaces the auto-open modal and its off-palette colours.

## Do's and Don'ts

### Do:
- **Do** set every headline and CTA in DunkinSans-ExtraBold, uppercase.
- **Do** keep a real outline: one h1, one h2 per band, h3 per card; the serif tagline is a lede paragraph.
- **Do** serve recipe photos as `<img srcset>` (WebP/AVIF) with descriptive alt text, at ≈ 400 CSS px in a static row.
- **Do** let the hero packshot straddle the white→orange seam in the first viewport.
- **Do** keep WHERE TO BUY in the header and in the hero on every variant.
- **Do** use a coffee pill for any CTA that sits on orange.

### Don't:
- **Don't** round cards or photos. Only interactive elements are rounded (pills, circles).
- **Don't** introduce gradients, glassmorphism, side stripes or gradient text. None exist in the brand.
- **Don't** open modals or interstitials on load; seasonal drops live in the page.
- **Don't** make the header sticky; the captured header scrolls away.
- **Don't** use any colour outside the five captured roles or any face outside the three Dunkin' families.
- **Don't** invent stats, claims, quotes or retailer names; mark gaps `[data-placeholder]`.
- **Don't** put a pink pill on orange (1.64:1) or body-size text on orange (3.12:1).
