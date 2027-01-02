---
name: fivem-ui-style
description: Use when creating, designing, building, restyling, updating, or reviewing any FiveM NUI interface (HUD, CarHUD, Inventory, Crafting, Garage, Banking, Auto Farm, Radial/Quick Menu, Settings, Scoreboard, Battlepass, Registration, Dead UI, Loading Screen, Notify, ProgBar, TextUI) in HTML/CSS/JS, React, Vue, Svelte, or Tailwind.
---

# FiveM UI Style — Human-Crafted Game UI System

Build FiveM NUI that looks like an **art-directed Thai RP game interface**, never a generic dark Tailwind/SaaS dashboard.

**FIRST ACTION:** Before writing any UI code, read `references/gold-standard-examples.md` to anchor on real game-UI proportions, recessed wells, hairline dividers, and typography — then obey every rule below.

## Mandatory Visible `DESIGN BRIEF` (Output Before Code)

You MUST output this exact 7-line brief before emitting HTML/CSS/JSX/Tailwind (even for small edits):

```text
DESIGN BRIEF:
- Job & Clear Zone: When <situation>, <player> wants to <goal> so that <outcome> | <glance time> | <clear GTA V zones>
- Silhouette: <screen-specific layout — NOT a generic centered rounded card or equal stat-card grid>
- Background Pair: <backdrop: transparent|scrim|vignette|scene-media> + <surface: matte|glass|wash|grid|dots|stripe|radar-ring>
- Palette (90/8/2): <theme token> | 90% matte dark (no #000000 fills), 8% hairlines/wells, 2% accent on <= 1 primary CTA + active state (glow <= 2)
- Type Scale & Copy: <hero px> vs <body px> (>= 2.2x, <= 6 sizes total) | <result-named button + real TH/EN RP copy, no redundant eyebrows>
- Motion Plan: <enter/exit ms + direction> | <interaction/data feedback> | <idle: still OR active-only> (GPU-only, exit faster than enter)
- Craft Details (2): <1. structural detail (4px grid, nested radius formula)> + <2. micro-interaction/optical detail>
```

## Hard Banlist (Zero Tolerance — Fix Immediately If Present)

| Banned Pattern (AI Slop) | Use Instead |
|---|---|
| Box-in-box-in-box (`rounded-2xl` modal → `rounded-xl` card → `rounded-lg` pill all bordered) | **Max 1 outer container**; divide inner zones with whitespace, **fading hairlines**, or **recessed wells** |
| Flat single-elevation dark gray (`bg-slate-900` / `#0f172a` / `#1e293b` / `border-slate-700`) | **3-level surface ladder:** L1 panel (`#0B0D11`) → L2 recessed well (`rgba(2,4,7,0.58)` + inset shadow) → L3 raised active (`#161B22` + `1px` top specular highlight) |
| Rainbow/SaaS gradients (`from-blue-500 to-purple-500`, `indigo-*`, `bg-blue-500/20` icon chips) | `90/8/2` budget: **1** theme accent, bare crisp icons or meaningful containers (`radial-ring`, `diamond`, `well`) |
| `transform: scale(...)` on whole modals (blurs text & 1px borders in CEF) | Pixel-sharp `clamp()` font sizes, `min()`/`vw`/`vh` dimensions, and edge-anchored flex/grid |
| Corny AI sci-fi filler (`// MK-II`, `SYSTEM // ONLINE`, `OUTPUT //`, `PROTOCOL`, `Welcome to...`, `Seamless`) | Authentic terse RP copy: `CRAFTING`, `โต๊ะคราฟต์`, `อัตราสำเร็จ 85%`, `ABC 123`, `14.2 / 40.0 kg` |
| Weak type ratio (`18px` title over `14px` body) | **≥ 2.2–2.5×** hero-to-body jump (e.g., speed `60px`, balance `44px`, title `24–28px`, TH body `13px`, micro label `10px`) |
| Uniform `gap: 16px` / `p-6` everywhere | Asymmetric rhythm: `4px` label↔value, `8–10px` row pitch, `24–32px` zone break |
| Glow on >2 elements (`box-shadow: 0 0 24px` on cards/icons/borders) | **Max 2** subtle glows per screen (focal rim + primary CTA); crisp `1px` hairlines everywhere else |
| Full-screen `backdrop-filter: blur(16px+)` soup or stacked blurs | Clean dark matte (`0.90–0.94`) or compact blur (`<= 8px`) on small floating widgets only |
| Raw Unicode emojis (`🔥 💎 ✨ ⚡ 🚗 💰`) or idle `animate-pulse` / `animate-bounce` | Uniform-stroke inline SVG icons / item PNG slot (`object-fit: contain`), still until hovered/changed |
| Lazy motion (`transition: all`, slow `> 320ms` menu opens, uncapped list stagger, animating `width`/`height`/`left`/`top`) | Deliberate GPU-only choreography (`transform`, `opacity`, `stroke-dashoffset`), exit ~30% faster than enter, cap stagger at 6 rows, `prefers-reduced-motion` |
| Defaulting every screen to the exact same glowing cobalt rounded box | Match mood to the server (`monochrome`, `cyan`, `cobalt`, `violet`, `crimson`, `gold`, `teal`, `rose-frame`) and vary silhouette per screen |
| Muddy tinted full panels (`#3b2010` brown/rust/olive), solid-colored active grid tile blobs, or glossy `rounded-full` gradient candy pill buttons | Keep L1 **neutral obsidian/graphite** (`#0C0E12`), active tile dark + `1px` crisp rim, CTA sharp **`4–6px` solid** + top specular + `[E]` keycap |
| Floating ungrounded PNGs poking outside panel edges, mismatched gauge sizes (`72` vs `88`), numberless stat bars, or hard-sliced bottom scroll rows | Wrap art inside `overflow: hidden` + **contact shadow ellipse + spotlight**, equal-size gauges, `tabular-nums` on every bar, `mask-image` bottom scroll fade |
| Equal-size stat-card grids (3–5 identical boxes), redundant ALL-CAPS eyebrows restating the heading, or `border-left` strips on every card | Lead with **1** focal readout + compact `tabular-nums` strip; drop redundant eyebrows; reserve `2px` leading bar strictly for active selected row |
| Pure `#000000` fills/text, `> 25%` dead space inside a box, `> 1` loud saturated action button, `> 6` chips/badges, or generic `"OK"`/`"Submit"` buttons | Near-black steps (`#0B0E13`), tight `4px`-grid framing, **1** result-named primary CTA (`เบิกรถออกโรงรถ`), inner radius `max(0, R_outer - border - pad)` |

## Core Visual Physics

- **Bilingual + Thai diacritics:** Uppercase geometric EN display headers + clean TH body (`line-height: 1.45–1.55` on pills/buttons/tabs; vertical padding instead of tight fixed `height` so Thai vowels & tone marks never clip).
- **Zero-jitter numbers:** `font-variant-numeric: tabular-nums` + fixed `min-width` in `ch` for speed, RPM, money, timers, ratios (`4 / 5`), and sliders.
- **Shape by job:** Architectural sharp `2–4px` corners for tactical/workbench UIs, crisp `10–12px` for calm banking/settings, sharp `clip-path` 3-wing polygons for CarHUD, circular SVG radial rings for live `%`, 45° diamonds / hexagons for featured outputs & milestones, `1:1` recessed slots with tiny top-right corner triangle for rarity/bonus, `-12deg` skewed ribbons strictly for urgent alerts, dual-contrast keycaps (`[E]`/`[TAB]` accent, `[X]`/`[ESC]` `#E02424`).
- **CEF canvas & motion:** Transparent `html, body`, `overflow: hidden`, `pointer-events: none` on HUD roots (`auto` only on interactive modals), GPU-only `transform`/`opacity` transitions (`140ms`), local bundled fonts/assets in `web/dist/` (`fxmanifest.lua` `files`).

## Reference Files (Load as Needed)

| File | Load When |
|---|---|
| `references/gold-standard-examples.md` | **Always before coding** — 3 complete zero-slop HTML+CSS references (Crafting Workbench, 3-Wing CarHUD, Stepped Banking) |
| `references/design-tokens.md` | `:root` surface ladder, 8 `[data-theme]` palettes, background library (backdrops + pure-CSS materials), `clip-path` shapes |
| `references/module-blueprints.md` | Anatomy for other screens (Inventory, Status HUD, Garage, Auto Farm, Radial/Quick Menu, Settings, Scoreboard, Battlepass, Registration, Dead UI, Notify, ProgBar, TextUI, Loading) |
| `references/anti-slop-craft.md` | Slop-audit rubric, worked thinking examples, and red flags when restyling an ugly/generic UI |
| `references/craft-audit.md` | **Measurable floor (`R1–R9`) & clutter limits (`D1–D6`)** — WCAG contrast, `32px` hit area, `4px` grid, nested radius math, fresh-eyes PNG review prompt, and `scripts/craft-check.js` / `scripts/density-check.js` usage |
| `references/motion-choreography.md` | **Every UI with transitions/states** — easing/timing tokens, per-screen motion signatures, GPU-only keyframes, reduced-motion safety |
| `references/cef-typography-snippets.md` | Thai+EN font stacks, diacritic fixes, CEF FPS rules, and compact reusable CSS snippets |

## Mandatory Post-Code Diff Check (Before Answering)

Scan your own generated code line-by-line before sending:
1. Count nested bordered boxes (`rounded-*` + `border`) — **flatten any box-in-box-in-box** into hairline dividers or recessed wells.
2. Confirm zero hits for: `slate-900`, `#0f172a`, `indigo-`, `from-blue-`, `bg-blue-500/20`, `transform: scale(var`, `transition: all`, `// MK-`, `Welcome to`, `animate-pulse`, `animate-bounce`, emojis.
3. Confirm glow count ≤ 2, hero-to-body ratio ≥ 2.2×, recessed well darker than panel, deliberate enter/exit/state motion (`prefers-reduced-motion` included, exits faster than enters, stagger capped ≤ 6), Thai `line-height >= 1.45`, and contrast legible over **both** bright GTA V sky and dark night road.
4. Cut 1 redundant border/eyebrow/sub-line; when an HTTP preview is available, run `scripts/craft-check.js` (`R1–R6, R9`) and `scripts/density-check.js` (`D1–D6`) via `playwright-cli` and fix every real failure (details in `references/craft-audit.md`).

## NUI Bridge & Security Boundary

- If `b3sty-skill` is installed, follow its `skills/common/nui.md` for Lua↔browser contracts, focus cleanup, and XSS hardening.
- Standalone minimum: `fetch(\`https://${GetParentResourceName()}/action\`, ...)`, call `cb({ ok = true })` once per callback, clear `SetNuiFocus(false, false)` on close/Escape/stop, render player-supplied strings as text (never `innerHTML` / `{@html}` / `v-html`), validate value actions server-side, and show only the target server's own branding.
