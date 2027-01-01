# Measurable Craft Floor, Clutter Limits & Audit Scripts

Adapted from [`SakEasy/fivemmap-skill/skills/ui-craft`](https://github.com/SakEasy/fivemmap-skill/tree/main/skills/ui-craft) (MIT), with hard bans originating from [`unslop`](https://github.com/heydamir/unslop) (CC BY 4.0) and [`impeccable`](https://github.com/pbakaus/impeccable) (Apache 2.0), tuned for Thai FiveM NUI.

---

## 1. Job-First Sentence (Anchor Before Picking Layout)

Before choosing layout or chrome, write one sentence in your notes/brief:

> *"When `<situation>`, `<player>` wants to `<motivation>` so that `<outcome>`."*

The single largest, brightest element and the single primary action button MUST answer that sentence. Cut or demote anything that does not serve it.

---

## 2. Measurable Craft Floor (`R1` to `R9`)

Run `scripts/craft-check.js` on a rendered HTTP preview (not `file://`) to verify `R1–R6` and `R9` numerically:

| # | Rule | Limit / Target | Checked By |
|---|---|---|---|
| **R1** | Accent-filled actions per modal, form, toolbar, or action row (tabs/chips/destructive excluded) | **≤ 1** | script |
| **R2** | Clickable hit area (pad tiny icons instead of enlarging icon art; inline links exempt) | **≥ 32×32 px** desktop/NUI (`44×44` mobile) | script |
| **R3** | Computed WCAG text contrast on actual composited surface | **≥ 4.5:1** body; **≥ 3:1** ≥ 24px (or ≥ 18.67px bold) | script |
| **R4** | Pure `#000000` text or fills ≥ 40×40px (use near-black steps); `#FFFFFF` only for brightest focus | **0** hits | script |
| **R5** | Non-mono / non-icon font families per screen | **≤ 2** | script |
| **R6** | Dense lists/tables: right-aligned numeric cols w/ `tabular-nums`, distinct header, single-line ellipsis, horizontal hairlines only | Pass | script |
| **R7** | Spacing sits on a `4px` grid; intra-group gap is **≥ 8px smaller** than inter-group gap; space before drawn lines | Pass | by eye |
| **R8** | Loading uses content-shaped skeletons (not bare spinners); field errors show icon + fix text beside input keeping typed value; buttons name the result (`เบิกรถออกโรงรถ`, `บันทึกการตั้งค่า`, never `OK`/`Submit`) | Pass | by eye |
| **R9** | Active nav/tab/row differs by **≥ 2 cues** (fill, weight, border, color); **≤ 2** chromatic hues in nav; multi-step flows show step indicator | Pass | script + eye |

---

## 3. Clutter Limits (`D1` to `D6`)

Run `scripts/density-check.js` on the loaded preview. Limits come from commercial game UI benchmarks (treat failures as *"look again and cut"*, not blind rules):

| # | Rule | Limit |
|---|---|---|
| **D1** | Loud saturated filled action buttons in view (inside open dialog only if modal open) | **≤ 1** |
| **D2** | Tabs / nav items in one horizontal row (overflow behind "More") | **≤ 7** (settings ≤ 9) |
| **D3** | Chips/badges in their own filled/bordered box (prefer plain colored text or dot + word) | **≤ 6** |
| **D4** | Surfaces nested 3 deep (`panel > card > box`) | **0** |
| **D5** | Distinct font sizes (used by ≥ 2 elements; display numerals extra) | **≤ 6** |
| **D6** | Muted grey sub-lines > 3 chars (cut labels that restate the obvious) | **≤ 12** |

### De-Clutter Fix Order (Always Delete Before Restyling)
1. Answer the job sentence with **one** large focal element.
2. Leave **exactly one** saturated primary CTA; make secondary actions ghost/text and destructive actions red text/keycap.
3. Delete redundant eyebrows, helper sentences, counts above their own list, and repeated row tags.
4. Keep ≤ 6–7 top-level tabs.
5. Tighten type scale and **nested corner radii**: `R_inner = max(0, R_outer - border_width - padding)`.

---

## 4. Running the Measurement Scripts

`playwright-cli` blocks `file://` URLs — serve locally over `http://127.0.0.1` first:

```bash
# 1. Start a local static server in your UI folder
python -m http.server 8000 --bind 127.0.0.1

# 2. Open and measure (requires playwright-cli + Chromium)
playwright-cli open http://127.0.0.1:8000/index.html
playwright-cli eval "(window.CRAFT_BG='#0B0E13', 0)"   # fallback behind background-image/gradients
playwright-cli eval "$(cat scripts/craft-check.js)"
playwright-cli eval "$(cat scripts/density-check.js)"
```

*(Override per-screen limits only with a stated reason, e.g. `window.DENSITY_LIMITS={D2:9}` for Settings or `D3` on a store grid. Always verify `nodes > 0` / non-blank URL — an empty run returns all zeros!)*

---

## 5. Additional Craft & Review Rules (From `ui-craft`)

- **No redundant ALL-CAPS eyebrows** that restate the heading (e.g., skip `WORKBENCH` above `CRAFTING` unless it carries real info like `BAY 04`).
- **No decorative one-sided `border-left` / `border-top` stripes on every card/row** — reserve a `2px` leading bar strictly for the *active selected row* or a subtle state indicator.
- **No equal-size stat-card grids** (3–5 identical label+value boxes); lead with one focal readout and place secondary numbers in a compact `tabular-nums` strip.
- **≤ 25% dead space** inside a bordered container — hug content on the `4px` grid or drop the outer box.
- **Real assets over fake CSS art** whenever available: use real item PNGs, server logos, portraits, and real GTA V screenshots when grading final mockups (CSS gradient backdrops are fine only for quick lighting-contrast tests).

### Fresh-Eyes Screenshot Reviewer Prompt

Grading your own screenshot misses your own habits. Open rendered PNGs in a fresh session with no chat history and ask:

> Open every PNG in this folder. Grade strictly as an anti-AI-slop art director: (1) check hard bans (decorative one-sided bars on every card, redundant ALL-CAPS eyebrows, equal stat boxes, fake CSS icons, excessive gradient washes/glows, > 25% dead space, pure `#000000` fills, blurry low-res art), (2) verify target server logo & real game-frame contrast, (3) verify Thai diacritics, `tabular-nums`, hit areas, and single primary CTA. Answer PASS or FAIL with exact element redlines.

*(Fix every redline and re-render before declaring finished.)*
