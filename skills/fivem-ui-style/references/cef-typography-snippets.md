# CEF Performance, Thai+EN Typography & CSS Snippets

Technical rules and ready-to-use snippets for FiveM's Chromium Embedded Framework (CEF).

---

## 1. Thai + English Font Pairing

Pair **geometric uppercase English display fonts** with **clean loopless Thai sans-serifs** that share stroke weight and x-height:

| Role | English | Thai | Best For |
|---|---|---|---|
| **Display / Headers** | `Rajdhani`, `Chakra Petch`, `Barlow Condensed`, `Space Grotesk` | `Chakra Petch`, `Kanit` (600–700) | Module titles, HUD labels, CarHUD speed, keycaps |
| **Body / UI Labels** | `Inter`, `Plus Jakarta Sans`, `DM Sans` | `IBM Plex Sans Thai`, `Noto Sans Thai`, `Prompt` | Banking tables, descriptions, inventory names, settings |
| **Telemetry / Mono** | `JetBrains Mono` (or primary sans w/ `tabular-nums`) | Same | `FPS`, `PL`, money counters, timers, `x/y` counts |

### Prevent Thai Diacritic Clipping (Mandatory)
Above-baseline vowels/tone marks (`ั ิ ี ึ ื ่ ้ ๊ ๋`) and below-baseline vowels (`ุ ู`) get sliced off by `line-height: 1`, `overflow: hidden`, or tight fixed `height` values:

```css
.th-text,
button,
.badge,
.pill,
.tab-item {
  line-height: 1.45;       /* 1.4 min; 1.5 for 11–12px badges */
  padding-block: 0.25rem;  /* use padding instead of fixed height */
}
```

### Local Asset Bundling
Bundle `.woff2` fonts inside `web/dist/fonts/` and declare them in `fxmanifest.lua` `files`. Never rely solely on external CDNs inside FiveM CEF — slow or restricted connections fall back to ugly system fonts and break layout widths.

---

## 2. Base Canvas & CEF Performance Rules

```css
*, *::before, *::after { box-sizing: border-box; }

html, body {
  margin: 0;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  background: transparent;
  color: var(--text-primary, #f8fafc);
  font-family: var(--font-body);
  -webkit-font-smoothing: antialiased;
  user-select: none;
}

input, textarea { user-select: text; }

.hud-root { position: fixed; inset: 0; pointer-events: none; z-index: var(--z-hud); }
.interactive { pointer-events: auto; }
.tabular { font-variant-numeric: tabular-nums; }
```

Performance checklist:
1. **Compositor-only animation:** Animate only `transform` and `opacity`. Drive progress bars via `transform: scaleX(...)` (`transform-origin: left`) or SVG `stroke-dashoffset` — never animate `width`, `height`, `top`, `left`, or `filter`.
2. **Restrained blur:** Keep `backdrop-filter: blur(6px–10px)` strictly to small cards if used at all; never blur full-screen overlays or stack dozens of blurred layers over GTA V frames.
3. **Skip heavy SVG filters:** Avoid `feGaussianBlur` over large regions; use CSS hairline tinted borders and soft `linear-gradient` washes.
4. **Pause when hidden:** Stop timers, RAF loops, and infinite keyframe animations when a modal or CarHUD is hidden.
5. **Ultrawide & 720p safety:** Anchor HUD elements to viewport edges (`2–3vh`, `2vw`). Center modals with `display: grid; place-items: center;` + `max-width: min(1120px, 92vw); max-height: 86vh;` with inner scrolling (`overflow-y: auto`). Never hardcode `left: 1680px`.
6. **Accessible focus & modal scrim:** Use `background: var(--bg-scrim)` (`rgba(5, 8, 14, 0.45)`) on open modals (not opaque black), visible `:focus-visible` outlines for keyboard controls, and `draggable="false"` + `object-fit: contain` on item images.

---

## 3. Reusable CSS Snippets

### Keycap Chip (`[E]`, `[TAB]`, `[X]`)
```css
.keycap {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 1.75em;
  padding: 0.18em 0.5em;
  font-family: var(--font-display);
  font-size: 0.8em;
  font-weight: 700;
  line-height: 1.25;
  color: var(--keycap-fg, #f8fafc);
  background: var(--accent);
  border: 1px solid rgba(255, 255, 255, 0.24);
  border-radius: 5px;
  box-shadow: 0 2px 0 rgba(0, 0, 0, 0.45);
}
[data-theme="monochrome"] .keycap { --keycap-fg: #0e1014; }
.keycap--danger { background: var(--danger-strong); --keycap-fg: #ffffff; }
```

### Section Header (Left Accent Bar + Gradient Wash)
```css
.section-head {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 14px;
  border-left: 3px solid var(--accent-bright);
  background: linear-gradient(90deg, var(--accent-glow), transparent 72%);
  font-family: var(--font-display);
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.06em;
}
```

### Primary Modal Shell (Top Luminous Strip)
```css
.ui-modal {
  position: relative;
  background:
    radial-gradient(ellipse at top, var(--accent-glow), transparent 55%),
    var(--bg-panel);
  border: 1px solid var(--border-subtle);
  border-top: 2px solid var(--accent-bright);
  border-radius: var(--radius-modal);
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.48);
  padding: var(--space-5);
  max-width: min(1120px, 92vw);
  max-height: 86vh;
}
```

### 45° Diamond Focal Frame + Radar Ring
```css
.stage-rings { position: relative; display: grid; place-items: center; }
.stage-rings::before,
.stage-rings::after {
  content: "";
  position: absolute;
  border-radius: 50%;
  border: 1px solid var(--ring-subtle);
  pointer-events: none;
}
.stage-rings::before { width: 196px; height: 196px; }
.stage-rings::after  { width: 276px; height: 276px; border-style: dashed; }

.diamond-frame {
  width: 112px;
  height: 112px;
  display: grid;
  place-items: center;
  background: var(--bg-well);
  border: 1px solid var(--hairline-strong);
  box-shadow: var(--well-inset);
  transform: rotate(45deg);
}
.diamond-frame > * { transform: rotate(-45deg); }
```

### Skewed Alert Ribbon
```css
.skew-ribbon {
  display: inline-block;
  padding: 4px 16px;
  background: var(--accent);
  border-radius: 3px;
  transform: skewX(-12deg);
}
.skew-ribbon > span { display: inline-block; transform: skewX(12deg); }
```

### Corner-Triangle Slot Tag
```css
.slot {
  position: relative;
  aspect-ratio: 1 / 1;
  background: var(--bg-well);
  box-shadow: var(--well-inset);
  border: 1px solid var(--hairline);
  border-radius: var(--radius-slot);
  transition: border-color var(--dur-fast) var(--ease-snappy);
}
.slot:hover { border-color: var(--hairline-strong); }
.slot[data-rarity="bonus"]::after {
  content: "";
  position: absolute;
  top: 0; right: 0;
  width: 11px; height: 11px;
  background: var(--accent-bright);
  clip-path: polygon(100% 0, 0 0, 100% 100%);
  border-top-right-radius: 3px;
}
```

### Circular SVG Progress Ring (Live Status / Auto Farm)
```html
<svg class="radial-ring" width="64" height="64" viewBox="0 0 64 64" aria-hidden="true">
  <circle cx="32" cy="32" r="27" fill="none" stroke="rgba(255,255,255,0.10)" stroke-width="6"/>
  <!-- Circumference = 2 * pi * 27 ≈ 169.6; offset = 169.6 * (1 - pct/100) -->
  <circle cx="32" cy="32" r="27" fill="none" stroke="var(--accent-bright)" stroke-width="6"
          stroke-linecap="round" stroke-dasharray="169.6" stroke-dashoffset="42.4"
          transform="rotate(-90 32 32)"/>
</svg>
```

---

## 4. Ship Checklist

- [ ] Single cohesive `[data-theme]` token set across every screen
- [ ] Left accent bar + top luminous strip + consistent keycaps match across modules
- [ ] Thai vowels & tone marks unclipped in pills, buttons, tabs, and truncated labels
- [ ] All ticking numbers use `tabular-nums` with reserved width
- [ ] Readable over both bright daylight sky and dark night streets
- [ ] `pointer-events: none` on HUD roots; `Escape` closes modals and clears `SetNuiFocus(false, false)`
- [ ] Scales cleanly at `1280×720`, `1920×1080`, `2560×1440`, and `3440×1440`
- [ ] Local fonts/assets declared in `fxmanifest.lua` `files`; player-supplied strings rendered as plain text
