---
_provenance:
  writtenBy: stardust:uplift
  writtenAt: 2026-10-15T08:40:30Z
  againstInput: https://www.dunkincreamer.com/
  slug: home
  variantSet: [A, B, C]
  twoVariants: false
  readArtifacts:
    - stardust/current/PRODUCT.md
    - stardust/current/brand-review.html
    - stardust/current/_brand-extraction.json
    - stardust/current/pages/home.json
    - stardust/uplift-improvements.md
    - stardust/uplift-questions.md
  referencesResearch:
    tier: websearch (WebFetch only — no search tool, no Refero MCP); 5/5 fetches, 2 retrieved
  referencesUsed:
    - source: websearch
      title: "poppi homepage"
      url: https://drinkpoppi.com/
      grounds: "C register verification — repeating brand-claim marquee band + large display section headings in a contemporary bev/CPG homepage; kinetic-display vocabulary is observed practice in the vertical"
      tag: off-toolbox
    - source: websearch
      title: "Dunkin' (dunkindonuts.com) homepage"
      url: https://www.dunkindonuts.com/en
      grounds: "A's improvement #2 — parent brand runs its seasonal drop as an in-page hero section; all-caps display section head ('SERVING WEB') consistent with C's register"
      tag: off-toolbox
  bCompositionAnchor: "unanchored by retrieval (budget exhausted; no model-memory reference named per reference-research.md § 4)"
---

# Direction — Dunkin'® Creamers home (uplift, three variants)

Brand-faithful Mode A. The palette is pinned to the captured roles: `#c63663` pink, `#ef6a00` orange, `#3e342f` coffee brown, `#ffffff`, with `#efefef` as a utility neutral only. Type is pinned to DunkinSans-ExtraBold, DunkinSans-Medium and DunkinSerif-Bold. No invented colours or fonts, and nothing from the promo modal's off-palette (`#ff9e1b`, `#F02290`).

## Register pick (Phase 3a)

**Picked register: `kinetic-display`** (registerSource: auto-picked, heuristic).

Rationale: the PRODUCT.md Brand Personality ("playful, bold, … loud … shouted all-caps pairs … talks like a menu board rather than a magazine") matches the `signage-led` / `display-typography-signature` row. The surface backs it: a proprietary display face, 78% of display text uppercase, and two-beat caps claims as structural language. The other rows were checked:
- `editorial`: refused by the personality ("rather than a magazine"; editorial long-form is an observed anti-reference).
- `live-systems`: the page has no live data.
- `arrival`: the brand is not civic-formal.
- `kinetic-grid`: the second choice (transactional product line), but the captured page has one card carousel, not a modular catalogue.

Tie-break: kinetic-display's refuses list (soft long fades, serifs in the marquee, editorial body as canvas) conflicts with no captured trait; the serif tagline simply stays static.

Reference check (2.5c): drinkpoppi.com runs a repeating brand-claim marquee and large display section heads, so the register matches observed bev/CPG practice.

Second-choice register (fallback, unused): `kinetic-grid`.

## Candidate picks (Phases 3b, 3c)

- **C → Display-typography amplification** (catalog). This is kinetic-display's natural candidate per `what-if-candidates.md`, and its disqualifier does not fire: Dunkin' Sans is a licensed proprietary face. It was taken over the other kinetic-display candidate, Signature-gesture extension (cream-drip), because the display-caps measurement matches the register's brand fit directly.
- **B → Color-ladder re-weighting, coffee brown `#3e342f`** (catalog). It is a composition/palette-proportion move, not motion, so B and C differ by axis. It addresses surfaced tensions T-orange-contrast and T-color-imbalance. B amplifies a palette trait and C a typography trait, so stop condition (d) does not fire.

## Variant A — Faithful + improvements

Role: risk-averse green-light. "Yes, that's us, with the obvious
fixes."
Composition: same as captured.
Motion: static (no cinematic layer).
Improvements applied:
1. [ia-clutter] The hero gets a WHERE TO BUY pill and a "See the flavors" link in the orange band.
2. [dated-pattern] The auto-open seasonal modal is retired; the Pumpkin Munchkin® drop moves into an in-page band under the hero.
3. [dated-pattern] The infinite-loop peek carousel becomes a static 3-up recipe row with no clones.
4. [missed-opportunity] A flavour line-up row is added, using the three captured packshots.
5. [contrast-or-density] Text on orange grounds is limited to white ExtraBold ≥ 28px; the band CTA becomes a coffee-brown pill.
6. [contrast-or-density] Real h1→h2→h3 outline; recipe photos as `<img>` with descriptive alts.
7. [contrast-or-density] "Click here" becomes "Shop more Dunkin' products".
8. [missed-opportunity] Recipe photos served at ≈2× density in the 3-up row, as WebP/AVIF with srcset.
9. [ia-clutter] Three-step display ladder (76 → 40 → 28px).
10. [ia-clutter] The loyalty band leads with the CTA; the QR code shows only ≥ 768px.

(Note: improvements 2 and 4 add bands; "same as captured" means the captured band order, hierarchy and content set, with those inserts.)

## Variant B — What if we amplified Dunkin' coffee brown?

Role: design-team motivator. The brand's underused capability
foregrounded.
What if: "What if Dunkin' coffee brown #3e342f, today only text and a button hover, became the ground the cream pours onto?"
Captured trait amplified: coffee brown `#3e342f` (palette role text-primary), promoted from text and hover fill to a primary ground
Evidence: `_brand-extraction.json#palette`: `#3e342f` 51 text uses, `usedAs: ["text","background(hover)"]`, never a ground, vs white 6.9M px² / pink 1.22M px² / orange 0.65M px². `componentStyle.buttons.primary.hoverDelta` = "background → #3e342f". T-orange-contrast: white on brown 12.09:1 vs 3.12:1 on orange.
Composition: the flat band stack becomes a "coffee and cream" sequence. White hero (orange display h1 on white, orange lower ground kept) → pink recipe band (static 3-up) → one full-bleed coffee-brown band that merges the Extras loyalty pitch and find-a-store into a single split band: white DunkinSans copy, orange display caps ≥ 28px, white pill with a brown label (12.09:1). The captured cream-drip edge (875×66, native width, centred) marks the white→brown seam once. Orange leaves all text grounds; `#efefef` drops to a utility neutral. Structural changes vs A: two bands merged into one brown band, colour proportions re-weighted, and the drip seam relocated.
Motion: static (no cinematic layer).

## Variant C — What if motion was part of the identity?

Role: visionary pitch. The brand's third dimension — kinetic.
What if: "What if the shouted two-beat caps moved like a menu board flipping to today's order: EXTRA CREAMY. then EXTRA SWEET., beat by beat?"
Cinematic register: kinetic-display (auto-picked from PRODUCT.md
Brand Personality)
Captured trait amplified: DunkinSans-ExtraBold display caps, promoted from a single display-scale use (the h1) to the page's structural voice
Evidence: `_brand-extraction.json#type.headingLevels`: one display-scale use (h1 76.34px) while every other ExtraBold use is 16–28px; `voiceTable.toneMetrics.displayTextUppercasePercent` = 78; `type.declaredButUnloaded` includes "DunkinSans-Display"; PRODUCT.md: "talks like a menu board rather than a magazine".
Composition: identical IA to A; the bet is motion, not layout.
Motion: cinematic, register kinetic-display:
- h1 letter-unmask per beat (`[data-split]`, 120ms beat stagger).
- Section h2s wipe in left to right (`clip-path`, scroll-driven).
- One signage marquee row of the three captured flavour names between hero and recipes (`.marquee__track`, sans only, a single row).
- Recipe meta numerals flip on entry (`[data-flip]` on "5", "1", "10", "12-16").
- Full `prefers-reduced-motion` neutralisation and a no-JS static end state.

## Stop conditions checked

- (a) Extract did not fail.
- (b) Not triggered: 6 palette colours (4 brand roles), 6 sections, and the personality maps to kinetic-display.
- (c) Not triggered: 10 specific improvements.
- (d) Not triggered: B (coffee-brown palette proportion) and C (display typography) amplify different traits.
- (e) Not triggered: the palette is multi-colour and there is a display register. `systemComponents` is empty only because it needs ≥ 3 pages; componentStyle (buttons, nav, cards) and components (carousel, CTA band, cards) are captured.

Next: Phase 4 — `$stardust direct` with "uplift presales redesign — three variants per stardust/direction.md" (not run in this pass).

---

<!-- stardust:provenance
  writtenBy: stardust:direct
  writtenAt: 2026-10-15T08:55:50Z
  againstInput: "uplift presales redesign — three variants per stardust/direction.md"
  readArtifacts:
    - stardust/state.json
    - stardust/direction.md (uplift Phase 3 section above)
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
-->

# Active direction (2026-10-15T08:55:50Z) — stardust:direct resolution

## Phrase

> uplift presales redesign — three variants per stardust/direction.md

## Restatement

Brand-faithful refresh of the Dunkin'® Creamers home in three role-differentiated variants. Register `brand` is held. Palette and type are pinned to the captured surface (five colour roles, three Dunkin' families). Expressive and tone axes are held (loud, playful). A fixes the ten listed weaknesses. B moves colour proportion: coffee brown becomes the one deep ground. C moves motion: display caps become the structural voice in the kinetic-display register. Section padding stays inside the multi-section floor (40–64px). IA priorities (WHERE TO BUY in the first viewport, product hero, retail band, loyalty band) are preserved in every variant.

## Movements

- **register** — `brand` (inherited from `current/PRODUCT.md`)
- **expressive axis** — unchanged (committed/loud); C amplifies display type via motion, not size past 96px
- **tone** — unchanged (playful-bright)
- **distinctiveness** — `familiar` → `distinctive` for B and C only (role contract); A stays familiar
- **density** — `balanced (default — uplift runs without stopping; the multi-section floor fired: 6 captured sections > 5)` → A/B 64 / 48 / 32px; C `packed` per-variant 48 / 36 / 24px (inside the floor)
- **audience** — shopper first, loyalty member second (inherited; never inverted)
- **ia-fidelity** — `reimagined` (auto-pinned: the uplift direction frames B and C as "what if…" positions)
- **constraints** — a11y raise to native WCAG 2.2 AA (orange large-text-only, real heading outline, descriptive alts and links); no load-time overlays

Named assumptions (uplift runs every phase without stopping, so no clarifying question was asked):
1. `density: balanced (default)` — brand-register default; commercial-conversion tightening (48–56px) applied only to C.
2. `ia-fidelity: reimagined` — auto-pinned from the "what if" framing of variants B and C.
3. Root `DESIGN.md` / `DESIGN.json` are written as the **shared base** (tokens = variant A, no motion register) alongside the per-variant files. The caller asked for them; per-variant files stay authoritative for prototype.

## Gaps and questions

None asked. Signal `signal-strong` (6 palette colours, 4 brand roles after excluding the parent-theme icon grey; 3 named families), so Mode A was active by default and no rebrand trigger fired.

## Anchor references

- drinkpoppi.com (websearch, via uplift) — decade `2025-now`; C register check (brand-claim marquee + display section heads in bev/CPG).
- dunkindonuts.com (websearch, via uplift) — decade `2025-now`; seasonal drop as an in-page section (improvement #2).

## Anti-references

- Premium-barista / minimalist-Scandinavian / wellness-pastel (observed absences).
- Editorial-register vocabulary on a menu-board brand.
- Generic-2026-SaaS silhouette (secondary actions are text links; header stays in flow, never sticky).
- Pop-up-on-load interstitials (the captured seasonal modal is retired).
- Off-palette promo colours `#ff9e1b`, `#F02290` and the unloaded faces DunkinSans-Display / Book.

## Divergence inputs

- **mode** — brand-faithful (Mode A). Brand-faithful mode active: palette and type are pinned to the captured brand surface. Pass `--rebrand` to override.
- **seed** — `Dunkin’® Creamers|2026-10-15` MD5 `882662eb…` → rolled `1990s × Embossed leather × Auction catalogue × stark-white`
- **picked_by / overrides** —
  ```
  decade           reasoned   → 2025-now     (researched anchors; rolled 1990s overridden)
  craft            reasoned   → Enamel sign  (flat full-bleed bands, no texture; rolled Embossed leather would invent texture)
  register         reasoned   → Menu board   (PRODUCT.md personality; rolled Auction catalogue is editorial-adjacent, refused)
  ground-family    ✓ rolled   → stark-white  (agrees with captured #ffffff; Mode C override not needed)
  font deck        inherited  → brand-inherited (DunkinSans-ExtraBold / DunkinSans-Medium / DunkinSerif-Bold)
  palette          inherited  → captured 5-role set (#c63663, #ef6a00, #3e342f, #ffffff, #efefef)
  ```
- **palette removals** — `#6d6d6d` (parent-theme icon fill, not brand) dropped; icons take coffee. Promo/sibling colours never admitted.
- **role names** — Go Pink, Menu-Board Orange, Coffee (B: Coffee Ground), Cup White, Saucer Grey (toolkit § 4).
- **dominant dimension** — A craft (flat enamel-sign bands), B ground-family (coffee ground), C register (menu-board signage in motion).
- **brand-faithful inversions** — pure-white retention; hex format retention; all-uppercase headings retention (50% of headings, 78% of display text); saturated colour retention (orange S 100%).
- **brand-adjacent refinements (Mode A+)** — none.
- **anti-toolbox audit** — A/B: 1 hit (uppercase heavy display sans, a near-hit: captured proprietary face, not condensed). C: 2 hits (+ signage marquee: the kinetic-display signature move, carrying only the three captured SKU names, one row, reduced-motion safe). Checked clear: sticky nav, Generic-SaaS silhouette, stat bar, numbered eyebrows, hero text on photo, hard shadows, cream/dark-editorial palette families, editorial vocabulary, triplet cadence. Self-audit: the marquee was moved from off-toolbox to justified hit.

## Variant resolutions (Phase 2.6, reimagined → A + B + C)

| | A — faithful + improvements | B — coffee ground amplified | C — kinetic display caps |
|---|---|---|---|
| Palette roles | captured; orange = display caps ≥ 28px + hero, seasonal and retail grounds; coffee pill on orange | coffee promoted to the one band ground; orange = hero ground + display caps only; white pill / coffee label on coffee | as A |
| Type scale | 76 → 40 → 28px (ratios 1.9, 1.43) | as A | 96 → 56 → 28px (1.71, 2.0); band-head strips at 56px |
| Section padding (d / t / m) | 64 / 48 / 32px | 64 / 48 / 32px | 48 / 36 / 24px |
| Motion | static (300ms colour transitions only) | static | `extensions.motion.register: kinetic-display` (DESIGN-C.json only) |
| Surprise budget | low | medium | high |

**Differentiation contract (≥ 2 structural changes per pair):**
- A vs B — (1) section presence: loyalty + retail bands merge into one coffee band; (2) layout: that band becomes a two-column split (loyalty half first, find-a-store half second).
- A vs C — (1) section presence: one signage marquee row (three captured flavour names), per the uplift C definition; (2) layout: band-head strategy, where A's centred 40px h2 becomes a full-width, left-anchored 56px display-caps strip that opens each major band.
- B vs C — (1) B merges two bands, C keeps them; (2) C has the marquee, B does not; (3) split coffee band vs band-head strips.

**Direct resolution note (named).** The uplift C definition reads "identical IA to A; the bet is motion, not layout", which gives A vs C only one structural delta (the marquee row). That is below direct's ≥ 2 contract. Direct resolved it inside C's own captured trait rather than refusing: the second delta is a typographic layout change, the band-head strips. It follows directly from "display caps promoted to the page's structural voice". Section sequence, section presence (apart from the marquee), IA priorities and the hero layout are unchanged from A. This is the weakest pair; prototype's Discipline 10 should verify it on the rendered shape briefs.

**Improvements floor.** A applies #1–#10 exactly. B and C apply all ten. B goes further on T-orange-contrast: its seasonal band sits on white, not orange, and only the hero stays orange.

## IA-priority preservation audit (shared by every variant)

| signal | preserveAs | verbs | mutability |
|---|---|---|---|
| commercial-conversion (WHERE TO BUY header pill above the fold, ×3) | first-viewport | WHERE TO BUY | movable |
| product-first-hero (h1 + packshot on the white→orange seam) | first-viewport | — | movable |
| location-finder (retail band) | present-before-footer | WHERE TO BUY | movable |
| loyalty-funnel (Extras) | present-below-recipes | START EARNING TODAY! | movable |

Verb changes are only those the improvements declare: "Click here" becomes "Shop more Dunkin' products" (#7), and the hero gains WHERE TO BUY plus "See the flavors" (#1). Every variant passes. B keeps the captured loyalty → retail order inside its merged band.

Signature preservation (§ 8b): no captured hero medium or signature motion. Motifs carried in all variants: the hero packshot straddling the seam, the cream-drip edge (≥ 1 per page, ≤ native width), and flat colour bands.

## Validator results

`node stardust/.work/direct/validate.mjs` → **44/44 checks passed**. It covers Mode A palette and type pinning, the density floor, motion placement, IA priority, anti-toolbox justification, role naming, impeccable hard rules, editorial vocabulary, differentiation per pair, C-cliff, 11 recomputed contrast pairs, and type ratios. No refusals.

## Command sequence (proposed)

1. `$stardust direct` (this pass): PRODUCT.md, DESIGN.md/.json (shared base), DESIGN-A/B/C.md/.json, `stardust/prototypes/home-improvements.md`.
2. `$stardust prototype home`. A renders first and freezes the canon; B and C render after, in isolated copies for parallel work. Each runs `$impeccable shape`, then `craft`, then the critique / audit / adapt gates. C also gets Phase 2.4 motion and Pass 6 motion validation, triggered by `DESIGN-C.json#extensions.motion.register`. Never pass `--cinematic`.
3. `$impeccable polish` per variant before approval.

## User confirmation

> Not requested. Uplift runs every phase without stopping; the plan is recorded here instead of waiting for approval.

## Pages in scope

- `home` (the only `extracted` page; 16 sitemap URLs known, 1 captured)
