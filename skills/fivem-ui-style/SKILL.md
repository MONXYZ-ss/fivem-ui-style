---
name: fivem-ui-style
description: Use when creating, designing, building, restyling, updating, or reviewing any FiveM NUI interface (HUD, CarHUD, Inventory, Crafting, Garage, Banking, Auto Farm, Radial/Quick Menu, Settings, Scoreboard, Battlepass, Registration, Dead UI, Loading Screen, Notify, ProgBar, TextUI) in HTML/CSS/JS, React, Vue, Svelte, or Tailwind.
---

# FiveM UI Style — Unified RP Design System

Apply this unified visual language automatically whenever building or editing any FiveM NUI screen so every module looks polished, cohesive, and custom-crafted as part of a single server interface.

## Core Design DNA (Always Apply)

Every screen shares one disciplined visual foundation — swap only the accent mood token to match the server's identity:

1. **Dark translucent foundation over gameplay:** Use deep matte-translucent surfaces (`rgba(12, 17, 24, 0.88–0.92)` panel, `rgba(18, 25, 35, 0.94)` card) with `1px` accent-tinted hairline borders so UI stays sharp over both bright GTA V daylight and dark night scenes. When using a decorative/light outer frame (`rose-frame`), keep inner content panes dark (`≥ 4.5:1` contrast).
2. **Signature header & depth:** Anchor modal/section headers with a `3px` left vertical accent bar plus a subtle horizontal gradient wash, paired with a thin `2px` top-edge luminous strip on primary panels. Use faint concentric radar rings (`rgba(255,255,255,0.05)`) behind focal showcase stages (crafting item, vehicle preview, reward ring, referral code) instead of noisy backgrounds.
3. **Purpose-driven shape hierarchy (never clash):**
   - **Cards & modals:** Crisp-modern `10–14px` rounded corners (`--radius-card`, `--radius-modal`) with generous inner padding (`16–24px`).
   - **Live % meters (HP, Armor, Hunger, Auto Farm):** Circular SVG radial progress rings (`stroke-linecap: round`).
   - **Featured / milestone badges:** Clean 45° diamond frames or hexagonal nodes.
   - **Inventory / bonus slots:** Square `1:1` (`8px` radius) with top-right qty, bottom truncated label, and a tiny diagonal corner triangle for rarity/bonus.
   - **Vehicle CarHUD:** Sharp 3-wing polygonal cockpit flanking a triangular top-down vehicle silhouette + icon strip, paired with an optional compact top-left telemetry line (`FPS | PL | CPU | GPU`).
   - **Alerts / event tags:** Subtle `-12deg` skewed ribbon (text counter-skewed upright).
   - **Controls & chips:** Pill (`999px`) preset/status chips, `ON/OFF` pill toggles, segmented `0–100` sliders, and dual-contrast keycaps (`[E]`/`[TAB]` accent, `[X]`/`[ESC]` danger red).
4. **Bilingual hierarchy (EN display + TH body):** Uppercase geometric English headers (`CRAFTING`, `GARAGE`, `SCOREBOARD`, `BANKING`) paired with concise, clean Thai labels, descriptions, and actions.
5. **Thai diacritic safety:** Set `line-height: 1.4` minimum (`1.45–1.55` inside pills, buttons, tabs, badges). Use vertical padding instead of tight fixed heights so Thai vowels and tone marks never clip.
6. **Zero-jitter numeric readouts:** Always apply `font-variant-numeric: tabular-nums` and reserve stable `min-width` (`ch`) on speed, RPM, money, timers, counters (`18 / 100`), and slider numbers.
7. **Transparent CEF canvas & responsive scaling:** Keep `html, body` transparent with `overflow: hidden`. Put `pointer-events: none` on full-screen HUD roots (`auto` only on interactive children). Anchor HUD widgets with edge-relative `vh`/`vw` + `clamp()` so every screen fits `1280×720`, `1920×1080`, `2560×1440`, and `3440×1440` ultrawide.
8. **GPU-friendly motion & local assets:** Animate only `transform` and `opacity` (avoid large full-screen `backdrop-filter: blur()` and layout-thrashing animations). Bundle fonts, icons, and images locally inside `web/dist/` and declare them in `fxmanifest.lua` `files` with system sans fallbacks.

## Unified Theme Tokens (Default: `cobalt`)

Keep the exact same structure and spacing across all screens; pick **one** `data-theme` mood token for the entire server (full CSS definitions in `references/design-tokens.md`):

| `data-theme` | Primary Accent | Surface Tint | Vibe |
|---|---|---|---|
| `cobalt` *(default)* | `#0EA5E9` / `#0088FF` | Deep navy `#0C1118` | Balanced flagship RP |
| `cyan` | `#00E5FF` | Dark slate `#0C1219` | Sleek modern / sci-fi city |
| `violet` | `#8B5CF6` / `#A855F7` | Midnight indigo `#0E0D1A` | Nightlife / cyber / competitive |
| `monochrome` | `#F1F5F9` (+ `#E02424` alert) | Obsidian `#0E1014` | Tactical / police / minimalist |
| `crimson` | `#E11D48` / `#F43F5E` | Charcoal `#0F0E12` | Aggressive / gang / racing |
| `gold` | `#F59E0B` / `#FACC15` | Espresso dark `#12100E` | Luxury / casino / VIP |
| `teal` | `#2DD4BF` / `#14B8A6` | Deep teal-slate `#0B1417` | Clean utility / medical / coastal |
| `rose-frame` | `#F472B6` outer frame + `#FCD34D` | Dark plum core `#241A20` | Cozy / community / pastel-accent city |

## Reference Files (Load on Demand)

| File | Load When |
|---|---|
| `references/design-tokens.md` | Setting up `:root`, picking or switching a `[data-theme]` palette, adding `clip-path` shapes, corner rings, or stepped headers |
| `references/module-blueprints.md` | Laying out a specific screen (CarHUD, Status HUD, Inventory, Crafting, Garage, Banking, Auto Farm, Radial/Quick Menu, Settings, Scoreboard, Battlepass, Friend Code, Chat Theme, Registration, Dead UI, Notify, ProgBar, TextUI, Loading Screen) |
| `references/cef-typography-snippets.md` | Picking Thai+EN font stacks, preventing Thai clipping, optimizing CEF FPS, ultrawide scaling, or copying reusable CSS snippets (keycaps, diamond frame, accent header, skew ribbon, corner triangle, radial ring) |

## NUI Bridge & Security Boundary

- When `b3sty-skill` is installed, follow its `skills/common/nui.md` for Lua↔browser bridge contracts, focus handling, and XSS hardening.
- Standalone minimum: call callbacks via `fetch(\`https://${GetParentResourceName()}/action\`, ...)`, call `cb({ ok = true })` once per Lua callback, clear `SetNuiFocus(false, false)` on close/Escape/stop, render player-controlled text safely (never `innerHTML` / `{@html}` / `v-html`), and treat NUI strictly as UX — validate money, items, and permissions on the server.
- Brand slot rule: place only the target server's own logo/name in headers, loading screens, and HUD corners — never leave generic or external brand watermarks.

## Common Pitfalls

| Symptom | Fix |
|---|---|
| Thai vowels/tone marks (`่ ้ ๊ ๋ ุ ู`) clipped | Use `line-height: 1.45` and vertical padding instead of fixed `height` on pills/tabs/buttons |
| Numbers jitter sideways while ticking | Add `font-variant-numeric: tabular-nums` and `min-width` in `ch` |
| FPS drops when NUI opens | Remove giant `backdrop-filter: blur()` layers and heavy box-shadow stacks; animate only `transform`/`opacity` |
| HUD blocks mouse clicks or camera look | Set `pointer-events: none` on root HUD container; clear `SetNuiFocus(false, false)` on close/stop |
| UI clips at `1280×720` or floats awkwardly on `21:9` | Replace hardcoded pixel positions with edge-anchored flex/grid + `clamp()` + `2–3vh` safe margins |
| Inconsistent look across screens | Reuse the same `data-theme`, left accent bar, top glow strip, keycap style, and `tabular-nums` across every module |
