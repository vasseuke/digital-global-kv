<!-- stardust:provenance
  writtenBy:        stardust:prototype/shape
  writtenAt:        2026-10-15T10:05:00Z
  page:             home
  pageUrl:          https://www.dunkincreamer.com/
  variant:          C
  againstDirection: stardust/direction.md (Active 2026-10-15T08:55:50Z)
  consumedBy:       impeccable:craft (+ prototype Phase 2.4 motion application)
  inheritsCanon:    stardust/canon/ + DESIGN.json#extensions.canon (frozen by variant A, 2026-10-15T10:10:00Z)
  readArtifacts:
    - stardust/current/pages/home.json
    - stardust/current/_brand-extraction.json
    - stardust/current/assets/screenshots/home.png
    - DESIGN-C.md
    - DESIGN-C.json (extensions.motion.register = kinetic-display)
    - DESIGN.md
    - DESIGN.json (extensions.canon)
    - stardust/canon/canon.css, header.html, footer.html, nav-script.html, modules/*.html
    - stardust/direction.md
    - stardust/uplift-improvements.md
    - stardust/prototypes/home-A-shape.md (sibling, for Discipline 10)
    - stardust/prototypes/home-B-shape.md (sibling, for Discipline 10)
    - skills/prototype/reference/motion-registers.md, motion-runtime.md, motion-attributes.md, motion-validation.md
  variantIsolation: "DESIGN-A.* / DESIGN-B.* stashed in stardust/.work/variant-stash/ for this run; only DESIGN-C.* visible"
  stardustVersion:  0.29.1
-->
---
slug: home
url: https://www.dunkincreamer.com/
register: brand
variant: C
role: "What if motion was part of the identity? — the shouted two-beat caps move like a menu board flipping to today's order"
surprise: high
dominantDimension: register/kinetic-menu-board-signage
iaFidelity: reimagined
motion: cinematic (kinetic-display, from DESIGN-C.json#extensions.motion.register)
fidelity: quick
---

# Page shape: home — Variant C ("The Menu Board Flips to Your Order")

C inherits A's frozen canon. It keeps the `:root` colour roles and families, the header
and footer chrome byte-for-byte, the compound CSS (pills, links, tags, nav/mega, recipe
and flavour cards, footer, legal) and the module renderings for hero, seasonal, flavour
row, recipe row, loyalty band and retail band. It keeps A's section sequence and A's
IA priorities. Two things change structurally, and both come from C's captured trait,
DunkinSans-ExtraBold display caps used as the page's structural voice:

1. One **signage marquee row** carrying only the three captured flavour names.
2. **Band-head strips.** Every major band opens with a full-width, left-anchored
   display-caps h2 (clamp 40–56px) above a 2px rule in the band's ink colour. A
   centres a 40px h2 inside each band instead.

The bet is motion, in the kinetic-display register. It has four beats and nothing else:
- the h1 unmasks letter by letter, one order-beat at a time;
- section heads wipe in left to right as they scroll in;
- one marquee row runs;
- recipe numerals flip like a departure board before they land.

Every departure from canon is marked inline with `data-deviation="<reason>"`.

## Sections (in render order)

0. **skip-link** (chrome, canon `skip-link.html`): "Skip To Main Content" → `#main`.
1. **header** (system-component `header`, canon `header.html` verbatim): white, in
   flow, never sticky. No motion (DESIGN-C `motion.static`).
2. **hero** (canon module `hero-packshot-seam`, deviation `display-step-96`): A's
   54/46 split. The orange h1 "EXTRA CREAMY. EXTRA SWEET." sits at DESIGN-C
   heading-xxl, clamp(56px, 6.7vw, 96px), two beats on two lines, each beat
   `white-space: nowrap`. The pink serif lede stays static. The packshot straddles the
   white→orange seam. The orange lower ground keeps the coffee WHERE TO BUY pill and the
   white 28px "See the flavors" link (canon, improvement #1 / #5).
   *Motion:* each beat is a `[data-split]` span. On load, letters unmask
   `clip-path: inset(0 0 100% 0) → 0` while rising from translateY(60%) on the expo
   ease. The runtime splits the letters; the register's `letterReveal` keyframe on the
   letter spans drives the timing (kinetic-display § hero monogram unmask on load).
   Beat 2 trails beat 1 by 120ms. The h1 keeps `aria-label` with the captured text.
3. **marquee** (NEW module `signage-marquee`, direction-authorized, direction.md §
   Variant C "one signage marquee row of the three captured flavour names between hero
   and recipes"): a full-bleed **Go Pink** strip directly under the hero's orange
   ground. The orange→pink seam is the captured hero→recipe-band adjacency. It holds
   one row of white DunkinSans-ExtraBold 28px caps, `EXTRA EXTRA • PUMPKIN MUNCHKIN® •
   EXTRA EXTRA COLD FOAM CREAMER •`, repeated (white on pink, 5.11:1). The separators
   are white 10px discs (no glyph). Sans only, with no serif, no slogan and no link
   copy. The duplicated half of the track is `aria-hidden`. A white circular
   pause/play control (44×44, `aria-pressed`) satisfies WCAG 2.2.2 for keyboard and
   touch users, and hovering over the strip also pauses it. Focus-within is not wired: the control is the strip's only focusable child, so pausing on focus would leave its "play" state inert while it holds focus (finish review #5, declined with reason).
   *Static reference:* the row is still and the control is not rendered.
4. **seasonal** (canon module `seasonal-band`): Cup White ground. Pink "IT'S BACK!" tag
   on the packshot, orange h2 "It’s Pumpkin Season!" (40px, heading-lg, kept), coffee
   28px line and pink PUMPKIN MUNCHKIN® pill. *Motion:* the h2 is a `.display-head`,
   so its words wipe in. The section h2 rule in direction.md applies to every section
   head.
5. **flavors** (canon module `flavour-row`, deviation `band-head-strip`): white
   ground with a Saucer Grey hairline above it, kept from canon. The h2 "FLAVORS" is
   now the left-anchored 56px coffee strip head with a 2px coffee rule. The three bare
   packshot tiles are unchanged (pink caps names, serif sizes, product links).
   *Motion:* strip wipe.
6. **recipes** (canon module `recipe-row`, deviation `band-head-strip`): pink
   full-bleed band. A white 56px "RECIPES" strip head with a 2px white rule, then
   the static 3-up of square white cards (card-lift, whisk disc, pink caps title, serif
   meta, cream drip under each card). *Motion:* strip wipe. The meta numerals carry
   `[data-flip]`: times "5", "1", "10" and serves "1", "12"–"16", "1". Each numeral is
   its own span, and the DOM text is always the captured value.
7. **loyalty** (canon module `loyalty-band`, deviation `band-head-strip`): white
   ground. The strip head "Upload receipts, earn points, get more Dunkin’" (coffee,
   56px, CSS caps) spans the container with a 2px coffee rule. Below it, the CTA row
   comes first: the pink START EARNING TODAY! pill on the left, and the Extras logo plus
   QR (≥ 768px only, improvement #10) on the right. *Motion:* strip wipe.
8. **retail** (canon module `cta-band`, deviation `band-head-strip`): orange
   full-bleed band. The white 56px strip head "FIND DUNKIN’ CREAMERS AT A STORE NEAR
   YOU" is left-anchored with a 2px white rule, followed by the coffee WHERE TO BUY pill
   (left). The captured sub-line stays on white below the band: "Looking for other
   Dunkin’ products?" + "Shop more Dunkin’ products" (improvement #7). *Motion:* strip
   wipe.
9. **footer** (system-component `footer`, canon `footer.html` verbatim): white, no
   motion.

## Layout strategy

- Canon shell 1920px, container 1300px + 24px gutters (16px ≤ 640), breakpoints
  1020 / 767 / 640 / 480 kept.
- **Variant-token deviation from canon pins** (logged per canon-extraction §
  Conflict resolution; DESIGN-C is authoritative for C):
  - section padding is 48 / 36 / 24px, against the canon's 64 / 48 / 32;
  - the ladder is 96 → 56 → 28px, against the canon's 76 → 40 → 28;
  - band heads are left-anchored strips, against the canon move "band heads are
    centred 40px".
- Band-head strip: `display: block; width: 100%; text-align: left; padding-bottom:
  24px; border-bottom: 2px solid currentColor; margin-bottom: 40px`. Strip words are
  `.word-mask > .word` inline-blocks, so the wipe stays inside the line box.
- Marquee: `overflow: hidden` strip, padding-block 20px. `.marquee__track` is a flex
  row of two identical groups animating `translateX(0 → -50%)` over 30s linear
  (DESIGN-C `marquee.speed` 30). It runs at 60s ≤ 767px (register mobile fallback:
  speed halved).
- Hero: the 54/46 grid is kept. The 96px beats fit the copy column at ≥ 1280. Below
  that, the clamp shrinks them (≤ 480 uses canon's clamp(34px, 10.4vw, 48px)).
- Substrate sequence: white/orange hero → **pink marquee** → white seasonal → white
  flavours (canon hairline) → pink recipes → white loyalty → orange retail → white
  footer.

## Motion stack (kinetic-display — Phase 2.4)

| # | Choreography | Attr / hook | Trigger | Timing | End state (no-JS / reduced) |
|---|---|---|---|---|---|
| 1 | `h1-beat-unmask` | `[data-split]` on the two beat spans + `letterReveal` keyframe | load | 40ms per letter, beat 2 offset 120ms, 800ms per letter, expo; last letter starts ≤ 600ms | plain h1 text (no split without JS; spans forced visible under reduce) |
| 2 | `section-head-wipe` | `.display-head .word` (runtime clip-path loop) | scroll progress (85% → 55% vh) | per-unit progress stagger 0.15; the two long heads (loyalty, retail) wipe in ≤ 3 phrase units so the last unit completes before max scroll at 1920/2560 (Pass 3c); on phones (≤ 767px) units flow inline so the wrap matches the static file exactly | plain h2 |
| 3 | `signage-marquee` | `.marquee__track` (`marqueeScroll`) | continuous; pauses on hover or via the control | 30s loop (60s ≤ 767) | static row, `animation: none`, control hidden |
| 4 | `recipe-numeral-flip` | `[data-flip="N"]` | IntersectionObserver, once | 8–11 steps × 60ms | captured digits in DOM; flip pre-marked done under reduce |

Lenis smooth scroll (lerp 0.1, `smoothWheel: !reduce`) loads from `lenis.min.js` /
`lenis.min.css`, staged next to the file. `animConfig` is tuned to the kinetic-display
row: `parallax.translate` 30, `cards.slide` 48, `cards.stagger` 0.16.
No `[data-anim]` / `[data-tile-anim]` is emitted, because DESIGN-C keeps buttons,
photos, packshots, the serif and chrome static. There is no parallax and no
`[data-countup]`, since the page has no count values. `[data-fill]` and `.live-sweep`
are never emitted (register-forbidden).

**Letter-stagger yield.** The DESIGN-C token `letterStagger` 50ms would start the last
h1 letter at 670ms (13 + 12 glyphs, 120ms beat offset). That is above the Pass 6f
600ms per-section stagger ceiling. The gate wins, so the h1 uses 40ms per letter
(last start 560ms). The yield is recorded in `_provenance.motion.tokenYields`.

## Key states

- Hover/focus: canon 300ms colour transitions only.
- Marquee: running → paused (hover, or the control `aria-pressed="true"`).
- Reduced motion: every move is at its end state; the marquee is a static row and the
  control is hidden.
- No JS: identical to the static reference (noscript override). The h1 is plain text.

## Interaction model

- Header `<details>` mega and stock hamburger: canon `nav-script.html`, verbatim.
- All CTAs link to captured targets. Hero "See the flavors" → `#flavors`. Lenis never
  intercepts anchors (native jump).
- No modal, no carousel, no auto-open.

## Data attributes

- `a.skip-link` (chrome)
- `header[data-section="header"]…[data-canon][data-nav-collapse="hamburger"]` (canon)
- `section[data-section="hero"][data-intent="product-first hook + primary action"][data-layout="split-media"][data-media="image"][data-module="hero-packshot-seam"][data-deviation="display-step-96"]`
- `section[data-section="marquee"][data-intent="signage: the flavour line-up in motion"][data-layout="full-bleed"][data-items="3"][data-module="signage-marquee"]`
- `section[data-section="seasonal"]…[data-module="seasonal-band"]`
- `section#flavors[data-section="flavors"]…[data-module="flavour-row"][data-deviation="band-head-strip"]`
- `section[data-section="recipes"]…[data-module="recipe-row"][data-fragment="recipe-card"][data-fragment-role="reuse"][data-fragment-source="/learn-more/coffee-creamer-recipes/"][data-deviation="band-head-strip"]`
- `section[data-section="loyalty"]…[data-module="loyalty-band"][data-deviation="band-head-strip"]`
- `section[data-section="retail"]…[data-module="cta-band"][data-deviation="band-head-strip"]`
- `footer[data-section="footer"]…[data-canon]` (canon)
- `body[data-template="landing"][data-variant="C"]`; the cinematic file adds
  `data-motion-register="kinetic-display"` on `<body>`.

## Unsourced content (placeholder list)

(none). Every literal is either captured-verbatim or a direction-authorized rewrite
already recorded for A. Captured-verbatim sources: headings, heroLede, ctas, nav,
footer, promoModal and carouselSlides. The rewrites are hero WHERE TO BUY + "See the
flavors", "Shop more Dunkin’ products" and descriptive alts. The marquee only
re-sets the three captured product names (nav[FLAVORS].children). The pause control
label "Pause the flavour ticker" / "Play the flavour ticker" is direction-authorized
chrome (friction #3 analogue: an a11y control label, not content).

Asset gaps (not placeholders), inherited from A: the flavour packshots are 220×330
(1× at DPR 2), and the recipe photos are 826×430.

## Open questions for craft

- Resolved here: DESIGN-C names three major bands (recipes, loyalty, retail) for the
  strips. The flavour row is a full band too, and leaving it as A's centred 40px head
  would put two head systems on one page. So the strip applies to flavours as well.
  Seasonal is a split composition with its own 40px display line, so it keeps that
  h2 and only gains the wipe.
- Resolved here: the marquee goes directly under the hero, not between flavours and
  recipes. Next to the flavour row, the same three names would repeat back-to-back. Under
  the hero, the strip works as a menu-board ticker for the line-up the h1 introduces.

---

```yaml
_provenance:
  capturedSourceLineage:
    - section: skip-link
      origin: "pages/home.json#links.internal[0] 'Skip To Main Content' (canon skip-link.html)"
    - section: header
      origin: "site-wide system-component (canon header.html ← pages/home.json#landmarks[0] header#header; nav[], brandLabel, ctas[0])"
    - section: hero
      origin: "canon module hero-packshot-seam ← pages/home.json section.home_header (h1, heroLede, hero-lg.webp, div.bottom_bg orange) + improvement #1; display step 96px per DESIGN-C heading-xxl"
    - section: marquee
      origin: "direction-authorized new (direction.md § Variant C: 'One signage marquee row of the three captured flavour names between hero and recipes'; DESIGN-C § Signage Marquee) — copy = pages/home.json#nav[FLAVORS].children labels; ground = captured Go Pink band (_brand-extraction.json#motifs.patterns two-tone-color-band)"
    - section: seasonal
      origin: "canon module seasonal-band ← pages/home.json#promoModal (relocated in-page, improvement #2)"
    - section: flavors
      origin: "canon module flavour-row ← pages/home.json#nav[FLAVORS].children (improvement #4); band-head strip per DESIGN-C"
    - section: recipes
      origin: "canon module recipe-row ← pages/home.json section.carousel-section (3 unique slides) + improvements #3, #6, #8; band-head strip + [data-flip] numerals per DESIGN-C"
    - section: loyalty
      origin: "canon module loyalty-band ← pages/home.json section.column-grid + improvement #10; band-head strip per DESIGN-C"
    - section: retail
      origin: "canon module cta-band ← pages/home.json section.zipcodefinder + improvements #5, #7; band-head strip per DESIGN-C"
    - section: footer
      origin: "site-wide system-component (canon footer.html ← pages/home.json#footerColumns + home.html footer)"

  surpriseMoves:
    - move: typographic-substitution (display caps as structure)
      cliche: "centred 40px section titles floating inside each band (A; the universal band-stack head)"
      capturedSource: "_brand-extraction.json#type.headingLevels — DunkinSans-ExtraBold reaches display scale once (h1 76.34px); voiceTable.toneMetrics.displayTextUppercasePercent 78; PRODUCT.md 'talks like a menu board rather than a magazine'"
      rationale: "the captured display caps become the menu-board header bar that opens every band — full-width, left-anchored, ruled — so the page reads like a counter board with sections"
    - move: kinetic signage (motion as identity)
      cliche: "a static page where the only motion is hover colour"
      capturedSource: "direction.md § Variant C; DESIGN-C.json#extensions.motion (kinetic-display) — the two-beat order claim EXTRA CREAMY. / EXTRA SWEET. is literally a call-and-response order"
      rationale: "the h1 lands one order-beat at a time and the recipe numbers flip like a board — motion carries the brand's menu-board voice; colour and IA hold still"
    - move: document-shape substitution (menu board)
      cliche: "hero-then-bands silhouette with headings as decoration"
      capturedSource: "PRODUCT.md Brand Personality ('menu board'); captured flat band rhythm"
      rationale: "header strips + one ticker row + flip numerals turn the band stack into a menu board without re-ordering the captured IA (same IA as A — role contract)"

  antiTemplatePass:
    - pattern: section heads
      defaultReflex: "centred uppercase h2 at the 40px step inside every band (A / canon move)"
      alternatives:
        - "keep A's centred 40px heads and animate them (refused: motion without the trait — DESIGN-C promotes display caps to the structural voice; Discipline 10 would see no layout delta)"
        - "oversized 120px+ outline/stencil heads (refused: DESIGN-C caps display at 96px; outline type invents a treatment the brand never uses; 'the bet is motion, not size')"
        - "full-width left-anchored 56px caps strip with a 2px ink rule, opening each band (picked)"
      picked: "band-head strip"
      rationale: "DESIGN-C § Band Head Strip; the rule and left anchor read as a menu-board header bar; the static end state is a plain h2"
      reference: { source: websearch, url: "https://www.dunkindonuts.com/en", grounds: "parent brand's all-caps display section heads (direction.md referencesUsed)" }
    - pattern: marquee / ticker
      defaultReflex: "a brand-claim marquee of invented slogans, multiple rows, serif or outline type"
      alternatives:
        - "no marquee (refused: direction.md § Variant C names one marquee row as a signature move)"
        - "slogan ticker 'EXTRA CREAMY • EXTRA SWEET • WORTH THE RUN' (refused: re-sets the h1 one band below it; DESIGN-C One-Marquee Rule = captured product names only)"
        - "one pink strip of the three captured flavour names, sans only, pause control, directly under the hero (picked)"
      picked: "flavour-name signage strip"
      rationale: "drinkpoppi.com runs a repeating brand marquee (direction.md referencesUsed, register verification); captured names only; WCAG 2.2.2 control"
      reference: { source: websearch, url: "https://drinkpoppi.com/", grounds: "repeating marquee band in a bev/CPG homepage" }
    - pattern: hero composition
      defaultReflex: "centred-stack hero with two-button CTA pair"
      alternatives:
        - "full-viewport kinetic type hero with the packshot below the fold (refused: breaks the first-viewport product-first-hero IA priority and the seam signature)"
        - "B's link-on-white hero (refused: that is B's deviation; C carries A's IA)"
        - "canon split hero; the h1 alone carries motion, at the 96px step (picked)"
      picked: "canon hero, kinetic h1"
      rationale: "_brand-extraction.json#motifs.patterns hero-with-product-packshot preserved; motion concentrated on the one captured display-scale use"
    - pattern: recipe cards
      defaultReflex: "peek carousel (captured) / cards that fade-and-rise on scroll"
      alternatives:
        - "staggered card entrances (refused: DESIGN-C keeps photos static; soft fades are register-refused; adds [data-anim] count for no brand reason)"
        - "vertical recipe ledger with big numerals (refused: invents a recipe-index document the brand doesn't have)"
        - "canon static 3-up; only the time/serves numerals flip (picked)"
      picked: "canon recipe-row + [data-flip] numerals"
      rationale: "the captured meta 'N Minutes | Serves N' is the page's only menu-board data; flipping it is the departure-board move without moving the photo"
    - pattern: CTA bands (loyalty + retail)
      defaultReflex: "centred heading + pill (A's shape)"
      alternatives:
        - "merge into one band (refused: that is B's structural move; C keeps A's IA)"
        - "keep centred 40px (refused: no trait engagement)"
        - "left-anchored strip head opening the band, action row below, captured order kept (picked)"
      picked: "strip-headed bands"
      rationale: "DESIGN-C § Layout 'Each major band (recipes, loyalty, retail) opens with a left-anchored band-head strip'"

  substrateTransitions:
    default: "Cup White (#ffffff) with the captured band rhythm: hero lower orange, recipe-band pink, retail-band orange (_brand-extraction.json#motifs.patterns two-tone-color-band)"
    exceptions:
      - section: marquee
        substrate: "Go Pink strip (captured recipe-band ground)"
        purpose: "the signage ticker — the one marquee row of the flavour names, directly under the hero's orange ground (captured orange→pink adjacency)"
    note: "1 exception; 0 new colours. ≤ 2 cap respected."

  voiceClassification:
    - { section: skip-link, classification: captured-verbatim, copy: "Skip To Main Content", source: "links.internal[0]" }
    - { section: header, classification: captured-verbatim, copy: "COFFEE CREAMERS · FLAVORS · RECIPES · WHERE TO BUY · flavour names + sizes", source: "canon header.html ← brandLabel, nav[], ctas[0]" }
    - { section: header, classification: "direction-authorized chrome", copy: "Menu (hamburger label)", source: "mobile-nav-collapse.md stock pattern" }
    - { section: hero, classification: captured-verbatim, copy: "EXTRA CREAMY. EXTRA SWEET. / The way coffee creamer is meant to be— and always worth the run.", source: "heroHeadline, heroLede" }
    - { section: hero, classification: "direction-authorized rewrite", copy: "WHERE TO BUY (hero pill) · See the flavors", source: "direction.md § Variant A improvement #1 (floor for C)" }
    - { section: marquee, classification: captured-verbatim, copy: "EXTRA EXTRA · PUMPKIN MUNCHKIN® · EXTRA EXTRA COLD FOAM CREAMER", source: "nav[FLAVORS].children labels" }
    - { section: marquee, classification: "direction-authorized chrome (per friction #3)", copy: "Pause the flavour ticker / Play the flavour ticker (control aria-label)", source: "WCAG 2.2.2 control for the direction-authorized marquee" }
    - { section: seasonal, classification: captured-verbatim, copy: "IT’S BACK! · It’s Pumpkin Season! · Try Dunkin’® Pumpkin MUNCHKIN® Creamer for a limited time only · PUMPKIN MUNCHKIN®", source: "promoModal; nav[FLAVORS].children[2]" }
    - { section: flavors, classification: captured-verbatim, copy: "FLAVORS · EXTRA EXTRA 32oz & 48oz · PUMPKIN MUNCHKIN® 32oz · EXTRA EXTRA COLD FOAM CREAMER 14oz", source: "nav[FLAVORS]" }
    - { section: recipes, classification: captured-verbatim, copy: "RECIPES · LATTE MAXIMUS 5 Minutes | Serves 1 · EASY TRES LECHES CAKE 1 Hour | Serves 12-16 · COCONUT CREAM PIE BLENDER 10 Minutes | Serves 1", source: "carouselSlides[1..3]" }
    - { section: recipes, classification: "direction-authorized rewrite", copy: "descriptive photo alts", source: "improvement #6" }
    - { section: loyalty, classification: captured-verbatim, copy: "Upload receipts, earn points, get more Dunkin’ · START EARNING TODAY!", source: "column-grid, ctas[1]" }
    - { section: loyalty, classification: "direction-authorized rewrite", copy: "logo / QR alts", source: "improvement #6" }
    - { section: retail, classification: captured-verbatim, copy: "FIND DUNKIN’ CREAMERS AT A STORE NEAR YOU · WHERE TO BUY · Looking for other Dunkin’ products?", source: "zipcodefinder" }
    - { section: retail, classification: "direction-authorized rewrite", copy: "Shop more Dunkin’ products", source: "improvement #7" }
    - { section: footer, classification: captured-verbatim, copy: "canon footer.html (columns, CONTACT US, legal verbatim)", source: "footerColumns + home.html footer" }

  signatureElements:
    - { kind: motif, capturedSource: "_brand-extraction.json#motifs.patterns hero-with-product-packshot", mechanism: "canon hero: packshot straddles the white→orange seam (static — never animated)", fallback: "static" }
    - { kind: motif, capturedSource: "_brand-extraction.json#motifs.patterns cream-drip-edge (875×66)", mechanism: "canon: <img> under each recipe card, ≤ native width, never animated", fallback: "static" }
    - { kind: motif, capturedSource: "_brand-extraction.json#motifs.patterns two-tone-color-band", mechanism: "flat full-bleed bands; marquee strip on the captured pink", fallback: "n/a" }

  surpriseTier_typeScaleYields: []

  compositionDelta_vs_A:
    - "section-presence: C adds a full-bleed signage marquee row (module signage-marquee, three captured flavour names) directly under the hero; A has no such row"
    - "layout: band-head strategy — A centres a 40px h2 inside each band → C opens flavours / recipes / loyalty / retail with a full-width, left-anchored 56px display-caps strip over a 2px ink rule; loyalty and retail actions re-flow to a left-anchored action row under the strip"
    - "(surface, not counted) type ladder 76→40→28 → 96→56→28; section padding 64/48/32 → 48/36/24"
    - "(motion, not counted) A static; C kinetic-display (h1 beat unmask, head wipes, marquee, numeral flips)"
  compositionDelta_vs_B:
    - "section-presence: B merges loyalty + retail into one coffee band → C keeps them as two bands (white loyalty, orange retail) on A's sequence"
    - "section-presence: C adds the signage marquee row; B has none"
    - "section-order: B runs hero → flavours → recipes → seasonal → coffee → C runs A's hero → (marquee) → seasonal → flavours → recipes → loyalty → retail"
    - "layout: B's two-column split coffee band with centred-canon heads → C's full-width left-anchored 56px display-caps band-head strips"
    - "(surface/motion, not counted) B coffee ground amplified, static; C colour as A, kinetic-display"
```

## Validator self-check (Phase 1)

| # | Rule | Result |
|---|---|---|
| 1 | Lineage per section | 10/10 sections carry an origin |
| 2 | Anti-template pass, ≥ 2 alternatives each | 5 patterns, 3 alternatives each, picked + rationale (2 reference-grounded) |
| 3 | Surprise tier declared, not capped (ia-fidelity reimagined) | `high` (default for C): two clichés replaced (centred band heads → strips; static page → kinetic signage) + one document-shape substitution (menu board) |
| 3 | Signature preservation | hero seam, cream drip, flat bands — all kept, all static |
| 4 | Substrate cap ≤ 2 | 1 exception (pink marquee strip), 0 new colours |
| 5 | Heading hierarchy + voice classification | one h1; h2 per band (seasonal, flavors, recipes, loyalty, retail); h3 per card; 10/10 sections classified; no placeholders |
| 10 | dominantDimension distinct (A `craft/flat-enamel-sign-bands`, B `ground-family/coffee-ground-promoted`) | `register/kinetic-menu-board-signage` — distinct |
| 10 | compositionDelta vs A ≥ 2 structural | 2 structural (section-presence, layout) |
| 10 | compositionDelta vs B ≥ 2 structural | 4 structural (2 × section-presence, section-order, layout) |

Hands-off: the user-confirmation wait is skipped (no user channel in the autonomous uplift
subagent; direction.md + DESIGN-C are the brief). This brief is the record.
