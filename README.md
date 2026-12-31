# fivem-ui-style

Unified FiveM NUI design system skill for **Claude Code**, **Codex**, **Gemini CLI**, and **Antigravity**.

## What's Included

- [`skills/fivem-ui-style/SKILL.md`](skills/fivem-ui-style/SKILL.md) — Core visual rules, theme selector (`cobalt`, `cyan`, `violet`, `monochrome`, `crimson`, `gold`, `teal`, `rose-frame`), and CEF/Thai+EN guardrails
- [`skills/fivem-ui-style/references/design-tokens.md`](skills/fivem-ui-style/references/design-tokens.md) — Shared `:root` tokens, all 8 `[data-theme]` palettes, and shape grammar
- [`skills/fivem-ui-style/references/module-blueprints.md`](skills/fivem-ui-style/references/module-blueprints.md) — Layout blueprints for CarHUD, Status HUD, Inventory, Crafting, Garage, Banking, Auto Farm, Radial/Quick Menu, Settings, Scoreboard, Registration, Dead UI, Notify, ProgBar, TextUI, and Loading Screen
- [`skills/fivem-ui-style/references/cef-typography-snippets.md`](skills/fivem-ui-style/references/cef-typography-snippets.md) — Thai+EN font pairing, diacritic clipping fix, CEF performance rules, and reusable CSS snippets
- [`rules/fivem-ui-style.md`](rules/fivem-ui-style.md) — Short always-on rule snippet to drop into `CLAUDE.md`, `GEMINI.md`, or `AGENTS.md`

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

Ask your AI normally — e.g. *"Build a FiveM crafting UI in React"* or *"Restyle this CarHUD with `data-theme="cyan"`"*. The skill applies the unified layout DNA, Thai diacritic spacing, `tabular-nums`, and CEF-safe CSS automatically.
