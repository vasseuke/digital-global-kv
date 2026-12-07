<!-- stardust:provenance
  writtenBy: stardust:extract
  writtenAt: 2026-10-15T08:30:00Z
  readArtifacts:
    - stardust/current/_brand-extraction.json
    - stardust/current/_computed-styles.json
    - stardust/current/pages/home.json
    - https://www.dunkincreamer.com/ (theme CSS: clientlib-base, global, index-page_update, popup .min.css)
  synthesizedInputs: []
  stardustVersion: 0.29.1
  mode: descriptive (current state, not target)
-->
---
name: Dunkin' Creamers (current state)
description: EXTRA CREAMY. EXTRA SWEET. Dunkin' at-home coffee creamer brand site, as captured on 2026-10-15.
colors:
  dunkin-pink: "#c63663"
  dunkin-orange: "#ef6a00"
  coffee-brown: "#3e342f"
  white: "#ffffff"
  dot-grey: "#efefef"
  icon-grey: "#6d6d6d"
typography:
  display:
    fontFamily: "DunkinSans-ExtraBold, Arial, sans-serif"
    fontSize: "76.34px"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "normal"
  tagline:
    fontFamily: "DunkinSerif-Bold, Georgia, serif"
    fontSize: "31.23px"
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: "normal"
  title:
    fontFamily: "DunkinSans-ExtraBold, Arial, sans-serif"
    fontSize: "28px"
    fontWeight: 400
    lineHeight: 1.29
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
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: "normal"
  body:
    fontFamily: "DunkinSans-Medium, Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "normal"
  meta:
    fontFamily: "DunkinSerif-Bold, Georgia, serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "normal"
  legal:
    fontFamily: "DunkinSans-Medium, Arial, sans-serif"
    fontSize: "10px"
    fontWeight: 400
    lineHeight: 2
    letterSpacing: "normal"
rounded:
  none: "0px"
  pill: "40px"
  pill-nav: "100px"
  circle: "50%"
spacing:
  xs: "10px"
  sm: "20px"
  md: "32px"
  lg: "40px"
  xl: "55px"
  section: "100px"
components:
  button-primary:
    backgroundColor: "{colors.dunkin-pink}"
    textColor: "{colors.white}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0 40px"
    height: "46px"
  button-primary-hover:
    backgroundColor: "{colors.coffee-brown}"
    textColor: "{colors.white}"
  button-nav:
    backgroundColor: "{colors.dunkin-pink}"
    textColor: "{colors.white}"
    typography: "{typography.nav}"
    rounded: "{rounded.pill-nav}"
  nav-link:
    textColor: "{colors.coffee-brown}"
    typography: "{typography.nav}"
  nav-link-hover:
    textColor: "{colors.dunkin-pink}"
  recipe-card:
    backgroundColor: "{colors.white}"
    rounded: "{rounded.none}"
    width: "715px"
  carousel-dot:
    backgroundColor: "{colors.dot-grey}"
    rounded: "{rounded.circle}"
---

# Design System: Dunkin' Creamers (current state)

## Overview

**Creative North Star: "The Donut-Shop Menu Board"**

The site looks like a Dunkin' counter rendered in flat colour. Full-width bands of saturated Dunkin' pink and Dunkin' orange alternate with plain white, and each band carries one shouted message in heavy, rounded, all-caps Dunkin' Sans. A friendly bold serif is used for the aside. Density is low. Every band holds one idea: the product hero, a recipe carousel, the loyalty programme and the retail locator. Prose is almost absent, and photography and packshots carry the appetite.

The visual system is flat and graphic. There are no gradients, almost no shadows, square-cornered surfaces and pill-shaped buttons. The only ornament is the "cream-drip" scalloped edge under the recipe photos. Colour does the structural work that type hierarchy and whitespace would do elsewhere.

**Key Characteristics:**
- Two signature brand hues (pink `dunkin-pink`, orange `dunkin-orange`) used as full-bleed section grounds, not just accents.
- One heavy display face (DunkinSans-ExtraBold) for all headlines, labels, nav and CTAs. A bold serif (DunkinSerif-Bold) for taglines and recipe metadata. DunkinSans-Medium for small body copy.
- Uppercase as the default voice for display text: the h1 is authored in caps, and recipe titles, CTAs and band titles are uppercased by CSS.
- Pill CTAs in pink that turn coffee-brown on hover.
- Product packshots on white that break out of a white-over-orange two-band hero.

## Colors

A loud, warm two-hue system: Dunkin' pink and orange on white, with coffee-brown as the ink.

### Primary
- **Dunkin' Pink** (`dunkin-pink`): the action and accent colour. It fills every CTA (WHERE TO BUY, START EARNING TODAY!, CONTACT US), grounds the recipe-carousel band, colours the hero serif tagline and the uppercase recipe titles, draws the logo-lockup divider rule, and is the nav-link hover colour.

### Secondary
- **Dunkin' Orange** (`dunkin-orange`): the headline and ground colour. It sets the hero h1 ("EXTRA CREAMY. EXTRA SWEET."), the 250px orange band behind the hero packshot, and the full-width "FIND DUNKIN' CREAMERS AT A STORE NEAR YOU" band, where it sits under white text.

### Neutral
- **Coffee Brown** (`coffee-brown`): all running text, nav links, footer links, recipe metadata, and the primary-button hover fill. A near-duplicate (#413732) is clustered into it.
- **White** (`white`): page ground, header, footer, recipe cards, and text on pink and orange.
- **Dot Grey** (`dot-grey`): inactive carousel dots only.
- **Icon Grey** (`icon-grey`): sprite icon fill, inherited from the Twenty Twenty parent theme.

### Named Rules
**The Band Rule.** Pink and orange appear as full-width section grounds, never as small tints. Each band carries one message.
**The Pink-Means-Go Rule.** Every clickable call to action is a pink pill, and nothing else on the page is pink-filled except the recipe band.

## Typography

**Display Font:** DunkinSans-ExtraBold (with Arial, sans-serif)
**Body Font:** DunkinSans-Medium (with Arial, sans-serif)
**Label/Mono Font:** DunkinSerif-Bold for taglines and metadata (with Georgia, serif)

**Character:** A chunky, rounded, heavy sans gives the doughnut-shop shout. A soft bold serif adds a homey, recipe-card warmth. Each weight is shipped as its own family name (no weight axis), so numeric `font-weight` values are meaningless on this site.

### Hierarchy
- **Display** (ExtraBold, 76.34px at 1440 ≈ 5.3vw fluid, line-height 1.0): the hero h1 only, in orange, authored in capitals.
- **Tagline** (Serif Bold, 31.23px ≈ 2.17vw, 1.33): the hero h3 in pink, max-width ≈ 419px.
- **Title** (ExtraBold, 28px, 1.29, uppercase): recipe titles in pink, the zip-band title in white, and the Extras body line in brown.
- **Label** (ExtraBold, 16–22px, uppercase): CTAs, nav, footer column heads and the "COFFEE CREAMERS" brand label.
- **Body** (Medium, 14–24px): the zip-band sub-line (24px), footer links (14/24) and the body default (16px).
- **Meta** (Serif Bold, 14px): recipe "5 Minutes · Serves 1".
- **Legal** (Medium, 10px / 20px): copyright and legal links.

### Named Rules
**The Shout Rule.** Display and label text is uppercase. Mixed case is reserved for the serif tagline and for small body text.

## Layout

The page is a vertical stack of full-bleed bands inside a 1920px section shell: white hero over an orange base band → pink recipe band (≈100px block padding) → white loyalty row (1300px content) → orange retail band → white footer (1000px container, 4 link columns). The hero splits 54% copy and 46% packshot, and the packshot overlaps the white/orange band seam. The recipe carousel (tiny-slider) shows about 1.85 cards of 715px across the viewport, with dot navigation. Spacing is ad-hoc. Paddings cluster at 32, 40 and 55px, with vw-derived fluid values in the hero, so there is no detectable base grid. Below 1021px the theme switches to vw-based sizing, a hamburger slide menu and a mobile hero image (`hero-sm.webp`, ≤767px).

## Elevation & Depth

Mostly flat. Depth comes from colour bands and from packshots overlapping band edges, not from shadows. There is a single soft offset shadow, on the recipe cards and, at a larger blur, on the promo modal.

### Shadow Vocabulary
- **Card lift** (`box-shadow: rgba(0,0,0,0.16) 25px 25px 40px 0px`): recipe cards in the carousel.
- **Modal lift** (`box-shadow: 25px 25px 99px rgba(0,0,0,.16)`): the auto-open promo modal.

## Shapes

The shape language is binary. Surfaces, cards, photos and bands have square corners (0). Interactive elements are pills: CTAs use 40px on a 46px height, the nav CTA uses 100px, and carousel dots are circles (50%). The one organic shape is the "cream-drip" scalloped white edge (`cream-border-bottom-recipe.png`) between each recipe photo and its caption, echoed by the drip at the bottom of the promo modal.

## Components

### Buttons
- **Shape:** full pill (40px radius on a 46px-tall button; 100px on the nav CTA).
- **Primary:** Dunkin' Pink fill, white uppercase DunkinSans-ExtraBold 18px, 0 40px padding (footer variant 16px, 10px 30px; loyalty CTA 22px).
- **Hover / Focus:** fill turns Coffee Brown (`button-primary-hover`). No custom focus style was observed.
- **Outline (sibling template, not on home):** transparent with a 2px pink border, turning brown on hover.

### Cards / Containers
- **Corner Style:** square (0).
- **Background:** white card on a pink band.
- **Shadow Strategy:** card lift (see Elevation).
- **Border:** none. The cream-drip image edge separates photo and caption.
- **Internal Padding:** about 32px caption. The photo is a CSS background (715×412).

### Navigation
- **Style:** a white header bar holding the Dunkin' wordmark, a pink vertical rule and a "COFFEE CREAMERS" label at left, and the uppercase ExtraBold 16px links FLAVORS ▾ and RECIPES in coffee-brown (pink on hover), plus a pink pill "WHERE TO BUY" at right. FLAVORS opens a white mega-menu with product packshot thumbnails. On mobile, a hamburger opens a slide-in menu with the same items and a full-width pink buy pill.

### Recipe Carousel (signature component)
A pink full-bleed band with a horizontally scrolling row of white recipe cards. Each card has a food photo, a cream-drip edge, a pink uppercase title, and serif "time · serves" metadata, and a small pink circular icon badge sitting on the drip edge above the title. Dot pagination sits below.

### Promo Modal (signature component)
An auto-open, full-width white-framed modal on an orange ground. It holds a huge white all-caps headline ("IT'S PUMPKIN SEASON!"), a white sub-line, a pink "IT'S BACK!" tag and the seasonal packshot. Its colours are defined separately in `popup.min.css` (#ff9e1b, #F02290).

## Do's and Don'ts

### Do:
- **Do** set every headline and CTA in DunkinSans-ExtraBold, uppercase.
- **Do** use Dunkin' Pink for every call to action, as a pill (40px radius), with a Coffee Brown hover.
- **Do** ground sections in full-width pink, orange or white bands, one message per band.
- **Do** let packshots overlap band seams. That is how the hero creates depth.

### Don't:
- **Don't** round cards or photos. Only interactive elements are rounded.
- **Don't** introduce gradients. None exist in the incumbent system.
- **Don't** set body-size text in orange on white. It measures 3.12:1 and only passes for large text.
