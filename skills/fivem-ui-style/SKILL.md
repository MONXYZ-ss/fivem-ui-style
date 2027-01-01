---
name: fivem-ui-style
description: Use when creating, designing, building, restyling, updating, or reviewing any FiveM NUI interface (HUD, CarHUD, Inventory, Crafting, Garage, Banking, Auto Farm, Radial/Quick Menu, Settings, Scoreboard, Battlepass, Registration, Dead UI, Loading Screen, Notify, ProgBar, TextUI) in HTML/CSS/JS, React, Vue, Svelte, or Tailwind.
---

# FiveM UI Style — Human-Crafted RP Design System

Make every FiveM NUI look **intentionally art-directed by a human UI designer**, never generic AI slop. Do not jump straight to boilerplate cards, Tailwind defaults, or copy-pasted glowing boxes — **think through the screen first, design for GTA V gameplay, then write restrained, sharp code.**

## Mandatory Design Thinking Gate (Before Writing Any UI Code)

STOP before writing HTML/CSS/JSX/Tailwind. Think through and commit to this compact brief every single time (even for small edits or "just make a quick menu"):

1. **In-Game Context & Sightlines:** What is the player doing when this appears (driving 180 km/h, combat, standing safe, AFK farming)? How fast must it be read (`0.3s` glance HUD vs calm modal)? Keep GTA V's center crosshair, bottom-left minimap, and top-left chat clear when it is a HUD or overlay.
2. **Screen Silhouette & Focal Gesture:** Pick **one** purposeful silhouette that fits *this* module — do NOT stamp the same rectangle card onto every feature. (Example: 3-wing polygonal cockpit for CarHUD, radar-ring + 45° diamond stage for Crafting, stepped balance header for Banking, quiet ECG line for Dead UI, slim floating pill dock for Status HUD.)
3. **Background Selection (Backdrop + Panel Surface):** Explicitly choose **both** layers every time — never default blindly to one flat gray box or full-screen blur:
   - *Viewport backdrop:* `transparent` (HUD/CarHUD/TextUI/Notify), `scrim` (focused modals), `vignette` (Dead UI/radial wheel), or `scene-media` (Loading/Login/Registration).
   - *Panel material:* `matte` (clean dense menus/forms), `glass` (compact cards with light blur), `wash` (single radial accent glow on flagship headers), `grid`/`dots` (tactical/MDT/Scoreboard), `radar-ring` (focal hero stages), or `stripe` (subtle `<= 4%` diagonal texture on header/alert strips).
   - Match the choice to the game moment (recipes in `references/design-tokens.md`).
4. **Color Budget (`90 / 8 / 2`):**
   - `90%` quiet dark matte-translucent surface (`#0C1118`–`#161C26`) with crisp contrast over bright sky *and* night asphalt.
   - `8%` structural hierarchy (1px hairline borders, subtle dividers, muted labels, negative space).
   - `2%` active theme accent (primary CTA, active tab, keycap, single focal glow strip). **If everything glows, nothing feels designed.**
5. **Typography & In-World Copy:** Pair uppercase geometric EN display headers with concise, natural TH labels/actions. Set `line-height: 1.45+` on Thai text, `tabular-nums` on live digits, and **realistic terse game data** (`14.2 / 40.0 kg`, `ABC 123`, `04:59`) — never marketing fluff, filler paragraphs, or emoji icons.
6. **1–2 Human Craft Touches:** Name the deliberate micro-details that give the UI soul (e.g., stepped header notch, corner-triangle rarity tag, concentric radar rings behind an empty hero stage, dual-contrast keycap with bottom press shadow, stark scale contrast between a huge readout and a quiet `10px` tracked eyebrow).
7. **Anti-Slop Pre-Check:** Confirm zero AI-slop tells (full table in `references/anti-slop-craft.md`) before writing code.

> **Never skip this gate under pressure.** A fast generic card wastes more time in revisions than 10 seconds of deliberate visual direction.

## Non-Negotiable Visual Rules

- **Cohesive family, varied silhouettes:** Share one `data-theme`, typography stack, hairline borders, keycap language, and spacing rhythm across the server — while letting each screen's *layout and focal gesture* fit its actual job.
- **Restrained depth:** Use `1px` accent-tinted borders, a crisp `2px` top luminous strip *only* on primary modals/headers, and a `3px` left accent bar on section titles — not heavy nested glows on every child card.
- **Bilingual + Thai safety:** Uppercase EN display headers + clean TH body (`line-height: 1.4` min; `1.45–1.55` inside pills/buttons/tabs; vertical padding instead of fixed tight `height`).
- **Zero-jitter digits:** `font-variant-numeric: tabular-nums` + fixed `min-width` (`ch`) on speed, RPM, money, timers, counters, and slider readouts.
- **Shape by job:** `10–14px` rounded panels for menus/modals, circular SVG radial rings for live `%` meters, 45° diamonds / hexagons for featured items & milestones, `1:1` slots with tiny corner triangles for rarity/bonus, sharp 3-wing polygons for CarHUD, `-12deg` skewed ribbons strictly for urgent alerts/events, and dual-contrast keycaps (`[E]`/`[TAB]` accent, `[X]`/`[ESC]` danger red).
- **CEF canvas & scaling:** Transparent `html, body`, `overflow: hidden`, `pointer-events: none` on HUD roots (`auto` only on interactive modals/buttons). Scale cleanly across `1280×720`, `1920×1080`, `2560×1440`, and `3440×1440` using edge-anchored layout + `clamp()` / `vh` / `vw`.
- **GPU motion & local assets:** Animate only `transform` and `opacity`; avoid full-screen `backdrop-filter: blur()` and heavy shadow stacks. Bundle fonts/icons/assets locally in `web/dist/` (`fxmanifest.lua` `files`).
- **Crisp icons, never emojis:** Use uniform-stroke inline SVG/Lucide-style icons or custom rendered item art — never raw Unicode emojis (`🔥`, `💎`, `✨`, `⚡`, `🚗`) as UI icons.

## Mandatory Post-Code Self-Critique (Before Finalizing)

After writing the UI code, review it with a strict art-director eye and fix issues immediately:

1. **Subtract:** Delete 1 unnecessary wrapper border, redundant badge, or duplicate label that adds clutter without helping the player act faster.
2. **Dial back glow & check background contrast:** Remove any accent glow/gradient that competes with the primary focal point or CTA. Verify the chosen viewport backdrop + panel material reads crisply over both bright GTA V sky and dark night asphalt without heavy blur soup.
3. **Check realism:** Replace any generic English/AI filler text (`"Welcome to..."`, `"Manage your items seamlessly"`) with crisp, believable Thai RP copy.
4. **Check extremes:** Confirm Thai tone marks won't clip, `999,999,999` / `000` won't shift layout, and `720p` + `21:9` stay unobstructed.

## Unified Theme Tokens (Default: `cobalt`)

Keep shared structure and swap **one** `data-theme` mood token per server (full CSS in `references/design-tokens.md`):

| `data-theme` | Primary Accent | Surface Tint | Vibe |
|---|---|---|---|
| `cobalt` *(default)* | `#0EA5E9` / `#0088FF` | Deep navy `#0C1118` | Balanced flagship RP |
| `cyan` | `#00E5FF` | Dark slate `#0C1219` | Sleek modern / high-tech |
| `violet` | `#8B5CF6` / `#A855F7` | Midnight indigo `#0E0D1A` | Nightlife / cyber / competitive |
| `monochrome` | `#F1F5F9` (+ `#E02424` alert) | Obsidian `#0E1014` | Tactical / police / minimal |
| `crimson` | `#E11D48` / `#F43F5E` | Charcoal `#0F0E12` | Gang / street / racing |
| `gold` | `#F59E0B` / `#FACC15` | Espresso dark `#12100E` | VIP / casino / luxury |
| `teal` | `#2DD4BF` / `#14B8A6` | Deep teal-slate `#0B1417` | Utility / medical / coastal |
| `rose-frame` | `#F472B6` outer frame + `#FCD34D` | Dark plum core `#241A20` | Cozy / community city |

## Reference Files (Load on Demand)

| File | Load When |
|---|---|
| `references/anti-slop-craft.md` | Reviewing AI-slop tells vs human craft, reading worked design-thinking examples, or auditing an existing ugly/generic UI |
| `references/design-tokens.md` | Setting up `:root`, switching `[data-theme]`, selecting backdrop/panel backgrounds, adding `clip-path` shapes, radar rings, or stepped headers |
| `references/module-blueprints.md` | Laying out a specific screen (CarHUD, Status HUD, Inventory, Crafting, Garage, Banking, Auto Farm, Radial/Quick Menu, Settings, Scoreboard, Battlepass, Friend Code, Chat Theme, Registration, Dead UI, Notify, ProgBar, TextUI, Loading Screen) |
| `references/cef-typography-snippets.md` | Picking Thai+EN font stacks, preventing Thai clipping, tuning CEF FPS, ultrawide scaling, or copying CSS recipes |

## NUI Bridge & Security Boundary

- When `b3sty-skill` is installed, follow its `skills/common/nui.md` for Lua↔browser contracts, focus cleanup, and XSS hardening.
- Standalone minimum: `fetch(\`https://${GetParentResourceName()}/action\`, ...)`, call `cb({ ok = true })` once per Lua callback, clear `SetNuiFocus(false, false)` on close/Escape/stop, render player-controlled strings as plain text (never `innerHTML` / `{@html}` / `v-html`), and validate money/items/permissions server-side.
- Brand slot rule: show only the target server's own logo/name — never external or generic placeholder brands.
