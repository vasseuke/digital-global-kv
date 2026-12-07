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
    - stardust/current/assets/screenshots/home-first-load.png
  auditConsumed: none (no stardust/audit/*/audit.json for this origin)
  referencesResearch:
    tier: websearch (WebFetch only — no search tool, no Refero MCP)
    budget: 5 fetches used of 5 (coffeemate.com → 301 → goodnes.com 403; olipop.com proxy-refused; 2 retrieved)
  referencesUsed:
    - source: websearch
      title: "Dunkin' (dunkindonuts.com) homepage"
      url: https://www.dunkindonuts.com/en
      grounds: "Item 2 counter-example — the parent brand ships its seasonal drop ('Spidey D … I'm baaaaack!') as an in-page hero section, not a load-time modal"
      tag: off-toolbox
    - source: websearch
      title: "poppi homepage"
      url: https://drinkpoppi.com/
      grounds: "Item 4 counter-example — a contemporary bev/CPG homepage leads with an individual-flavor row (Sour Apple, Shirley Temple, Orange Cream …) near the top of the page"
      tag: off-toolbox
  ungrounded:
    - "Item 3 [dated-pattern] (infinite-loop peek carousel): no retrieved counter-example within budget — claim rests on captured evidence only"
---

# Improvements — https://www.dunkincreamer.com/

1. **[ia-clutter]** The hero has no call to action and spends 250px on an empty orange band — `pages/home.json#ctas` lists zero CTAs inside `section.home_header` (1440×660); the only above-fold CTA is the header pill. `div.bottom_bg` is a 250px solid `#ef6a00` band holding nothing but the lower half of the packshot (`home.png`) · decorative hero ground with no next step · fix: put the primary WHERE TO BUY pill and a secondary "See the flavors" link into the orange band under the h1 column, so the hero ends in an action.

2. **[dated-pattern]** The seasonal drop opens as a modal on every load — T-seasonal-modal; `home-first-load.png` shows the "It's Pumpkin Season!" modal plus the consent bar covering the whole first viewport. The modal brings its own off-palette colours (`#ff9e1b`, `#F02290` in popup.min.css) and fonts it declares but never loads (DunkinSans-Display/Book, which fall back to Arial) · pop-up-on-load interstitial; the parent brand's own homepage (dunkindonuts.com) runs its limited-time drop as an in-page hero section · fix: stop the auto-open and move "IT'S BACK! · It's Pumpkin Season! · Try Dunkin'® Pumpkin MUNCHKIN® Creamer for a limited time only" plus the captured 660×778 packshot into an in-page seasonal band right under the hero, using only captured palette roles (`#ef6a00` ground, `#c63663` tag) and loaded Dunkin' faces.

3. **[dated-pattern]** An infinite-loop peek carousel hides two of the three recipes — tiny-slider writes the 3 recipes 5× into the DOM (`landmarks[main].innerText` repeats "LATTE MAXIMUS 5 Minutes Serves 1" five times; 15 slides for 3 items). `home.png` shows one centred 715px card flanked by cropped neighbours ("…PIE BLENDER", "EASY TRE…") and three dots · peek-carousel that puts content behind dot navigation · fix: a static 3-up recipe row with one real `<a>` card per recipe (photo, title, "5 Minutes · Serves 1" meta) and no clones.

4. **[missed-opportunity]** The flavour line-up is missing from the home page body — the three products (Extra Extra 32oz & 48oz, Pumpkin Munchkin® 32oz, Extra Extra Cold Foam Creamer 14oz) appear only in the FLAVORS mega-menu (`pages/home.json#media.images` nav thumbs 220×330, rendered 0×0 on the settled page) · a product brand with no product section; contemporary bev/CPG homepages (drinkpoppi.com) put the individual-flavor row near the top · fix: add a flavour row after the hero/seasonal band that uses the three captured packshots with their nav names and size labels, each linking to its product page. Render them at ≤ 220 CSS px and flag that higher-res masters are needed.

5. **[contrast-or-density]** Orange carries text and a CTA it can't support — T-orange-contrast: white on `#ef6a00` measures 3.12:1. The zip-band sub-line is 24px DunkinSans-Medium, right at the large-text threshold, and the pink pill on the orange band measures 1.64:1 against its ground, so the band's only CTA blends into it (`home.png`, find-a-store band) · bright brand colour used as a text ground · fix: on orange grounds allow only white DunkinSans-ExtraBold at ≥ 28px. Give the band CTA the captured hover fill as its resting state: a coffee-brown `#3e342f` pill (3.88:1 against orange, 12.09:1 for the white label). Move the sub-line onto white.

6. **[contrast-or-density]** The page has no real heading outline, and its alt text is filenames — T-heading-semantics: there are only 2 semantic headings (h1, h3; no h2). Recipe titles, `.zipcodetitle` and the Extras line are divs/p. Recipe photos are CSS backgrounds with no alt (`media.cssBackgrounds`), and image alts are "Dunkin_4741_AHE", "DAHE_Danone_QR", "hero image" and "Nav image" · display text that is styled to look like headings but isn't marked up as headings · fix: h1 → one h2 per band (recipes, Extras, find a store) → h3 per recipe card. Demote the tagline from h3 to a lede `<p>`. Render recipe photos as `<img>` with descriptive alts, and give the Extras logo and QR code alts that say what they are.

7. **[contrast-or-density]** "Click here" link — T-link-content-free: "Looking for other Dunkin' products? Click here" → dunkindonuts.com · content-free link label · fix: make the link text "Shop more Dunkin' products" (the destination's own name, as the footer "More Dunkin' Products" link already does).

8. **[missed-opportunity]** Good recipe photography is served soft and heavy — T-photo-resolution: the recipe photos are 826×430 PNG AEM thumbnail renditions (450–610 KB each, ≈1.6 MB total) drawn at 715×412 CSS px. That is ≈1.15× density at DPR 2 (visibly soft), with no srcset · oversized single-card crop of an undersized rendition · fix: in the 3-up row from item 3 each card renders at ≈ 400 CSS px, which lifts the same 826px source to ≈ 2.05× density. Serve them as WebP/AVIF `<img srcset>` and request masters for anything larger.

9. **[ia-clutter]** The ad-hoc type scale flattens the hierarchy below the h1 — T-scale: 31.23 / 28 / 24 / 22 / 18px all sit within 1.4× of each other, so recipe titles (28px), the Extras pitch (28px ExtraBold) and the hero tagline (31.23px) all read at one level, after a single 2.44× jump from the h1 · no modular scale · fix: a three-step display ladder (76 → 40 → 28px) with 40px section h2s, and body at 16/18px.

10. **[ia-clutter]** The loyalty band leads with a raster logo and a QR code, and pushes the CTA to the last column — `section.column-grid` (480px tall) is laid out as Extras logo 453×300 → QR code 231×277 → "START EARNING TODAY!" + "Upload receipts, earn points, get more Dunkin'" in column 3 (`home.png`). On a phone, a scan-to-join QR code is shown on the very device that would have to scan it · logo-first three-column split · fix: put the CTA and its one-line pitch first, keep the logo as the band's mark, and show the QR code only ≥ 768px as a secondary affordance.
