# Unified Design Tokens & Shape Grammar

One harmonious design architecture across every FiveM UI screen. Every theme below changes **only accent mood and surface tint** while preserving identical structure, spacing, borders, typography, and motion — so modules from different features always look like they belong to the same city.

---

## 1. Shared Structural Base (`:root`)

Include this once at app root:

```css
:root {
  /* Typography (scale with clamp(), NEVER transform: scale() on whole modals!) */
  --font-display: "Chakra Petch", "Rajdhani", "Kanit", system-ui, sans-serif;
  --font-body: "IBM Plex Sans Thai", "Noto Sans Thai", "Inter", system-ui, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, monospace;

  /* Spacing rhythm (asymmetric: tight clusters, wide zone breaks) */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 24px;
  --space-6: 32px;

  /* Consistent radius grammar (nested inner = max(0, outer - border - padding)) */
  --radius-slot: 4px;
  --radius-control: 4px;
  --radius-card: 8px;
  --radius-modal: 12px;
  --radius-pill: 999px;

  /* Elevation & z-index layers */
  --z-hud: 10;
  --z-telemetry: 20;
  --z-notify: 40;
  --z-modal: 60;
  --z-tooltip: 80;
  --z-alert: 90;

  /* Motion (game-tuned GPU-only curves; exit ~30% faster than enter) */
  --ease-in-ui: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-out-ui: cubic-bezier(0.4, 0, 1, 1);
  --ease-press: cubic-bezier(0.2, 0, 0, 1);
  --dur-micro: 90ms;
  --dur-fast: 140ms;
  --dur-enter: 200ms;
  --dur-exit: 130ms;
  --dur-data: 240ms;

  /* Semantic feedback (stable across all themes; muted text passes WCAG >= 4.5:1 on L1 #0B0E13) */
  --text-primary: #f8fafc;
  --text-secondary: rgba(248, 250, 252, 0.76);
  --text-muted: rgba(248, 250, 252, 0.58);
  --success: #34d399;
  --warning: #f59e0b;
  --danger: #f87171;
  --danger-strong: #e02424;
  --info: #38bdf8;
  --transfer: #c084fc;

  /* 3-level surface ladder (default theme: cobalt — restrained glow!) */
  --bg-scrim: rgba(4, 6, 9, 0.54);
  --bg-panel: rgba(11, 14, 19, 0.94);     /* L1 primary plane */
  --bg-well: rgba(3, 5, 8, 0.60);         /* L2 recessed slot/input/track */
  --bg-raised: #161c26;                   /* L3 active row/keycap/control */
  --well-inset: inset 0 2px 10px rgba(0, 0, 0, 0.50), inset 0 1px 0 rgba(255, 255, 255, 0.03);
  --specular: inset 0 1px 0 rgba(255, 255, 255, 0.08);
  --hairline: rgba(255, 255, 255, 0.08);
  --hairline-strong: rgba(255, 255, 255, 0.20);
  --accent: #0ea5e9;
  --accent-bright: #38bdf8;
  --accent-rgb: 14, 165, 233;
  --accent-glow: rgba(14, 165, 233, 0.16);
  --border-subtle: rgba(14, 165, 233, 0.22);
  --border-neutral: rgba(255, 255, 255, 0.08);
  --border-strong: rgba(14, 165, 233, 0.62);
  --ring-subtle: rgba(255, 255, 255, 0.055);
}
```

---

## 2. Mood / Accent Theme Swaps (`[data-theme="..."]`)

Apply one attribute on `<html>` or root wrapper (`<html data-theme="cyan">`). All layouts, spacing, and components adapt automatically.

```css
/* 1. Electric Cobalt (Default flagship RP) */
[data-theme="cobalt"] {
  --bg-panel: rgba(11, 14, 19, 0.94);
  --bg-well: rgba(3, 5, 8, 0.60);
  --bg-raised: #161c26;
  --accent: #0ea5e9;
  --accent-bright: #38bdf8;
  --accent-rgb: 14, 165, 233;
  --accent-glow: rgba(14, 165, 233, 0.16);
  --border-subtle: rgba(14, 165, 233, 0.22);
  --border-strong: rgba(14, 165, 233, 0.62);
}

/* 2. Electric Cyan (Sleek modern / high-tech city) */
[data-theme="cyan"] {
  --bg-panel: rgba(10, 14, 19, 0.94);
  --bg-well: rgba(2, 5, 8, 0.62);
  --bg-raised: #141d26;
  --accent: #00b8d9;
  --accent-bright: #00e5ff;
  --accent-rgb: 0, 229, 255;
  --accent-glow: rgba(0, 229, 255, 0.15);
  --border-subtle: rgba(0, 229, 255, 0.20);
  --border-strong: rgba(0, 229, 255, 0.62);
}

/* 3. Luminous Violet (Nightlife / cyber / competitive) */
[data-theme="violet"] {
  --bg-panel: rgba(14, 13, 22, 0.94);
  --bg-well: rgba(5, 4, 10, 0.64);
  --bg-raised: #1c192c;
  --accent: #8b5cf6;
  --accent-bright: #a855f7;
  --accent-rgb: 168, 85, 247;
  --accent-glow: rgba(139, 92, 246, 0.18);
  --border-subtle: rgba(168, 85, 247, 0.22);
  --border-strong: rgba(139, 92, 246, 0.64);
}

/* 4. Tactical Monochrome (Minimalist / police / military) */
[data-theme="monochrome"] {
  --bg-panel: rgba(11, 13, 17, 0.94);
  --bg-well: rgba(3, 4, 7, 0.62);
  --bg-raised: #171b22;
  --accent: #f4f4f5;
  --accent-bright: #ffffff;
  --accent-rgb: 244, 244, 245;
  --accent-glow: rgba(255, 255, 255, 0.10);
  --border-subtle: rgba(255, 255, 255, 0.12);
  --border-strong: rgba(255, 255, 255, 0.42);
}

/* 5. Vivid Crimson (Gang / street / racing) */
[data-theme="crimson"] {
  --bg-panel: rgba(14, 12, 16, 0.94);
  --bg-well: rgba(5, 4, 6, 0.64);
  --bg-raised: #201920;
  --accent: #e11d48;
  --accent-bright: #f43f5e;
  --accent-rgb: 244, 63, 94;
  --accent-glow: rgba(225, 29, 72, 0.16);
  --border-subtle: rgba(244, 63, 94, 0.22);
  --border-strong: rgba(225, 29, 72, 0.64);
}

/* 6. Luxury Amber Gold (VIP / casino / high-roller) */
[data-theme="gold"] {
  --bg-panel: rgba(15, 13, 11, 0.94);
  --bg-well: rgba(5, 4, 3, 0.64);
  --bg-raised: #221d17;
  --accent: #d97706;
  --accent-bright: #facc15;
  --accent-rgb: 250, 204, 21;
  --accent-glow: rgba(245, 158, 11, 0.16);
  --border-subtle: rgba(250, 204, 21, 0.20);
  --border-strong: rgba(217, 119, 6, 0.64);
}

/* 7. Mint Teal (Clean utility / medical / coastal) */
[data-theme="teal"] {
  --bg-panel: rgba(10, 16, 18, 0.94);
  --bg-well: rgba(2, 6, 8, 0.62);
  --bg-raised: #142227;
  --accent: #14b8a6;
  --accent-bright: #2dd4bf;
  --accent-rgb: 45, 212, 191;
  --accent-glow: rgba(45, 212, 191, 0.15);
  --border-subtle: rgba(45, 212, 191, 0.20);
  --border-strong: rgba(20, 184, 166, 0.62);
}

/* 8. Rose Frame (Cozy / community city — bright outer frame, dark inner core) */
[data-theme="rose-frame"] {
  --frame-outer: #f9a8d4;
  --frame-border: #f472b6;
  --bg-panel: rgba(30, 22, 27, 0.95);
  --bg-well: rgba(14, 9, 12, 0.64);
  --bg-raised: #3a2933;
  --accent: #f472b6;
  --accent-bright: #f9a8d4;
  --accent-secondary: #fcd34d;
  --accent-rgb: 244, 114, 182;
  --accent-glow: rgba(244, 114, 182, 0.18);
  --border-subtle: rgba(249, 168, 212, 0.26);
  --border-strong: rgba(244, 114, 182, 0.72);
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

---

## 4. Background Selection Library (Choose Every Time)

Pick **one viewport backdrop** + **one panel material** per screen so backgrounds reinforce the gameplay moment instead of repeating the same flat box. All patterns below use pure CSS (zero external images, CEF-safe).

### A. Viewport Backdrops (Behind UI, Over GTA V)

| Option | Use When | CSS |
|---|---|---|
| `transparent` | HUD, CarHUD, Status dock, TextUI, Notify, ProgBar | `background: transparent;` |
| `scrim` | Focused interactive menus (Inventory, Crafting, Garage, Banking, Settings) | `background: rgba(5, 8, 14, 0.45);` |
| `vignette` | Radial Wheel, Dead UI, dramatic status overlays | `background: radial-gradient(ellipse at center, rgba(5, 8, 14, 0.16) 0%, rgba(5, 8, 14, 0.72) 100%);` |
| `scene-media` | Loading Screen, Login, Multicharacter, Registration | Full-bleed local image/video + `linear-gradient(180deg, rgba(6,10,16,0.35), rgba(6,10,16,0.82))` |

### B. Panel Surface Materials (Container Background)

```css
/* 1. Matte — cleanest for dense tables, Banking, Settings, Inventory lists (best FPS) */
.bg-surface--matte {
  background: var(--bg-panel);
}

/* 2. Glass — compact floating cards/docks only; never stack full-screen */
.bg-surface--glass {
  background: rgba(12, 17, 24, 0.74);
  backdrop-filter: blur(8px);
}

/* 3. Radial Wash — flagship modal shell (single soft accent glow from top) */
.bg-surface--wash {
  background:
    radial-gradient(ellipse 75% 45% at 50% 0%, var(--accent-glow), transparent 70%),
    var(--bg-panel);
}

/* 4. Hairline Grid — tactical, Scoreboard, MDT, terminal, blueprint screens */
.bg-surface--grid {
  background-color: var(--bg-panel);
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
  background-size: 28px 28px;
}

/* 5. Micro-Dots — subtle crafted depth for item grids, maps, config panels */
.bg-surface--dots {
  background-color: var(--bg-panel);
  background-image: radial-gradient(rgba(255, 255, 255, 0.045) 1px, transparent 1px);
  background-size: 16px 16px;
}

/* 6. Subtle Diagonal Stripe — header strips, alert tags, racing/garage/restricted bays */
.bg-surface--stripe {
  background-color: var(--bg-panel);
  background-image: repeating-linear-gradient(
    -45deg,
    rgba(255, 255, 255, 0.025) 0 6px,
    transparent 6px 14px
  );
}
```

*(Combine `radar-ring` pseudo-elements from `cef-typography-snippets.md` over `matte` or `wash` behind hero focal stages like Crafting, Friend Code, Auto Farm, or featured Garage vehicles.)*

### Quick Pairing Defaults
- **Driving / Combat HUD:** `transparent` backdrop + `matte` or compact `glass`
- **Inventory / Settings:** `scrim` backdrop + `matte` (or subtle `dots`)
- **Crafting / Garage / Auto Farm:** `scrim` backdrop + `wash` + `radar-ring` focal stage
- **Banking / Registration:** `scrim` (or `scene-media` for Registration) + `wash` header + clean `matte` body
- **Scoreboard / MDT / Tactical:** `scrim` backdrop + `grid`
- **Dead UI / Radial Wheel:** `vignette` backdrop + `transparent` or compact `glass`
- **Alerts / Garage Bay Strips:** `stripe` reserved strictly for headers/dividers, never behind small body paragraphs
- **Loading Screen:** `scene-media` backdrop + dark bottom gradient fade

*(Never mix 3+ competing textures on one panel — pick 1 primary material plus at most 1 subtle accent strip.)*
