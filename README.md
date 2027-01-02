# fivem-ui-style

Human-crafted FiveM NUI design system skill for **Claude Code**, **Codex**, **Gemini CLI**, and **Antigravity** — built to prevent generic AI slop and force deliberate visual direction on every UI task.

## What's Included

- [`skills/fivem-ui-style/SKILL.md`](skills/fivem-ui-style/SKILL.md) — Visible `DESIGN BRIEF` contract, hard CSS/Tailwind AI-slop banlist, 3-level surface ladder, background selection, `90/8/2` color budget, post-code diff audit, and theme selector
- [`skills/fivem-ui-style/references/gold-standard-examples.md`](skills/fivem-ui-style/references/gold-standard-examples.md) — 4 complete zero-slop HTML+CSS reference screens (Crafting Workbench, 3-Wing CarHUD, Stepped Banking, Grounded Vehicle Garage Bay) to anchor real game UI proportions
- [`skills/fivem-ui-style/references/motion-choreography.md`](skills/fivem-ui-style/references/motion-choreography.md) — Game-tuned easing/timing tokens, per-screen motion signatures, GPU-only keyframes, and `prefers-reduced-motion` safety
- [`skills/fivem-ui-style/references/craft-audit.md`](skills/fivem-ui-style/references/craft-audit.md) — Job-first framing, measurable floor (`R1–R9`), clutter limits (`D1–D6`), nested corner radius math, fresh-eyes screenshot review prompt, and audit script usage
- [`skills/fivem-ui-style/scripts/craft-check.js`](skills/fivem-ui-style/scripts/craft-check.js) & [`density-check.js`](skills/fivem-ui-style/scripts/density-check.js) — Automated DOM checks for contrast, hit areas, accent count, fonts, tables, nesting, and clutter (`playwright-cli eval`)
- [`skills/fivem-ui-style/references/anti-slop-craft.md`](skills/fivem-ui-style/references/anti-slop-craft.md) — AI-slop tells vs human-crafted replacements, worked design-thinking examples, and self-critique red flags
- [`skills/fivem-ui-style/references/design-tokens.md`](skills/fivem-ui-style/references/design-tokens.md) — Shared `:root` tokens, all 8 `[data-theme]` palettes, background library (backdrops + pure-CSS surface materials), and shape grammar
- [`skills/fivem-ui-style/references/module-blueprints.md`](skills/fivem-ui-style/references/module-blueprints.md) — Layout blueprints for CarHUD, Status HUD, Inventory, Crafting, Garage, Banking, Auto Farm, Radial/Quick Menu, Settings, Scoreboard, Registration, Dead UI, Notify, ProgBar, TextUI, and Loading Screen
- [`skills/fivem-ui-style/references/cef-typography-snippets.md`](skills/fivem-ui-style/references/cef-typography-snippets.md) — Thai+EN font pairing, diacritic clipping fix, CEF performance rules, and reusable CSS snippets
- [`rules/fivem-ui-style.md`](rules/fivem-ui-style.md) — Short always-on rule snippet for `CLAUDE.md`, `GEMINI.md`, or `AGENTS.md`

## Install

### Claude Code
Copy `skills/fivem-ui-style` to `~/.claude/skills/fivem-ui-style` (or `<repo>/.claude/skills/fivem-ui-style`).
Append `rules/fivem-ui-style.md` to `~/.claude/CLAUDE.md` (or `<repo>/CLAUDE.md`).

### Codex / Gemini CLI / Copilot CLI
Copy `skills/fivem-ui-style` to `~/.agents/skills/fivem-ui-style` (or `<repo>/.agents/skills/fivem-ui-style`).
Append `rules/fivem-ui-style.md` to `~/.codex/AGENTS.md` or `~/.agents/AGENTS.md`.

### Antigravity (Gemini)
Copy `skills/fivem-ui-style` to `~/.gemini/config/skills/fivem-ui-style`.
Append `rules/fivem-ui-style.md` to `~/.gemini/GEMINI.md`.

### Claude.ai / Claude Desktop
Zip the `skills/fivem-ui-style/` folder (so the archive root contains `fivem-ui-style/SKILL.md` and `fivem-ui-style/references/*.md`) and upload it under **Settings → Capabilities → Skills**.

## Quick Usage

Ask your AI normally — e.g. *"Build a FiveM crafting UI in React"* or *"Restyle this CarHUD with `data-theme="cyan"`"*. The AI stops to write a 7-line `DESIGN BRIEF` (job sentence, sightlines, silhouette, background pair, `90/8/2` palette, type scale, motion plan, and craft details) before coding, and you can audit rendered HTTP previews with `scripts/craft-check.js` and `scripts/density-check.js`.

## Credits

Measurable floor (`R1–R9`), clutter limits (`D1–D6`), and the `scripts/craft-check.js` / `scripts/density-check.js` DOM audit scripts are adapted from [`SakEasy/fivemmap-skill/skills/ui-craft`](https://github.com/SakEasy/fivemmap-skill/tree/main/skills/ui-craft) (MIT), whose bans draw from [`unslop`](https://github.com/heydamir/unslop) (CC BY 4.0) and [`impeccable`](https://github.com/pbakaus/impeccable) (Apache 2.0).
