<!-- stardust:provenance
  writtenBy: stardust:extract
  writtenAt: 2026-10-15T08:29:00Z
  readArtifacts:
    - https://www.dunkincreamer.com/
    - stardust/current/pages/home.json
    - stardust/current/_brand-extraction.json
    - stardust/current/_crawl-log.json
  synthesizedInputs: []
  stardustVersion: 0.29.1
  mode: descriptive (current state, not target)
-->
# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

_provenance: inferred. Basis: the homepage copy, navigation and CTAs (one page captured)._

US grocery shoppers who already drink Dunkin' coffee, or like the brand, and make coffee at home. They want to know which flavours exist, where they can buy them, and what to make with them. A second audience is existing Dunkin' loyalty members: the "Dunkin' At Home Extras" receipt-upload programme sits in the middle of the homepage.

## Product Purpose

dunkincreamer.com is the brand site for Dunkin'® at-home coffee creamers. The line is made and sold by Danone North America under licence (footer: "© 2024 Danone North America"; "© 2024. DD IP Holder LLC (as to Dunkin', Dunkin' Donuts and all other …)"). The site does no e-commerce. Its jobs are to:

- show off the flavour line-up: Extra Extra (32oz & 48oz), Pumpkin Munchkin® (32oz, seasonal), and Extra Extra Cold Foam Creamer (14oz);
- send shoppers to retail through "WHERE TO BUY", the most repeated CTA (3× on home);
- drive use with recipes (Latte Maximus, Easy Tres Leches Cake, Coconut Cream Pie Blender);
- grow sign-ups to the loyalty programme ("Start earning today!" → dunkinextras.com).

Success, as far as the site's structure shows it, is a hand-off to a retailer locator or to the loyalty site.

## Positioning

The line borrows its claim from the Dunkin' coffee-shop order: "EXTRA CREAMY. EXTRA SWEET." refers to the "Extra Extra" (extra cream, extra sugar) order. The tagline "The way coffee creamer is meant to be— and always worth the run." nods to "America Runs on Dunkin'". No neighbouring creamer brand can truthfully copy that, because it depends on the Dunkin' name, order vocabulary and shop heritage.

## Capabilities and Constraints

- **Platform:** WordPress with a custom `dunkin` theme on a Twenty Twenty parent. The markup and CSS were ported from an AEM clientlib (`clientlib-base.min.css`, `cq5dam.thumbnail.857.430.png` rendition URLs).
- **Navigation:** three items: FLAVORS (a mega-menu of product thumbnails), RECIPES, and WHERE TO BUY (a pill CTA). The footer adds FAQs, Pressroom, About Dunkin', More Dunkin' Products (→ dunkindonuts.com) and Contact Us.
- **Retail locator:** the "Where to buy" page loads third-party where-to-buy widgets (`wtb-tag.mikmak.ai`, `widgets.swaven.com` are among the script hosts). There is no first-party commerce.
- **Seasonal promotion:** a modal opens on load ("It's Pumpkin Season! Try Dunkin'® Pumpkin MUNCHKIN® Creamer for a limited time only", tag "IT'S BACK!"). Campaign content is pushed through an interruptive overlay, not through the page.
- **Third-party layers:** TrustCommander consent bar, AudioEye accessibility overlay (its own launcher, icon fonts and Schibsted Grotesk font), GTM, Meta, TikTok and Bing pixels, DoubleClick.
- **Legal and naming:** heavy ® and ™ marks in product names (Dunkin'®, MUNCHKIN®, Extra Extra®). Legal pages live on danonenorthamerica.com.
- **Scope of this capture:** home only (`--single`). The sitemap lists 16 URLs: 3 product pages, a recipe hub with 6 recipes, FAQs, Pressroom, About, Contact and Where to Buy. None of them were captured.

## Brand Commitments

- **Register:** `brand`. This is a consumer marketing site with a product hero, retail CTA and promotion, no auth and no tool UI.
- **Brand personality (observed):** **Playful, bold, sweet-toothed and loud: diner-bright Dunkin' pink and orange, shouted all-caps pairs, and a wink at the coffee-shop order ("Extra Extra", "worth the run").** It is a brand that talks like a menu board rather than a magazine: short, exclamatory and product-first.
- **Voice markers:** short two-beat all-caps claims ("EXTRA CREAMY. EXTRA SWEET."), em-dash asides, exclamation CTAs ("Start earning today!"), recipe metadata in a friendly serif ("5 Minutes · Serves 1"), and very little prose (home `<main>` holds about 60 unique words once the carousel's cloned slides are removed).
- **Identity assets in use:** the Dunkin' wordmark (raster webp; in the header it is paired with a "COFFEE CREAMERS" label after a pink rule), the "DNKN" monogram app icon, the Dunkin' At Home Extras logo, and the licensed Dunkin' typefaces (DunkinSans-ExtraBold, DunkinSans-Medium, DunkinSerif-Bold; private brand fonts).
- **Anti-references (observed):** nothing on the site reads as premium-barista, minimalist-Scandinavian or wellness-pastel. The site never uses muted tones, thin type or editorial long-form. These are inferred from the absence of these traits, not stated by the brand.

## Evidence on Hand

- `stardust/current/pages/home.json`: full home capture (headings, sections, CTAs, links, media with `resolves`, per-section style, promo modal content, carousel slides).
- `stardust/current/pages/home.html`: settled rendered DOM (modal and consent dismissed).
- `stardust/current/assets/screenshots/home.png`: full-page screenshot. `home-first-load.png` shows the modal and consent bar state.
- `stardust/current/assets/logo.png` (DNKN apple-touch-icon 180×180), `logo-wordmark.webp` (header wordmark 221×44), `favicon.png` (192×192).
- `stardust/current/assets/fonts/`: DunkinSans-ExtraBold.woff, DunkinSans-Medium.woff, DunkinSerif-Bold.woff (private; verify licensing before redeploying).
- `stardust/current/assets/media/`: hero packshot (`hero-lg`), 3 recipe photos (826×430 PNG renditions), Extras logo, QR code, promo packshot, mega-menu product thumbs.
- `stardust/current/_brand-extraction.json`, `_computed-styles.json`, `_crawl-log.json`.
- **Absent, so future work must not fabricate:** testimonials, reviews or ratings; nutrition and ingredient data (it lives on product pages that were not captured); pricing; retailer names; press quotes; any real claims or stats beyond the copy listed above.

## Product Principles

_provenance: inferred. Basis: the homepage information architecture and CTA weighting._

1. **Product first, then retail.** Every band ends in "find it" (WHERE TO BUY ×3). The site exists to get the bottle into a cart elsewhere.
2. **Speak the Dunkin' order.** Product language is borrowed from the coffee-shop counter (Extra Extra, Munchkin®, "worth the run").
3. **Recipes as reasons to buy.** Use-occasion content (quick drinks, desserts) is the second pillar after the products.
4. **Seasonal drops are events.** Limited-time flavours ("IT'S BACK!") are pushed hard and interruptively.
5. **Loyalty as a funnel.** Purchases are tied back to the Dunkin' ecosystem through the Extras receipt programme.

## Accessibility & Inclusion

_provenance: inferred. Basis: observed implementation._

- An AudioEye overlay is installed. It is a remediation layer, not a native standard.
- Image alt text is weak: filename alts (`Dunkin_4741_AHE`, `DAHE_Danone_QR`), generic alts (`hero image`, `Nav image`, `dunkin-logo`), and recipe photos set as CSS backgrounds with no alt at all.
- A content-free link label is in use: "Click here" (zip band → dunkindonuts.com).
- The orange `#ef6a00` against white measures 3.12:1. It passes AA only for large text, and it carries the h1 and the white-on-orange zip-band copy.
- Only 2 semantic headings exist on home (h1, h3). Section titles are styled divs.
