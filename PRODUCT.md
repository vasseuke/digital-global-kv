<!-- stardust:provenance
  writtenBy: stardust:direct
  writtenAt: 2026-10-15T08:53:23Z
  againstInput: "uplift presales redesign — three variants per stardust/direction.md"
  againstDirection: stardust/direction.md
  readArtifacts:
    - stardust/current/PRODUCT.md
    - stardust/current/_brand-extraction.json
    - stardust/current/pages/home.json
    - stardust/current/brand-review.html
    - stardust/uplift-improvements.md
    - stardust/uplift-questions.md
    - stardust/direction.md
  synthesizedInputs: []
  stardustVersion: 0.29.1
  mode: target (Mode A, brand-faithful; shared by variants A, B and C)
-->
# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

<!-- _provenance: inferred — basis: captured home copy, nav, CTA weighting (one page captured) -->

US grocery shoppers who already drink Dunkin' coffee, or like the brand, and make coffee at home. They come to see which flavours exist, find a store that stocks them, and pick up a recipe. The second audience is Dunkin' loyalty members, who reach the "Dunkin' At Home Extras" receipt-upload programme from a band below the recipes. The tone they expect is the Dunkin' counter: bright, quick, playful.

## Product Purpose

Get a Dunkin'® creamer into the shopper's cart at a retailer: show the flavour line-up, send the shopper to the retail locator, and give reasons to buy (recipes, seasonal drops, Extras points). The scope is the brand site for the at-home creamer line (made and sold by Danone North America under licence). It does no e-commerce; success is a hand-off to the where-to-buy locator or to dunkinextras.com.

## Positioning

The line sells the Dunkin' coffee-shop order in a bottle: "EXTRA CREAMY. EXTRA SWEET." is the "Extra Extra" order (extra cream, extra sugar), and "always worth the run" nods to "America Runs on Dunkin'". No neighbouring creamer brand can truthfully claim the Dunkin' name, the order vocabulary or the shop heritage.

## Capabilities and Constraints

- **No first-party commerce.** Retail hand-off only, via the where-to-buy page (third-party mikmak / swaven locator widgets).
- **Product line as captured:** Extra Extra (32oz & 48oz), Pumpkin Munchkin® (32oz, seasonal), Extra Extra Cold Foam Creamer (14oz).
- **Seasonal drops** ship in the page, never as a load-time modal or interstitial (uplift improvement #2).
- **Licensed brand assets:** DunkinSans-ExtraBold, DunkinSans-Medium and DunkinSerif-Bold are private fonts (verify licensing before redeploying); the wordmark exists only as a 221×44 raster — a vector wordmark set is still needed (T-logo-variants).
- **Image quality limits:** recipe photos are 826×430 renditions and packshots top out at 900px; anything larger than the captured density needs masters from the brand team.
- **Legal and naming:** keep every ® and ™ mark as captured; legal pages live on danonenorthamerica.com.
- **Scope of this direction:** the home page only (single-page capture; 16 URLs known from the sitemap, 1 captured).

## Brand Commitments

- **Register:** `brand` — consumer marketing site for a packaged-goods line.
- **Brand personality:** playful, bold, sweet-toothed and loud — diner-bright Dunkin' pink and orange, shouted all-caps two-beat claims, and a wink at the coffee-shop order. Traits: `display-typography-signature` (a proprietary heavy display face; 78% of display text uppercase), `signage-led` (it talks like a counter menu board rather than a magazine: short, exclamatory, product-first), `playful-bright`.
- **Voice:** short two-beat caps claims, em-dash asides, exclamation CTAs ("Start earning today!"), friendly serif metadata ("5 Minutes · Serves 1"), almost no prose. The IA verbs WHERE TO BUY, START EARNING TODAY! and CONTACT US are reused verbatim.
- **Identity assets:** the Dunkin' wordmark lockup with the pink rule and "COFFEE CREAMERS" label, the DNKN monogram, the Dunkin' At Home Extras logo, the cream-drip edge, the hero packshot straddling a colour seam, and the three Dunkin' typefaces.
- **Anti-references:**
  - Premium-barista, minimalist-Scandinavian and wellness-pastel looks: muted tones, thin type, editorial long-form (observed absences).
  - Editorial-register vocabulary (journal, atelier, the studio, dispatches): this brand is a menu board, not a magazine.
  - The Generic-2026-SaaS silhouette: oversized hero + solid/outlined button pair + sticky nav + serial footer. Secondary actions are text links, and the header stays in flow as captured.
  - Pop-up-on-load interstitials, including the brand's own seasonal modal.
  - Off-palette promo colours (`#ff9e1b`, `#F02290`) and unloaded faces (DunkinSans-Display / Book).

## Evidence on Hand

- `stardust/current/pages/home.json` — headings, sections, CTAs, links, media, promo modal content, carousel slides; `home.html` settled DOM.
- `stardust/current/assets/screenshots/home.png`, `home-first-load.png` (modal + consent state).
- `stardust/current/assets/media/` — hero packshot (`hero-lg`, 900×786; `hero-sm` for ≤ 767px), three recipe photos (826×430), promo packshot (660×778), three mega-menu product thumbs (220×330), Extras logo, QR code, cream-drip edge (875×66).
- `stardust/current/assets/` — `logo.png` (DNKN 180×180), `logo-wordmark.webp` (221×44), `favicon.png` (192×192), `fonts/` (three Dunkin' woff files).
- Copy on hand: the h1, the tagline, three recipe titles with time · serves meta, the Extras line and CTA, the retail band title and CTA, the seasonal promo copy ("IT'S BACK!", "It's Pumpkin Season!", "Try Dunkin'® Pumpkin MUNCHKIN® Creamer for a limited time only"), nav and footer labels, legal lines.
- **Absent — must not be fabricated:** testimonials, reviews or ratings; nutrition and ingredients; prices; retailer names; press quotes; stats or claims beyond the captured copy; recipe steps (recipe pages not captured). Gaps render as `[data-placeholder]`.

## Product Principles

1. **End every band in "find it".** WHERE TO BUY stays in the header, gains a place in the hero, and closes the page; the retail hand-off is the conversion (IA priority: commercial conversion).
2. **Speak the Dunkin' order.** Product language comes from the coffee-shop counter (Extra Extra, Munchkin®, worth the run); never invent new slogans (voice axis held).
3. **Show the line-up, then the reasons.** Flavours first, recipes and seasonal drops as reasons to buy, loyalty as the downstream funnel. No variant inverts that order (IA priority).
4. **Make drops events in the page, not interruptions.** Limited-time flavours get their own band, not a modal (distinctiveness without interruption).
5. **Shout only where it can be read.** Loudness stays (colour bands, caps), but every text-on-ground pair clears WCAG AA for its size (expressive axis held, accessibility raised).

## Accessibility & Inclusion

- Target WCAG 2.2 AA natively. The AudioEye overlay is a remediation layer, not the standard.
- Orange (`#ef6a00`) carries text only as DunkinSans-ExtraBold ≥ 28px (3.12:1 on white, 3.88:1 on coffee). No pink on orange (1.64:1) and no pink on coffee (2.37:1).
- A real outline: one h1, an h2 per band, an h3 per card; the serif tagline becomes a lede paragraph.
- Descriptive alt text on every content image, recipe photos as `<img>` (not CSS backgrounds), and descriptive link labels ("Shop more Dunkin' products", not "Click here").
- Motion (variant C only) is fully neutralised under `prefers-reduced-motion: reduce`, and the page renders its static end state without JavaScript.
- No load-time overlays that trap focus over the first viewport.
