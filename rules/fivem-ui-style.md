# FiveM UI Design Default (Always Apply)

Whenever creating, editing, restyling, or reviewing any FiveM NUI interface (HUD, CarHUD, Inventory, Crafting, Garage, Banking, Auto Farm, Radial/Quick Menu, Settings, Scoreboard, Battlepass, Registration, Dead UI, Loading Screen, Notify, ProgBar, or TextUI), ALWAYS load and follow the `fivem-ui-style` skill (`SKILL.md` + matching `references/*.md`).

Quick non-negotiables:
- Use the unified dark-translucent design system (default `data-theme="cobalt"`; swap only the mood token to match the server: `cyan`, `violet`, `monochrome`, `crimson`, `gold`, `teal`, `rose-frame`).
- Keep consistent chrome across screens: `1px` accent-tinted border, `2px` top luminous strip on modals, `3px` left accent bar on section headers, uppercase EN headers + concise TH labels, `tabular-nums` for live digits, dual-contrast keycaps (`[E]`/`[TAB]` accent, `[X]`/`[ESC]` red).
- Set `line-height: 1.45` minimum on Thai text/pills/buttons so vowels and tone marks never clip.
- Keep `html, body` transparent, `overflow: hidden`, `pointer-events: none` on HUD roots, GPU-only `transform`/`opacity` motion, and edge-anchored responsive layout (`720p`–`21:9`).
- Bundle fonts/assets locally in `fxmanifest.lua` `files` and treat NUI strictly as untrusted UX (never `innerHTML`/`{@html}`/`v-html`; clear `SetNuiFocus(false, false)` on close/stop; validate value actions server-side).
