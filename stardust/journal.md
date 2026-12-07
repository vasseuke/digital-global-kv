# Journal — Dunkin'® Creamers redesign

Chronological log of every prompt execution. Most recent at the bottom.
See `skills/stardust/reference/journal-format.md` for entry format.

---

## 2026-10-15T08:56:39Z — Direct (reasoning · divergence · improvements · product · design · state-and-report) — three uplift variants resolved

**Prompt:** Uplift Phase 4: run `stardust:direct` with "uplift presales redesign — three variants per stardust/direction.md". Write the Mode A target spec and the per-variant DESIGN-A/B/C files. Do not prototype.

**Decisions:**
- Signal `signal-strong` → Mode A (brand-faithful). Palette pinned to 5 captured roles, type to 3 Dunkin' families; `#6d6d6d` (parent-theme icon fill) dropped.
- `ia-fidelity: reimagined` (auto-pinned from the "what if" framing); `density: balanced (default)`. The multi-section floor fired (6 sections), so section padding stays within 40–64px.
- A and B: 64/48/32px padding, 76→40→28px ladder. C: 48/36/24px padding, 96→56→28px ladder. Only DESIGN-C.json carries `extensions.motion.register: kinetic-display`.
- A vs C had only one structural delta under the uplift wording. Direct added a second inside C's trait (display-caps band-head strips) instead of refusing; recorded as a named resolution in direction.md.
- Root DESIGN.md/.json written as the shared base (A tokens, no motion), at the caller's request.

**Artifacts touched:**
- PRODUCT.md — created
- DESIGN.md, DESIGN.json — created (shared base)
- DESIGN-A.md/.json, DESIGN-B.md/.json, DESIGN-C.md/.json — created
- stardust/prototypes/home-improvements.md — created (adopted from stardust/uplift-improvements.md)
- stardust/direction.md — updated (direct resolution appended)
- stardust/state.json — updated (direction block; home extracted → directed)
- .hlxignore — updated (`DESIGN*.json`)
- stardust/.work/direct/*.mjs — run-only builder and validator

**Findings worth flagging:**
- Improvement #1 puts a text link on the orange hero band. The orange rule therefore allows white ExtraBold ≥ 28px links on orange, not "no links on orange".
- Pink fails on both orange (1.64:1) and coffee (2.37:1). Pills switch colour by ground: coffee on orange, white on coffee.

**Open questions:**
- Licensing of the private Dunkin' fonts for redeploy; a vector wordmark (T-logo-variants).

**Next:** `$stardust prototype home` — A first (freezes canon), then B and C.

---
