# Unified Design Tokens & Shape Grammar

One harmonious design architecture across every FiveM UI screen. Every theme below changes **only accent mood and surface tint** while preserving identical structure, spacing, borders, typography, and motion — so modules from different features always look like they belong to the same city.

---

## 1. Shared Structural Base (`:root`)

Include this once at app root:

```css
:root {
  /* Responsive scale (720p -> 4K / 21:9) */
  --ui-scale: clamp(0.8, 0.55vw + 0.35vh, 1.3);

  /* Typography */
  --font-display: "Chakra Petch", "Rajdhani", "Kanit", system-ui, sans-serif;
  --font-body: "IBM Plex Sans Thai", "Noto Sans Thai", "Inter", system-ui, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, monospace;

  /* Spacing rhythm */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;

  /* Consistent radius grammar */
  --radius-slot: 8px;
  --radius-control: 6px;
  --radius-card: 10px;
  --radius-modal: 14px;
  --radius-pill: 999px;

  /* Elevation & z-index layers */
  --z-hud: 10;
  --z-telemetry: 20;
  --z-notify: 40;
  --z-modal: 60;
  --z-tooltip: 80;
  --z-alert: 90;

  /* Motion (compositor-friendly only) */
  --ease-snappy: cubic-bezier(0.22, 1, 0.36, 1);
  --dur-fast: 140ms;
  --dur-med: 220ms;

  /* Semantic feedback (stable across all themes) */
  --text-primary: #f8fafc;
  --text-secondary: #cbd5e1;
  --text-muted: #94a3b8;
  --success: #22c55e;
  --warning: #f59e0b;
  --danger: #ef4444;
  --danger-strong: #e02424;
  --info: #0ea5e9;
  --transfer: #a855f7;

  /* Default theme (cobalt) */
  --bg-panel: rgba(12, 17, 24, 0.88);
  --bg-card: rgba(18, 25, 35, 0.94);
  --bg-elevated: rgba(26, 36, 50, 0.96);
  --bg-scrim: rgba(5, 8, 14, 0.45);
  --accent: #0088ff;
  --accent-bright: #0ea5e9;
  --accent-rgb: 14, 165, 233;
  --accent-glow: rgba(14, 165, 233, 0.28);
  --border-subtle: rgba(14, 165, 233, 0.20);
  --border-neutral: rgba(255, 255, 255, 0.09);
  --border-strong: rgba(14, 165, 233, 0.68);
  --ring-subtle: rgba(255, 255, 255, 0.055);
}
```

---

## 2. Mood / Accent Theme Swaps (`[data-theme="..."]`)

Apply one attribute on `<html>` or root wrapper (`<html data-theme="cyan">`). All layouts, spacing, and components adapt automatically.

```css
/* 1. Electric Cobalt (Default flagship RP) */
[data-theme="cobalt"] {
  --bg-panel: rgba(12, 17, 24, 0.88);
  --bg-card: rgba(18, 25, 35, 0.94);
  --bg-elevated: rgba(26, 36, 50, 0.96);
  --accent: #0088ff;
  --accent-bright: #0ea5e9;
  --accent-rgb: 14, 165, 233;
  --accent-glow: rgba(14, 165, 233, 0.28);
  --border-subtle: rgba(14, 165, 233, 0.20);
  --border-strong: rgba(14, 165, 233, 0.68);
}

/* 2. Electric Cyan (Sleek modern / high-tech city) */
[data-theme="cyan"] {
  --bg-panel: rgba(12, 18, 25, 0.88);
  --bg-card: rgba(17, 25, 35, 0.94);
  --bg-elevated: rgba(24, 36, 50, 0.96);
  --accent: #00b8d9;
  --accent-bright: #00e5ff;
  --accent-rgb: 0, 229, 255;
  --accent-glow: rgba(0, 229, 255, 0.26);
  --border-subtle: rgba(0, 229, 255, 0.20);
  --border-strong: rgba(0, 229, 255, 0.70);
}

/* 3. Luminous Violet (Nightlife / cyber / competitive) */
[data-theme="violet"] {
  --bg-panel: rgba(14, 13, 26, 0.89);
  --bg-card: rgba(22, 19, 40, 0.94);
  --bg-elevated: rgba(32, 27, 56, 0.96);
  --accent: #7c3aed;
  --accent-bright: #a855f7;
  --accent-rgb: 168, 85, 247;
  --accent-glow: rgba(139, 92, 246, 0.30);
  --border-subtle: rgba(168, 85, 247, 0.22);
  --border-strong: rgba(139, 92, 246, 0.72);
  --text-muted: #a5b4fc;
}

/* 4. Tactical Monochrome (Minimalist / police / military) */
[data-theme="monochrome"] {
  --bg-panel: rgba(14, 16, 20, 0.91);
  --bg-card: rgba(20, 23, 29, 0.94);
  --bg-elevated: rgba(30, 34, 42, 0.96);
  --accent: #e2e8f0;
  --accent-bright: #ffffff;
  --accent-rgb: 241, 245, 249;
  --accent-glow: rgba(255, 255, 255, 0.14);
  --border-subtle: rgba(255, 255, 255, 0.14);
  --border-strong: rgba(255, 255, 255, 0.56);
  --text-muted: #9ca3af;
}

/* 5. Vivid Crimson (Gang / street / racing) */
[data-theme="crimson"] {
  --bg-panel: rgba(15, 14, 18, 0.90);
  --bg-card: rgba(23, 21, 27, 0.94);
  --bg-elevated: rgba(34, 28, 36, 0.96);
  --accent: #e11d48;
  --accent-bright: #f43f5e;
  --accent-rgb: 244, 63, 94;
  --accent-glow: rgba(225, 29, 72, 0.28);
  --border-subtle: rgba(244, 63, 94, 0.22);
  --border-strong: rgba(225, 29, 72, 0.76);
}

/* 6. Luxury Amber Gold (VIP / casino / high-roller) */
[data-theme="gold"] {
  --bg-panel: rgba(18, 16, 14, 0.91);
  --bg-card: rgba(27, 23, 19, 0.94);
  --bg-elevated: rgba(38, 32, 25, 0.96);
  --accent: #d97706;
  --accent-bright: #facc15;
  --accent-rgb: 250, 204, 21;
  --accent-glow: rgba(245, 158, 11, 0.26);
  --border-subtle: rgba(250, 204, 21, 0.22);
  --border-strong: rgba(217, 119, 6, 0.76);
}

/* 7. Mint Teal (Clean utility / medical / coastal) */
[data-theme="teal"] {
  --bg-panel: rgba(11, 20, 23, 0.89);
  --bg-card: rgba(16, 29, 34, 0.94);
  --bg-elevated: rgba(24, 42, 49, 0.96);
  --accent: #14b8a6;
  --accent-bright: #2dd4bf;
  --accent-rgb: 45, 212, 191;
  --accent-glow: rgba(45, 212, 191, 0.25);
  --border-subtle: rgba(45, 212, 191, 0.20);
  --border-strong: rgba(20, 184, 166, 0.70);
}

/* 8. Rose Frame (Cozy / community city — bright outer frame, dark inner core) */
[data-theme="rose-frame"] {
  --frame-outer: #f9a8d4;
  --frame-border: #f472b6;
  --bg-panel: rgba(36, 26, 32, 0.93);
  --bg-card: rgba(48, 34, 42, 0.95);
  --bg-elevated: rgba(62, 44, 54, 0.97);
  --accent: #f472b6;
  --accent-bright: #f9a8d4;
  --accent-secondary: #fcd34d;
  --accent-rgb: 244, 114, 182;
  --accent-glow: rgba(244, 114, 182, 0.28);
  --border-subtle: rgba(249, 168, 212, 0.28);
  --border-strong: rgba(244, 114, 182, 0.82);
}
```

### Monochrome Contrast Rule
When `data-theme="monochrome"` is active, keycaps and primary buttons use **dark text `#0E1014` on bright `#F1F5F9` fills**, while keeping destructive/missing badges vivid red (`#E02424`) with white text.

---

## 3. Unified Surface & Shape Grammar

Keep these visual cues harmonious by assigning **each shape to one clear job** (no random mixing):

| Element Job | Shape Treatment | CSS Primitive |
|---|---|---|
| Primary modal / dashboard | Matte dark translucent + `14px` radius + `2px` top accent glow strip | `border-top: 2px solid var(--accent-bright)` + radial top wash |
| Section header | Left `3px` vertical accent bar + fading horizontal tint | `border-left: 3px solid var(--accent)` |
| Focal stage backdrop | Subtle concentric radar rings (zero bitmap) | 2–3 layered circles `border: 1px solid var(--ring-subtle)` |
| Static featured item / milestone | 45° rotated diamond OR crisp hexagon | `transform: rotate(45deg)` / `clip-path: polygon(...)` |
| Live % stat / job progress | Thick circular SVG radial ring | `stroke-dasharray` + `stroke-dashoffset`, rounded linecap |
| Vehicle CarHUD | Sharp 3-wing polygonal cockpit | `clip-path` trapezoids + center triangle |
| Rarity / bonus slot marker | Tiny top-right diagonal triangle | `clip-path: polygon(100% 0, 0 0, 100% 100%)` |
| Urgent alert / event banner | Subtle `-12deg` skewed tag (text counter-skewed upright) | `transform: skewX(-12deg)` |
| Preset amounts / status tags | Pill (`999px`) | `border-radius: var(--radius-pill)` |
| Optional server flair | Stepped/notched folder header or tasteful diagonal hazard stripe | Only on outer frame; inner content remains clean & dark |

### Chamfered Corner (Optional Tactical Accent)
Use sparingly on primary alert cards or hex/tactical badges when `data-theme="monochrome"` or `crimson`:
```css
.chamfer-card {
  clip-path: polygon(
    10px 0, 100% 0, 100% calc(100% - 10px),
    calc(100% - 10px) 100%, 0 100%, 0 10px
  );
}
```

### Hexagonal Node (Milestones / Action Keycaps)
```css
.hex-node {
  clip-path: polygon(50% 0%, 95% 25%, 95% 75%, 50% 100%, 5% 75%, 5% 25%);
}
```

### Stepped Glowing Header (Banking / Flagship Dashboard)
Pair a top luminous gradient strip (`radial-gradient(ellipse at top left, var(--accent-glow), transparent 65%)`) with a clean curved bottom-right step/notch that separates the large hero balance from secondary profile/close chips.
