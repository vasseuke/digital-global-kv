---
_provenance:
  writtenBy: stardust:uplift
  writtenAt: 2026-10-15T08:39:20Z
  againstInput: https://www.dunkincreamer.com/
  readArtifacts:
    - stardust/current/_brand-extraction.json
    - stardust/current/pages/home.json
    - stardust/current/brand-review.html
    - stardust/current/PRODUCT.md
    - stardust/current/assets/screenshots/home.png
  referencesResearch:
    tier: websearch (WebFetch only; 5/5 fetch budget used, 2 retrieved)
  referencesUsed:
    - source: websearch
      title: "poppi homepage"
      url: https://drinkpoppi.com/
      grounds: "C register check — a contemporary bev/CPG brand uses a repeating brand-claim marquee band ('make it poppi · the future of soda is now · soda's back, but better …') and large display headings as section anchors, which is kinetic-display vocabulary in this vertical"
      tag: off-toolbox
  bAnchor: "unanchored — no retrieved reference for a deep-brown-ground composition within the budget; per reference-research.md § 4 no model-memory site is named. B's bet rests on captured evidence."
---

# "What if…" candidates — https://www.dunkincreamer.com/

All eight catalog candidates were walked. No derived candidate was admitted. One was drafted: "Seasonal drop as page event", with evidence from T-seasonal-modal, `promoModal` and PRODUCT.md principle 4. It was refused because its move (folding the modal into the page) is already improvement #2, which variant A applies, so it could not differentiate B or C from A.

## Picked

### Variant C · Display-typography amplification
Source: catalog
What if: "What if DunkinSans-ExtraBold's shouted two-beat caps, used at display scale only in the h1 today, became the page's structural voice, read out like a menu board?"
Cinematic register: kinetic-display
Evidence: `_brand-extraction.json#type.headingLevels` has a single display-scale use (h1 76.34px); every other DunkinSans-ExtraBold use is 16–28px (`type.headingFamily.sizes`). `voiceTable.toneMetrics.displayTextUppercasePercent` = 78. `type.declaredButUnloaded` names "DunkinSans-Display" (popup.min.css), so the brand wanted a display cut and never shipped it. PRODUCT.md Brand Personality: "talks like a menu board rather than a magazine". T-scale (one 2.44× jump, everything else flat).
Disqualification test: does not fire. Dunkin' Sans is the licensed proprietary brand face, not a generic family. Its lack of a weight axis (one cut per family) limits weight play, not scope.
Motion bet: the h1 unmasks beat by beat ("EXTRA CREAMY." then "EXTRA SWEET.", letter-staggered); section h2s wipe in left to right; one menu-board marquee row carries the three captured flavour names between bands; the recipe meta numerals ("5 Minutes · Serves 1", "1 Hour · Serves 12-16") flip like a board on entry. The serif tagline stays still, since the register refuses serifs in the marquee band.

### Variant B · Color-ladder re-weighting (coffee brown)
Source: catalog
What if: "What if Dunkin' coffee brown #3e342f, today only text and a button hover, became the ground the cream pours onto?"
Captured trait amplified: coffee brown `#3e342f` (palette role `text-primary`)
Evidence: `_brand-extraction.json#palette` gives `#3e342f` 51 text uses and `usedAs: ["text", "background(hover)"]`. It is never a ground, while white covers 6,918,796 px², pink 1,223,520 px² and orange 654,998 px² (≪ 10% of the dominant background). `componentStyle.buttons.primary.hoverDelta` = "background → #3e342f", so the brand already uses brown as a fill. This addresses T-orange-contrast (white on brown 12.09:1 vs 3.12:1 on orange; orange display caps on brown 3.88:1, ≥ 28px only) and T-color-imbalance (`#efefef` drops to a utility neutral).
Disqualification test: does not fire. The palette is not monochrome + neutrals: pink, orange and brown are all captured brand roles.
Composition bet: the white→orange→pink→white→orange flat band stack becomes a "coffee and cream" sequence. White hero → pink recipe band → one deep-brown band that merges the Extras loyalty pitch and find-a-store into a single split band (white type, orange display caps ≥ 28px, white pill with brown label). The captured cream-drip edge (875×66, used at native width) appears once, at the seam where the white band drips into the brown one. Orange leaves text grounds and stays on the hero ground and in display caps.

## Disqualified

- **Photography re-foregrounding**: disqualified. The recipe photos are 826×430 AEM thumbnail renditions that already look soft at 715 CSS px (T-photo-resolution, ≈1.15× at DPR 2), and the packshots top out at 900px. Editorial scale would expose that. Its natural register (`editorial`) also contradicts the captured personality ("menu board rather than a magazine"; editorial long-form is an observed anti-reference).
- **Live-data promotion**: disqualified. The captured page has no live data: no stock levels, store counts or timestamps (`pages/home.json` sections are hero / recipe carousel / loyalty / CTA band / footer).
- **Voice-register pivot**: disqualified. The voice samples are effectively uniform. Home `<main>` holds about 60 unique words, and the only off-dominant tone is one serif aside (the tagline, "… always worth the run."). Pivoting would mean writing new copy in that tone, which the no-fabricated-content rule forbids.
- **Audience-routing reframe**: disqualified. There is no multi-audience compression: the above-fold region has one CTA (WHERE TO BUY) and two nav labels, well short of the > 4 distinct verbs trigger. The shopper is the single primary audience and loyalty is a downstream band.

## Considered but not picked

- **Signature-gesture extension (cream-drip edge)**: real trait. `cream-border-bottom-recipe.png` 875×66 appears once, under the active recipe card, with a matching drip in the promo modal. Its natural register is kinetic-display/arrival. C did not take it because display typography is the stronger kinetic-display trigger: the register's brand fit names "display-typography-signature" and "display caps as structural language", which match the 78%-uppercase measurement directly. B did not take it because the only asset is a single 875px raster. Extending it to 1440–1920px band seams means upscaling 1.6–2.2× or redrawing (invention risk). B uses it once, at native size, as an accent.
- **Motif vocabulary swap (packshot straddling a band seam)**: the dominant primitive is the flat full-bleed colour band (6 bands); the alternate, a product overlapping the white→orange seam, appears once (hero). Its natural register is kinetic-grid. Not picked: a single-instance trigger, and the only other product imagery is three 220×330 nav thumbs, too small to straddle seams at layout scale. It also wouldn't touch any surfaced tension, whereas the colour ladder addresses T-orange-contrast.
- **Color-ladder re-weighting**: picked for B (above).
- **Display-typography amplification**: picked for C (above).
