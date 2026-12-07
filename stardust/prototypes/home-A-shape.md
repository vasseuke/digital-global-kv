<!-- stardust:provenance
  writtenBy:        stardust:prototype/shape
  writtenAt:        2026-10-15T09:10:00Z
  page:             home
  pageUrl:          https://www.dunkincreamer.com/
  variant:          A
  againstDirection: stardust/direction.md (Active 2026-10-15T08:55:50Z)
  consumedBy:       impeccable:craft
  readArtifacts:
    - stardust/current/pages/home.json
    - stardust/current/_brand-extraction.json
    - stardust/current/assets/screenshots/home.png
    - DESIGN-A.md
    - DESIGN-A.json
    - DESIGN.md
    - DESIGN.json
    - stardust/direction.md
    - stardust/uplift-improvements.md
  variantIsolation: "DESIGN-B.* / DESIGN-C.* stashed in stardust/.work/variant-stash/ for this run; only DESIGN-A.* visible"
  stardustVersion:  0.29.1
-->
---
slug: home
url: https://www.dunkincreamer.com/
register: brand
variant: A
role: faithful + improvements ("Tomorrow's version of the site you have today")
surprise: low
dominantDimension: craft/flat-enamel-sign-bands
iaFidelity: reimagined
motion: static
fidelity: quick
---

# Page shape: home — Variant A

Variant A is the canon-author. Its tokens, chrome (header, footer), compound CSS
(pills, links, cards, tags) and module renderings are frozen into `stardust/canon/`
after render so B and C inherit them.

## Sections (in render order)

0. **skip-link** (chrome) — "Skip To Main Content" (captured verbatim, `links.internal[0]`) → `#main`.
1. **header** (system-component role: `header`) — white in-flow bar (never sticky).
   Left: Dunkin' wordmark image (`media/dunkin-logo-bc7f06.webp`, 221×44 at 148×30) |
   2px pink rule | "COFFEE CREAMERS" label (captured `brandLabel`). Right: FLAVORS
   (CSS-only `<details>` disclosure listing the three captured products with size
   labels — the captured mega-menu, minus the nav-img decoration), RECIPES, and the
   pink WHERE TO BUY pill (100px radius). ≤ 1020px: stock hamburger
   (`data-nav-collapse="hamburger"`) with a full-width pink WHERE TO BUY pill in the panel.
2. **hero** — captured 54/46 split. Left column: orange h1 "EXTRA CREAMY. EXTRA SWEET."
   (76px, two beats on two lines) + pink DunkinSerif-Bold lede paragraph (28px, demoted
   from h3 — improvement #6). Right column: `hero-lg-e5eb40.webp` packshot straddling
   the white→orange seam (signature motif). The orange lower ground — empty in the
   capture — now carries the hero's next step (improvement #1): coffee WHERE TO BUY
   pill (button-on-orange, improvement #5) + "See the flavors" white ExtraBold 28px
   underlined link → `#flavors`.
3. **seasonal** (system-component role: `seasonal-band`) — the retired auto-open modal's
   content, in-page (improvement #2). **Revised at Phase 2.5 (critique P1):** ground is
   Cup White — the captured promo modal's own ground (`promoModal.background` #ffffff) —
   because an orange seasonal band fused with the hero's orange CTA band into one 750px
   field. Orange h2 caps on white, coffee 28px line, pink pill. Pink "IT'S BACK!" tag, orange h2 "IT'S PUMPKIN SEASON!" (40px), coffee
   ExtraBold 28px line "Try Dunkin’® Pumpkin MUNCHKIN® Creamer for a limited time only",
   pink pill "PUMPKIN MUNCHKIN®" → product page. A #efefef hairline (Saucer Grey utility) separates it from the white Flavors band. Packshot
   `dunkin-pumpkin-mun-creamer3` cropped below its baked-in pink "IT'S BACK!" art
   (an off-palette promo pill, cf. #F02290); the live "IT'S BACK!" tag (white pill, pink label — the art's own shape in captured palette roles) is positioned exactly over that baked pill so it replaces it; product pixels untouched, captured file used as-is (a sticker on the bottle, not an eyebrow above the heading).
4. **flavors** (system-component role: `flavour-row`) — white ground, centred h2
   "FLAVORS", three packshot tiles (improvement #4): Extra Extra (32oz & 48oz),
   Pumpkin Munchkin® (32oz), Extra Extra Cold Foam Creamer (14oz). Each tile is a link
   to its captured product URL; packshots rendered ≤ 220 CSS px (native 220×330);
   name as h3 28px coffee-on-white? → no: pink h3 (5.11:1) to match recipe-title role;
   size label in DunkinSerif meta. Masters needed for 2× density (flagged, not placeholder).
5. **recipes** (system-component role: `recipe-row`) — pink full-bleed band (captured),
   white h2 "RECIPES", static 3-up row of white square cards (improvement #3): `<img
   srcset>` WebP/AVIF photo at ≈ 400 CSS px (improvement #8), captured pink whisk
   recipe-icon disc overlapping the photo/caption seam, pink uppercase h3, serif meta
   "5 Minutes | Serves 1", card-lift shadow, cream-drip edge under each card.
6. **loyalty** (system-component role: `loyalty-band`) — white ground. CTA-first
   (improvement #10): h2 "Upload receipts, earn points, get more Dunkin’" (40px, caps
   via CSS) + pink START EARNING TODAY! pill → dunkinextras.com; Extras logo
   (`Dunkin_4741_AHE`, alt "Dunkin' at Home Extras") as the band's mark; QR code
   (alt describes it) shown only ≥ 768px.
7. **retail** (system-component role: `cta-band`) — orange full-bleed band, white h2
   "FIND DUNKIN’ CREAMERS AT A STORE NEAR YOU" (40px), coffee WHERE TO BUY pill
   (improvement #5). The captured sub-line moves onto white below the band: "Looking for
   other Dunkin' products?" + link "Shop more Dunkin' products" (improvement #7).
8. **footer** (system-component role: `footer`) — white. Wordmark; FLAVORS column
   (Extra Extra / Pumpkin Munchkin® Creamer / Extra Extra Cold Foam Creamer); MORE
   column (Recipes / FAQs / Pressroom / About Dunkin’ / More Dunkin’ Products); Where to
   Buy; pink CONTACT US pill; legal row verbatim.

## Layout strategy

- Shell 1920px, content `--max-width: 1300px` (captured; no change). 4px spacing base.
- Section padding 64 / 48 / 32px (desktop / tablet ≤ 1020 / mobile ≤ 640) — density floor (> 5 sections ⇒ ≤ 64px) respected.
- Type ladder 76 → 40 → 28px (improvement #9); body 16/18px; meta 14px serif.
- Hero: CSS grid 54fr/46fr; packshot absolutely positioned against the seam; at ≤ 767px the hero stacks (copy → packshot → orange CTA band) and the packshot keeps straddling the seam.
- Recipes: 3-col grid ≥ 1021px, 2-col 641–1020 (third card spans/centres), 1-col ≤ 640.
- Flavors: 3-col at all widths ≥ 641; ≤ 640 a 3-col row of smaller tiles (packshots ≤ 120px) to keep the line-up visible as one row.
- Loyalty: 2-col (copy+CTA | logo+QR) ≥ 1021px; stacked below; QR hidden < 768px.

## Key states

- Default only (static page). FLAVORS disclosure: closed by default, open on click/Enter (native `<details>`).
- Hover/focus: 300ms ease-in-out colour transitions only (pink → coffee pills; coffee → white on orange; links pink → coffee). Focus ring 3px coffee (white on orange/pink grounds), offset 3px.

## Interaction model

- Header FLAVORS `<details>` → three product links (captured hrefs).
- All CTAs link to captured targets: where-to-buy, dunkinextras.com, contact-us, product pages, recipe pages.
- Hero "See the flavors" → `#flavors` (in-page).
- Mobile nav: stock hamburger (checkbox + label + ≤ 10-line script for aria-expanded / Escape).
- No modal, no carousel, no auto-open anything.

## Data attributes

- `a.skip-link` (chrome, no data-section)
- `header[data-section="header"][data-intent="navigate"][data-layout="contained"][data-module="site-header"][data-canon][data-nav-collapse="hamburger"]`
- `section[data-section="hero"][data-intent="product-first hook + primary action"][data-layout="split-media"][data-media="image"][data-module="hero-packshot-seam"]`
- `section[data-section="seasonal"][data-intent="limited-time drop"][data-layout="split-media"][data-media="image"][data-module="seasonal-band"]`
- `section[data-section="flavors"][data-intent="product line-up"][data-layout="grid"][data-items="3"][data-media="image"][data-module="flavour-row"]`
- `section[data-section="recipes"][data-intent="usage inspiration"][data-layout="grid"][data-items="3"][data-media="image"][data-module="recipe-row"][data-fragment="recipe-card"][data-fragment-role="reuse"][data-fragment-source="/learn-more/coffee-creamer-recipes/"]`
- `section[data-section="loyalty"][data-intent="loyalty funnel"][data-layout="split-media"][data-media="image"][data-module="loyalty-band"]`
- `section[data-section="retail"][data-intent="drive action: find a store"][data-layout="full-bleed"][data-module="cta-band"]`
- `footer[data-section="footer"][data-intent="navigate"][data-layout="contained"][data-module="site-footer"][data-canon]`
- `body[data-template="landing"]`; slots: `data-slot` on headline, lede, cta, media, items containers.

## Unsourced content (placeholder list)

(none) — every literal on the page traces to `current/pages/home.json` (headings,
heroLede, ctas, nav, footerColumns, promoModal, carouselSlides, media alts, footer legal
text in `home.html`) or to direction-authorised changes spelled out in
`stardust/direction.md` § Variant A (hero WHERE TO BUY + "See the flavors", "Shop more
Dunkin' products", descriptive alts). No stats, quotes, prices, addresses or retailer
names are rendered.

Asset gaps (not placeholders — real captured assets at sub-ideal resolution):
- Flavour packshots are 220×330 nav thumbs; rendered ≤ 220 CSS px ⇒ 1× at DPR 2. Masters requested.
- Recipe photos are 826×430 renditions; rendered ≈ 400 CSS px ⇒ ≈ 2.05× at DPR 2 (improvement #8).

## Open questions for craft

- Hero orange field and seasonal band were both orange (DESIGN-A seasonal ground = orange). First render used a white seam + cream drip; critique P1 found the two still read as one orange block. Resolved: seasonal moves to Cup White (captured modal ground) — a recorded deviation from DESIGN-A § Seasonal Band, frozen into canon.
- Flavour tile names: pink h3 (5.11:1) at 28px on white — matches the recipe-title role.

---

```yaml
_provenance:
  capturedSourceLineage:
    - section: skip-link
      origin: "pages/home.json#links.internal[0] 'Skip To Main Content' (AudioEye skip link)"
    - section: header
      origin: "site-wide system-component (pages/home.json#landmarks[0] header#header; nav[], brandLabel, ctas[0]; _brand-extraction.json#componentStyle.nav)"
    - section: hero
      origin: "pages/home.json#landmarks[main].children[0] section.home_header (h1, heroLede, hero-lg.webp, div.bottom_bg orange 250px) + improvement #1"
    - section: seasonal
      origin: "pages/home.json#promoModal (auto-open #popup: h1, text, packshot dunkin-pumpkin-mun-creamer3.webp, link) — relocated in-page per improvement #2 / direction-authorized"
    - section: flavors
      origin: "direction-authorized new (improvement #4) — consolidates pages/home.json#nav[FLAVORS].children + media.images nav thumbs 220×330"
    - section: recipes
      origin: "pages/home.json#landmarks[main] section.carousel-section (tiny-slider, 3 unique slides from carouselSlides; cssBackgrounds photos; recipe-icon symbol; cream-border-bottom-recipe.png) + improvements #3, #6, #8"
    - section: loyalty
      origin: "pages/home.json#landmarks[main] section.column-grid (Extras logo, QR, START EARNING TODAY!, pitch) + improvement #10"
    - section: retail
      origin: "pages/home.json section.zipcodefinder (title, WHERE TO BUY, 'Looking for other Dunkin' products? Click here') + improvements #5, #7"
    - section: footer
      origin: "site-wide system-component (pages/home.json#footerColumns + footer.page-footer text in home.html)"

  antiTemplatePass:
    - pattern: hero composition
      defaultReflex: "centered-stack hero with two-button CTA pair"
      alternatives:
        - "centred type-only hero with two pills (refused: generic SaaS silhouette, drops the packshot motif)"
        - "full-bleed photo hero with text overlay (refused: anti-toolbox 'hero text on photo'; no lifestyle photo captured)"
        - "captured 54/46 split with packshot straddling the white→orange seam, CTA moved into the orange lower ground (picked)"
      picked: "captured split + CTA in the orange seam band; pill + underlined text link (never two pills)"
      rationale: "_brand-extraction.json#motifs.patterns 'hero-with-product-packshot' — the seam straddle is the brand's signature; improvement #1 fills the empty 250px orange band"
    - pattern: recipe cards
      defaultReflex: "peek carousel with dots (captured) / generic 3-up rounded card grid"
      alternatives:
        - "keep carousel (refused: improvement #3, hides 2 of 3 recipes)"
        - "vertical recipe ledger list (refused: menu-board register wants cards with the photo; captured cards are the recipe signature)"
        - "static 3-up of the captured square white card (photo, whisk disc, pink caps title, serif meta, drip edge, card-lift) (picked)"
      picked: "static 3-up captured card"
      rationale: "Captured card anatomy preserved verbatim (square corners, card-lift shadow, cream-drip); only the carousel mechanic is removed. The 3-up grid is justified as the captured card shape, not a reflex"
    - pattern: flavour category row
      defaultReflex: "5-up image-card grid as category nav"
      alternatives:
        - "packshot carousel (refused: improvement #3 retires carousels)"
        - "list of product names only (refused: improvement #4 asks for the packshots)"
        - "three bare packshots on white, no card chrome, names in pink caps + serif size label (picked)"
      picked: "bare packshot row (3 items, no card boxes)"
      rationale: "Mirrors the captured FLAVORS mega-menu presentation (packshot + size label + caps name); bev/CPG flavour-row reference (drinkpoppi.com, direction.md referencesUsed)"
      reference: { source: websearch, url: "https://drinkpoppi.com/", grounds: "individual-flavor row near the top" }
    - pattern: CTA band (retail)
      defaultReflex: "full-width colour band, centred heading + pill"
      alternatives:
        - "split band with locator illustration (refused: no captured asset; would be invented)"
        - "inline zip-code form (refused: captured target is a page link; the widget lives on /where-to-buy)"
        - "captured centred orange band with coffee pill, sub-line moved onto white (picked)"
      picked: "captured band, contrast-fixed"
      rationale: "captured zipcodefinder band is the brand's retail signature; improvement #5 fixes the pill contrast (1.64 → 3.88:1)"
    - pattern: loyalty split
      defaultReflex: "logo-first three-column split (captured)"
      alternatives:
        - "CTA-only band with no logo (refused: Extras logo is the programme's mark)"
        - "two-column: pitch + CTA first, logo + QR as the mark (picked)"
      picked: "CTA-first two-column"
      rationale: "improvement #10; QR is secondary and ≥ 768px only"

  substrateTransitions:
    default: "Cup White (#ffffff) with the captured band rhythm: hero lower orange, recipe-band pink, retail-band orange (all captured; _brand-extraction.json#motifs.patterns two-tone-color-band)"
    exceptions:
      - section: seasonal
        substrate: "Cup White (captured promo-modal ground) — revised from Menu-Board Orange at Phase 2.5"
        purpose: "gives the limited-time Pumpkin Munchkin® drop (formerly a load-time modal) its own band, distinct from the hero's orange CTA band (improvement #2; critique P1)"
    note: "0 new substrate colours: every band ground is a captured ground. ≤ 2 cap respected."

  voiceClassification:
    - { section: skip-link, classification: captured-verbatim, copy: "Skip To Main Content", source: "links.internal[0]" }
    - { section: header, classification: captured-verbatim, copy: "COFFEE CREAMERS · FLAVORS · RECIPES · WHERE TO BUY · EXTRA EXTRA 32oz & 48oz · PUMPKIN MUNCHKIN® 32oz · EXTRA EXTRA COLD FOAM CREAMER 14oz", source: "brandLabel, nav[], ctas[0]" }
    - { section: header, classification: "direction-authorized chrome", copy: "Menu (hamburger label)", source: "mobile-nav-collapse.md stock pattern" }
    - { section: hero, classification: captured-verbatim, copy: "EXTRA CREAMY. EXTRA SWEET. / The way coffee creamer is meant to be— and always worth the run.", source: "heroHeadline, heroLede" }
    - { section: hero, classification: "direction-authorized rewrite", copy: "WHERE TO BUY (hero pill) · See the flavors", source: "direction.md § Variant A improvement #1; DESIGN-A.json#iaAudience.verbRenames" }
    - { section: seasonal, classification: captured-verbatim, copy: "IT'S BACK! · It’s Pumpkin Season! · Try Dunkin'® Pumpkin MUNCHKIN® Creamer for a limited time only", source: "promoModal.headings/text; packshot art; uplift-improvements.md #2 quotes verbatim" }
    - { section: seasonal, classification: captured-verbatim, copy: "PUMPKIN MUNCHKIN® (CTA label)", source: "nav[FLAVORS].children[2] label" }
    - { section: flavors, classification: captured-verbatim, copy: "FLAVORS · EXTRA EXTRA / 32oz & 48oz · PUMPKIN MUNCHKIN® / 32oz · EXTRA EXTRA COLD FOAM CREAMER / 14oz", source: "nav[FLAVORS]" }
    - { section: recipes, classification: captured-verbatim, copy: "RECIPES · LATTE MAXIMUS 5 Minutes Serves 1 · EASY TRES LECHES CAKE 1 Hour Serves 12-16 · COCONUT CREAM PIE BLENDER 10 Minutes Serves 1", source: "nav[RECIPES], carouselSlides[1..3]" }
    - { section: recipes, classification: "direction-authorized rewrite", copy: "descriptive photo alts", source: "improvement #6" }
    - { section: loyalty, classification: captured-verbatim, copy: "Upload receipts, earn points, get more Dunkin’ · START EARNING TODAY!", source: "landmarks[main] column-grid, ctas[1]" }
    - { section: loyalty, classification: "direction-authorized rewrite", copy: "alts: Dunkin' at Home Extras logo; QR code alt", source: "improvement #6 (logo wordmark text read from the captured image)" }
    - { section: retail, classification: captured-verbatim, copy: "FIND DUNKIN’ CREAMERS AT A STORE NEAR YOU · WHERE TO BUY · Looking for other Dunkin' products?", source: "zipcodefinder" }
    - { section: retail, classification: "direction-authorized rewrite", copy: "Shop more Dunkin' products", source: "improvement #7" }
    - { section: footer, classification: captured-verbatim, copy: "FLAVORS / MORE columns, Where to Buy, CONTACT US, © 2024 Danone North America, Terms, Privacy Policy, Cookie Settings, DD IP Holder LLC line", source: "footerColumns + home.html footer" }

  signatureElements:
    - { kind: motif, capturedSource: "_brand-extraction.json#motifs.patterns hero-with-product-packshot", mechanism: "packshot absolutely positioned across the white→orange seam", fallback: "static (no motion)" }
    - { kind: motif, capturedSource: "_brand-extraction.json#motifs.patterns cream-drip-edge (875×66)", mechanism: "<img> under each recipe card at card width (≤ 875px native, never upscaled)", fallback: "n/a (static)" }
    - { kind: motif, capturedSource: "_brand-extraction.json#motifs.patterns two-tone-color-band", mechanism: "flat full-bleed bands", fallback: "n/a" }

  surpriseTier_typeScaleYields: []

  compositionDelta_vs_B:
    - "section-presence: A keeps loyalty (white) and retail (orange) as two bands → B merges them into one coffee band"
    - "layout: A stacks a white CTA-first loyalty split over a centred orange retail band → B is a two-column split band on coffee"
    - "(surface) cream-drip on recipe cards in A vs the white→coffee seam in B (note: A's seasonal band also moved to white at Phase 2.5, so the seasonal-ground surface delta from DESIGN-A no longer applies; structural deltas unaffected)"
  compositionDelta_vs_C:
    - "section-presence: C adds a signage marquee row (three captured flavour names) between hero and recipes; A has none"
    - "layout: band-head strategy — A centres a 40px h2 inside each band → C opens recipes / loyalty / retail with full-width left-anchored 56px display-caps strips"
    - "(motion) A static; C kinetic-display"
```
