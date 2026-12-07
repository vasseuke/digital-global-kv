<!-- stardust:provenance
  writtenBy:        stardust:prototype/shape
  writtenAt:        2026-10-15T10:40:00Z
  page:             home
  pageUrl:          https://www.dunkincreamer.com/
  variant:          B
  againstDirection: stardust/direction.md (Active 2026-10-15T08:55:50Z)
  consumedBy:       impeccable:craft
  inheritsCanon:    stardust/canon/ + DESIGN.json#extensions.canon (frozen by variant A, 2026-10-15T10:10:00Z)
  readArtifacts:
    - stardust/current/pages/home.json
    - stardust/current/_brand-extraction.json
    - stardust/current/assets/screenshots/home.png
    - DESIGN-B.md
    - DESIGN-B.json
    - DESIGN.md
    - DESIGN.json (extensions.canon)
    - stardust/canon/canon.css, header.html, footer.html, modules/*.html
    - stardust/direction.md
    - stardust/uplift-improvements.md
    - stardust/prototypes/home-A-shape.md (sibling, for Discipline 10)
  variantIsolation: "DESIGN-A.* / DESIGN-C.* stashed in stardust/.work/variant-stash/ for this run; only DESIGN-B.* visible"
  stardustVersion:  0.29.1
-->
---
slug: home
url: https://www.dunkincreamer.com/
register: brand
variant: B
role: "one captured trait amplified — What if Dunkin' coffee brown, today only ink and a hover, became the ground the cream pours onto?"
surprise: medium
dominantDimension: ground-family/coffee-ground-promoted
iaFidelity: reimagined
motion: static
fidelity: quick
---

# Page shape: home — Variant B ("Cream Poured on Coffee")

B inherits A's frozen canon: the `:root` token values, the header and footer
chrome byte-for-byte, the compound CSS (`canon.css`: pills, links, tags, band
heads, nav/mega, recipe and flavour cards, footer, legal), and the module renderings
for hero, seasonal, flavour row and recipe row. B changes colour proportion and
one band. Coffee brown `#3e342f` (51 text uses in the capture, never a ground)
becomes the page's single deep ground. Every departure from a canon module is
marked inline with `data-deviation="<reason>"`.

The story the page tells: the order (h1) and the bottles, then the line-up, then
what to make with it. This season's drop then pours over a cream-drip edge into one
coffee band, the cup, where the shopper is invited to earn and sent to a store.

## Sections (in render order)

0. **skip-link** (chrome, canon `skip-link.html`): "Skip To Main Content" → `#main`.
1. **header** (system-component `header`, canon `header.html` verbatim): white, in
   flow, never sticky. Lockup, FLAVORS `<details>` mega, RECIPES, pink WHERE TO BUY
   pill; stock hamburger ≤ 1020px.
2. **hero** (canon module `hero-packshot-seam`, one deviation): the captured 54/46
   split. The orange two-beat h1 "EXTRA CREAMY. EXTRA SWEET." and the pink serif lede
   sit on white, with the packshot straddling the white→orange seam (signature).
   **Deviation `orange-carries-no-text`:** the orange lower ground keeps only the
   packshot and the coffee WHERE TO BUY pill (56px; the label is white on coffee at
   12.09:1, so it sits on the pill, not on the orange). The "See the flavors" link
   moves off orange onto white, under the lede, as a pink underlined ExtraBold link
   (5.11:1). This enacts direction.md § Variant B "Orange leaves all text grounds" and
   resolves the conflict with DESIGN-B.md § Colors, which still lists a white 28px
   link on the hero orange. Direction wins.
3. **flavors** (canon module `flavour-row`, re-sequenced): white ground, centred
   orange h2 "FLAVORS", three bare packshot tiles (pink caps names, serif sizes) linking
   to their product pages. **Moved up to sit directly under the hero.** This puts the
   line-up first (PRODUCT.md Product Principle 3, "Flavours first, recipes and seasonal
   drops as reasons to buy"; improvement #4, "near the top"). The canon top hairline is
   dropped because the band now follows the hero's orange ground.
4. **recipes** (canon module `recipe-row`, one deviation): pink full-bleed band, white
   h2 "RECIPES", static 3-up of square white cards with card-lift, whisk disc, pink
   caps title and serif meta. **Deviation `drip-relocated-to-coffee-seam`:** the three
   per-card cream drips are removed (DESIGN-B.json `componentStyle.cards.imageTreatment`
   is "no drip on cards"). The drip appears exactly once on the page, at the coffee seam.
   Band bottom padding drops the +32px drip allowance.
5. **seasonal** (canon module `seasonal-band`, re-sequenced): Cup White ground. The
   packshot carries the live pink "IT'S BACK!" tag, with orange h2 caps, a coffee 28px
   line and the pink PUMPKIN MUNCHKIN® pill. **Moved from under the hero to sit
   directly above the coffee band.** Its white ground is the cream that pours over the
   drip seam into the cup, and the limited-time pill is followed immediately by
   WHERE TO BUY. This also resolves A's critique advisory: "seasonal and Flavors bands
   read as one white section; Pumpkin Munchkin® shown twice in a row". The recipe band
   now separates the two. Recorded deviation: improvement #2 placement ("right under
   the hero"). Its substance is kept: the modal is retired, the drop is an in-page band,
   and it uses captured palette roles and loaded faces.
6. **coffee** (NEW module `coffee-band`, merging canon `loyalty-band` + `cta-band`,
   direction-authorized): one full-bleed Coffee Ground (`#3e342f`) band, the only
   coffee ground on the page (One Cup Rule).
   - **Seam:** the captured cream-drip edge (`cream-border-bottom-recipe.png`, 875×66)
     hangs from the white seasonal band into the coffee. It is centred at native width
     (`max-width: 875px`, `width: 100%`), so it shrinks on phones and is never upscaled.
   - **Split (two columns ≥ 1021px, captured order kept; each half flows head →
     pill → aside, heads top-aligned; subgrid dropped at Phase 2.5 so the store
     pill follows its head directly):**
     - *Loyalty half (first):* orange h2 caps "Upload receipts, earn points, get more
       Dunkin’" (40px, 3.88:1 large), white pill / coffee label "START EARNING TODAY!"
       → dunkinextras.com (CTA first, improvement #10). The Extras logo and QR code sit
       on a square white plate: both captured files have opaque white grounds, so the
       plate is the logo's own ground, rendered as the brand's square white surface.
       The QR is shown ≥ 768px only.
     - *Store half (second):* orange h2 caps "FIND DUNKIN’ CREAMERS AT A STORE NEAR YOU"
       (40px), white pill "WHERE TO BUY" → /where-to-buy-dunkin-creamer/, then the
       captured sub-line in white body: "Looking for other Dunkin’ products?" + white
       underlined link "Shop more Dunkin’ products" (improvement #7; 12.09:1).
     - Halves are divided by a 1px Saucer Grey hairline (utility role, DESIGN-B).
   - ≤ 1020px: the halves stack (loyalty first, then store), with a horizontal hairline
     between them.
7. **footer** (system-component `footer`, canon `footer.html` verbatim): white.

## Layout strategy

- Canon pins unchanged: shell 1920px, container 1300px + 24px gutters (16px ≤ 640),
  section padding 64 / 48 / 32px, breakpoints 1020 / 767 / 640 / 480, type ladder
  76 → 40 → 28px (h2 36px ≤ 1020, 32px ≤ 640).
- Coffee band: `padding-block: calc(var(--section-padding) + 24px) var(--section-padding)`.
  The drip hangs from the seam: its 22px lip is clipped so the white seasonal ground
  stands in for it, and it is held at 600px on phones. Grid `1fr 1px 1fr`, column gap
  64px, with the hairline as the middle track. Each half flows `[head] [action] [aside]`
  with a 32px gap, and the heads are top-aligned. (A sub-grid that aligned the pills
  was tried and dropped at Phase 2.5: it left a 70px gap under the shorter store head.)
- Substrate sequence: white/orange hero → white flavours → pink recipes → white
  seasonal → **coffee** → white footer. No two same-ground bands are adjacent (the
  hero's orange CTA ground separates hero-white from flavours-white).

## Key states

- Static. Hover/focus: 300ms colour transitions only. White pill on coffee →
  coffee fill, white label, 2px white inset ring on hover. Revised at Phase 2.5:
  the drafted Saucer Grey hover read ≈ 1.1:1 against white. DESIGN-B was amended to
  match. The white underlined link
  on coffee stays white on hover; only the underline thickens (2px → 3px). Orange on
  coffee at 18px would be 3.88:1, below the 4.5:1 body-text floor. Focus ring 3px white on coffee and orange, coffee on light
  grounds.

## Interaction model

- Header `<details>` mega and stock hamburger: canon `nav-script.html`, verbatim.
- All CTAs link to captured targets. Hero "See the flavors" → `#flavors`.
- No modal, no carousel, no auto-open, no motion.

## Data attributes

- `a.skip-link` (chrome)
- `header[data-section="header"][data-intent="navigate"][data-layout="contained"][data-module="site-header"][data-canon][data-nav-collapse="hamburger"]`
- `section[data-section="hero"][data-intent="product-first hook + primary action"][data-layout="split-media"][data-media="image"][data-module="hero-packshot-seam"][data-deviation="orange-carries-no-text"]`
- `section#flavors[data-section="flavors"][data-intent="product line-up"][data-layout="grid"][data-items="3"][data-media="image"][data-module="flavour-row"][data-deviation="resequenced-under-hero"]`
- `section[data-section="recipes"][data-intent="usage inspiration"][data-layout="grid"][data-items="3"][data-media="image"][data-module="recipe-row"][data-fragment="recipe-card"][data-fragment-role="reuse"][data-fragment-source="/learn-more/coffee-creamer-recipes/"][data-deviation="drip-relocated-to-coffee-seam"]`
- `section[data-section="seasonal"][data-intent="limited-time drop"][data-layout="split-media"][data-media="image"][data-module="seasonal-band"][data-deviation="resequenced-above-coffee-seam"]`
- `section[data-section="coffee"][data-intent="loyalty funnel + drive action: find a store"][data-layout="split"][data-items="2"][data-media="image"][data-module="coffee-band"][data-merges="loyalty-band cta-band"]`
  with child `div[data-slot="loyalty"]` and `div[data-slot="retail"]`, each carrying
  `data-slot="headline|cta|media|body"` children.
- `footer[data-section="footer"][data-intent="navigate"][data-layout="contained"][data-module="site-footer"][data-canon]`
- `body[data-template="landing"][data-variant="B"]`

## Unsourced content (placeholder list)

(none). Every literal is captured-verbatim (headings, heroLede, ctas, nav, footer,
promoModal, carouselSlides) or a direction-authorized rewrite already recorded for
A (hero WHERE TO BUY + "See the flavors", "Shop more Dunkin’ products", descriptive
alts). B adds no new copy. The coffee band is a re-composition of captured copy.

Asset gaps (not placeholders): flavour packshots are 220×330 nav thumbs (1× at
DPR 2); recipe photos are 826×430 (≈ 2× at 400 CSS px). Inherited from A.

## Open questions for craft

- Resolved here: the direction says the drip marks the "white→brown seam", but
  DESIGN-B § Layout puts the pink recipe band directly above the coffee band, so
  that seam would be pink→brown. Moving the flavour row below the recipes was
  considered and refused because it inverts PRODUCT.md Principle 3 (flavours first).
  Instead the white seasonal band moves above the coffee band, and flavours move up
  under the hero. This is recorded as a deviation from DESIGN-B.md § Layout and from
  improvement #2's placement, and is counted as a structural delta.
- Resolved here: DESIGN-B § Colors keeps a white text link on the hero orange, while
  direction.md says "orange leaves all text grounds". Direction wins, and the link
  moves onto white.

---

```yaml
_provenance:
  capturedSourceLineage:
    - section: skip-link
      origin: "pages/home.json#links.internal[0] 'Skip To Main Content' (canon skip-link.html)"
    - section: header
      origin: "site-wide system-component (canon header.html ← pages/home.json#landmarks[0] header#header; nav[], brandLabel, ctas[0])"
    - section: flavors
      origin: "canon module flavour-row ← pages/home.json#nav[FLAVORS].children (improvement #4); re-sequenced directly under the hero (PRODUCT.md principle 3)"
    - section: hero
      origin: "canon module hero-packshot-seam ← pages/home.json section.home_header (h1, heroLede, hero-lg.webp, div.bottom_bg orange) + improvement #1; deviation orange-carries-no-text (direction.md § Variant B)"
    - section: recipes
      origin: "canon module recipe-row ← pages/home.json section.carousel-section (3 unique slides) + improvements #3, #6, #8; drip removed per DESIGN-B.json componentStyle.cards"
    - section: seasonal
      origin: "canon module seasonal-band ← pages/home.json#promoModal (relocated in-page, improvement #2); re-sequenced above the coffee seam"
    - section: coffee
      origin: "direction-authorized new (direction.md § Variant B: 'one full-bleed coffee-brown band that merges the Extras loyalty pitch and find-a-store into a single split band') — consolidates pages/home.json section.column-grid (Extras logo, QR, START EARNING TODAY!, pitch) + section.zipcodefinder (title, WHERE TO BUY, sub-line); drip = _brand-extraction.json#motifs.patterns cream-drip-edge"
    - section: footer
      origin: "site-wide system-component (canon footer.html ← pages/home.json#footerColumns + home.html footer)"

  surpriseMoves:
    - move: substrate-promotion (band-scoped — One Cup Rule)
      cliche: "white ground with the brand's deep colour rationed to body ink and a button hover"
      capturedSource: "_brand-extraction.json#palette #3e342f: 51 text uses, usedAs [text, background(hover)], never a ground; componentStyle.buttons.primary.hoverDelta 'background → #3e342f'"
      rationale: "coffee is the product's other half (cream poured onto coffee); promoting the ink to the one deep ground makes the loyalty + retail close feel like the cup, and moves every retail CTA off the 3.12:1 orange ground onto 12.09:1 white-on-coffee (T-orange-contrast)"
      note: "Scoped to one band, not ≥ 50% of the page, by DESIGN-B 'The One Cup Rule' (direction-pinned). The bank's full-page form would wash out the white/orange/pink enamel-band identity."

  antiTemplatePass:
    - pattern: closing CTA bands (loyalty + retail)
      defaultReflex: "two stacked full-width bands, each a centred heading + pill (A's shape; the universal hero-then-bands tail)"
      alternatives:
        - "keep two bands, recolour retail to coffee (refused: a token swap with no structural move; Discipline 10 would call it trivial)"
        - "one coffee band with a single merged headline and two pills (refused: invents a headline the capture doesn't have)"
        - "one full-bleed coffee band split in two, each half keeping its captured head, action and aside, divided by a hairline, entered through the cream-drip seam (picked)"
      picked: "split coffee band"
      rationale: "direction.md § Variant B; keeps both captured headlines verbatim and the captured loyalty → retail order; one deep ground instead of two light ones"
    - pattern: hero composition
      defaultReflex: "centred-stack hero with two-button CTA pair"
      alternatives:
        - "A's split with pill + white 28px link both on orange (refused for B: orange would still carry text)"
        - "move both actions onto white under the lede (refused: empties the orange seam band; the packshot seam loses its anchor)"
        - "canon split; the coffee pill stays on orange (a coffee surface, not orange text) and the text link moves to white under the lede (picked)"
      picked: "canon hero, link moved to white"
      rationale: "_brand-extraction.json#motifs.patterns hero-with-product-packshot preserved; direction.md 'orange leaves all text grounds'"
    - pattern: recipe cards
      defaultReflex: "peek carousel (captured) / rounded 3-up card grid"
      alternatives:
        - "keep the canon cards with per-card drips (refused: DESIGN-B moves the drip to the coffee seam; three drips plus one would dilute the motif)"
        - "vertical recipe ledger (refused: menu-board register keeps the photo cards)"
        - "canon static 3-up of square white cards, no drips (picked)"
      picked: "canon recipe-row minus drips"
      rationale: "captured card anatomy (square, card-lift, whisk disc, serif meta) kept; the drip is relocated, not lost"
    - pattern: flavour row
      defaultReflex: "5-up image-card grid as category nav"
      alternatives:
        - "move the row below the recipes so it sits above the coffee seam (refused: inverts PRODUCT.md principle 3 'Flavours first')"
        - "fold the flavours into the coffee band (refused: pink names on coffee 2.37:1; breaks the One Cup Rule's single message)"
        - "canon bare-packshot row directly under the hero (picked)"
      picked: "canon flavour-row, line-up first"
      rationale: "principle 3 + improvement #4 'near the top'; frees the seasonal band to carry the white→coffee seam"
      reference: { source: websearch, url: "https://drinkpoppi.com/", grounds: "flavour row as a product line-up band (direction.md referencesUsed)" }
    - pattern: seasonal drop band
      defaultReflex: "promo band pinned directly under the hero (A) / load-time modal (captured)"
      alternatives:
        - "keep it under the hero (refused for B: the coffee seam would be pink→brown, and Pumpkin Munchkin® repeats in the adjacent flavour row, A's critique advisory)"
        - "fold the drop into the hero (refused: two products and two messages in one band)"
        - "canon seasonal band on white, moved to sit on the drip seam directly above the coffee band, so the limited-time pill is followed by WHERE TO BUY (picked)"
      picked: "seasonal band as the cream above the cup"
      rationale: "_brand-extraction.json#motifs cream-drip-edge needs a white ground above the coffee; captured promoModal.background #ffffff"
    - pattern: Extras logo + QR on a dark ground
      defaultReflex: "drop the logo onto the coloured ground as a floating mark"
      alternatives:
        - "logo directly on coffee (refused: the captured webp has an opaque white ground; it would read as a pasted rectangle)"
        - "drop the logo (refused: the Extras logo is the programme's mark)"
        - "a square white plate holding logo + QR, the brand's square white surface on a coloured band, the same relationship as a recipe card on pink (picked)"
      picked: "white plate"
      rationale: "captured assets used as-is; square-surface rule (DESIGN-B § Shapes)"

  substrateTransitions:
    default: "Cup White (#ffffff) with the captured band rhythm: hero lower orange, recipe-band pink (captured; _brand-extraction.json#motifs.patterns two-tone-color-band)"
    exceptions:
      - section: coffee
        substrate: "Coffee Ground #3e342f (promoted from ink)"
        purpose: "the cup the cream pours into — one deep band merging loyalty + find-a-store; the variant's amplified trait (One Cup Rule)"
    note: "1 exception; the orange retail band A carried is gone (B has one less orange ground). ≤ 2 cap respected."

  voiceClassification:
    - { section: skip-link, classification: captured-verbatim, copy: "Skip To Main Content", source: "links.internal[0]" }
    - { section: header, classification: captured-verbatim, copy: "COFFEE CREAMERS · FLAVORS · RECIPES · WHERE TO BUY · flavour names + sizes", source: "canon header.html ← brandLabel, nav[], ctas[0]" }
    - { section: header, classification: "direction-authorized chrome", copy: "Menu (hamburger label)", source: "mobile-nav-collapse.md stock pattern" }
    - { section: hero, classification: captured-verbatim, copy: "EXTRA CREAMY. EXTRA SWEET. / The way coffee creamer is meant to be— and always worth the run.", source: "heroHeadline, heroLede" }
    - { section: hero, classification: "direction-authorized rewrite", copy: "WHERE TO BUY (hero pill) · See the flavors", source: "direction.md § Variant A improvement #1 (floor for B)" }
    - { section: seasonal, classification: captured-verbatim, copy: "IT’S BACK! · It’s Pumpkin Season! · Try Dunkin’® Pumpkin MUNCHKIN® Creamer for a limited time only · PUMPKIN MUNCHKIN®", source: "promoModal; nav[FLAVORS].children[2]" }
    - { section: recipes, classification: captured-verbatim, copy: "RECIPES · LATTE MAXIMUS 5 Minutes | Serves 1 · EASY TRES LECHES CAKE 1 Hour | Serves 12-16 · COCONUT CREAM PIE BLENDER 10 Minutes | Serves 1", source: "carouselSlides[1..3]" }
    - { section: recipes, classification: "direction-authorized rewrite", copy: "descriptive photo alts", source: "improvement #6" }
    - { section: flavors, classification: captured-verbatim, copy: "FLAVORS · EXTRA EXTRA 32oz & 48oz · PUMPKIN MUNCHKIN® 32oz · EXTRA EXTRA COLD FOAM CREAMER 14oz", source: "nav[FLAVORS]" }
    - { section: coffee, classification: captured-verbatim, copy: "Upload receipts, earn points, get more Dunkin’ · START EARNING TODAY! · FIND DUNKIN’ CREAMERS AT A STORE NEAR YOU · WHERE TO BUY · Looking for other Dunkin’ products?", source: "column-grid, ctas[1], zipcodefinder" }
    - { section: coffee, classification: "direction-authorized rewrite", copy: "Shop more Dunkin’ products · logo/QR alts", source: "improvements #6, #7" }
    - { section: footer, classification: captured-verbatim, copy: "canon footer.html (columns, CONTACT US, legal verbatim)", source: "footerColumns + home.html footer" }

  signatureElements:
    - { kind: motif, capturedSource: "_brand-extraction.json#motifs.patterns hero-with-product-packshot", mechanism: "canon hero: packshot straddles the white→orange seam", fallback: "static" }
    - { kind: motif, capturedSource: "_brand-extraction.json#motifs.patterns cream-drip-edge (875×66)", mechanism: "one <img> hanging from the white flavour band into the coffee band; centred, max-width 875px (native), never upscaled", fallback: "static" }
    - { kind: motif, capturedSource: "_brand-extraction.json#motifs.patterns two-tone-color-band", mechanism: "flat full-bleed bands; coffee added as the one deep band", fallback: "n/a" }

  surpriseTier_typeScaleYields: []

  compositionDelta_vs_A:
    - "section-presence: A renders loyalty (white) and retail (orange) as two bands → B merges them into ONE full-bleed coffee band (module coffee-band, data-merges='loyalty-band cta-band')"
    - "layout: A stacks a white CTA-first loyalty split over a centred orange retail band → B is a two-column split band on coffee (loyalty half | hairline | store half, top-aligned heads; stacks ≤ 1020)"
    - "section-order: A runs hero → seasonal → flavours → recipes → loyalty → retail; B runs hero → flavours → recipes → seasonal → coffee: line-up first, then the white seasonal drop pours over the drip seam into the coffee band"
    - "(surface, not counted) cream drip: three per-card drips in A → one seam drip in B; hero 'See the flavors' link moves from orange onto white; orange grounds drop from two (hero, retail) to one (hero)"
  compositionDelta_vs_C:
    - "section-presence: B merges loyalty + retail into one coffee band; C keeps them as two bands"
    - "section-presence: C adds the signage marquee row of the three flavour names; B has none"
    - "layout: B's two-column split coffee band and re-sequenced flavour/seasonal bands vs C's full-width left-anchored 56px display-caps band-head strips on A's sequence"
    - "(motion, not counted) B static; C kinetic-display"
```

## Validator self-check (Phase 1)

| # | Rule | Result |
|---|---|---|
| 1 | Lineage per section | 8/8 sections carry an origin |
| 2 | Anti-template pass, ≥ 2 alternatives each | 5 patterns, 3 alternatives each, picked + rationale |
| 3 | Surprise tier declared, not capped (ia-fidelity reimagined) | `medium` (default for B) — one cliché replaced (substrate-promotion) |
| 4 | Substrate cap ≤ 2 | 1 exception (coffee) |
| 5 | Voice classification per section | 8/8; no placeholders |
| 10 | dominantDimension distinct from A (`craft/flat-enamel-sign-bands`) | `ground-family/coffee-ground-promoted` — distinct |
| 10 | compositionDelta vs A ≥ 2 structural | 3 structural (section-presence, layout, section-order) |
| 10 | compositionDelta vs C ≥ 2 structural | 3 structural |

Hands-off: the user-confirmation wait is skipped (no user channel in the autonomous uplift subagent). This brief is the record.
