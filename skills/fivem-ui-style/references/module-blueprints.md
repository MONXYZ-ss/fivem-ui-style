# FiveM UI Module Blueprints

Consistent, high-craft layout anatomy for every major FiveM NUI screen. Pair every blueprint with the shared base and one `[data-theme]` token from `design-tokens.md`.

---

## 1. CarHUD & Telemetry Strip

```text
[Top-Left: compact telemetry (optional toggle)]
FPS: 116 | PL: 0% | CPU: 74% | GPU: 77%          [Top-Right: ID / voice / server mark]

                  (Bottom-Center 3-Wing Cockpit)
  ┌────────────────┐    /\      ┌──────────────────┐
  │ SPEED  000 KM/H│   /  \     │ GEAR N  NEUTRAL  │
  │ FUEL   [████░░]│  🔒 💡 🎗  │ RPM    [██████░] │
  └────────────────┘  ────────  └──────────────────┘
     (trapezoid)     (triangle)     (trapezoid)
```

- Lock speed readout width (`min-width: 3ch`, `font-variant-numeric: tabular-nums`) so digits never shift sideways.
- Keep vehicle state indicators (lock, headlights, seatbelt, engine health) as crisp compact icons below the central car silhouette; turn semantic amber/red when damaged or unbuckled.
- Anchor at `bottom: 2.5vh`, `pointer-events: none`, and hide/unmount when not inside a vehicle.

---

## 2. Status HUD & Player Info Card

```text
[Bottom-Left OR Bottom-Center Floating Pill Dock]
  (● HP)  (● ARMOR)  (● HUNGER)  (● THIRST)  (● STAMINA)  [MIC]  [ID: 123]
```

- Use circular SVG radial progress rings (`stroke-linecap: round`) inside a translucent pill dock for live percentages — crisp, zero clutter, ultra-readable over terrain.
- Reserve 45° diamond frames for compact corner variants or voice/job emblem accents.
- Player Info / Overhead Card: compact dark translucent card with left `3px` accent bar, `FIRSTNAME LASTNAME`, job/rank pill, and tabular ID badge.

---

## 3. Inventory & Hotbar

```text
┌─────────────────── PLAYER INVENTORY ── [Weight 14.2 / 40.0 kg] ───┐
│ [Search...]  [All] [Items] [Weapons] [Food]       [X Close]       │
│ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐                      │
│ │ x12  │ │ x1   │ │ x3   │ │      │ │      │  <- 5–6 cols         │
│ │ img  │ │ img  │ │ img  │ │      │ │      │     1:1 square slots │
│ │NAME◢ │ │NAME  │ │NAME◢ │ │      │ │      │  <- corner triangle  │
│ └──────┘ └──────┘ └──────┘ └──────┘ └──────┘     rarity/bonus tag │
├───────────────────────────────────────────────────────────────────┤
│  Qty [ 1 ]  [ USE ]  [ GIVE ]  [ DROP ]                           │
└───────────────────────────────────────────────────────────────────┘
        (Bottom-Center Hotbar: [1] [2] [3] [4] [5])
```

- Slot anatomy: `aspect-ratio: 1 / 1`, `8px` radius, top-right quantity (`x12`), top-left durability/weight micro-tag, centered transparent item art (`object-fit: contain`), bottom single-line truncated name (`text-overflow: ellipsis`), optional top-right **diagonal corner triangle** for rarity/bonus.
- Drag/drop feedback: highlight valid target slots with `border-color: var(--accent-bright)` and `background: var(--accent-glow)`; keep drag ghost `pointer-events: none`.

---

## 4. Crafting Table (3-Column Focal Layout)

```text
┌── SELECT ITEM ──────┬────── ◇ CRAFT STAGE ◇ ──────┬── MATERIALS ──────────┐
│ [Search] [Cat tabs] │     (concentric rings)      │  Iron Ore     [4/5] ● │
│ ┌─ Item Card ─────┐ │         <diamond>           │  Wood Plank   [3/3] ● │
│ │  icon + name    │ │         [3D Item]           │  Gold Bar     [1/1] ● │
│ └─────────────────┘ │    Guarantee: [██████░░]    │                       │
│ ┌─ Item Card ─────┐ │    Time: 00:15 | Qty [1]    │  [   CRAFT ITEM   ]   │
│ └─────────────────┘ │                             │                       │
└─────────────────────┴─────────────────────────────┴───────────────────────┘
```

- Center selected item inside a **45° diamond frame** backed by faint concentric radar rings.
- Highlight missing ingredients immediately with vivid red pill badges (`#E02424`) showing `[have/need]` in `tabular-nums`; satisfied materials use subtle green/emerald.
- Place guarantee/chance bar, duration, quantity stepper, and primary CTA aligned cleanly underneath/right.

---

## 5. Garage / Vehicle Selector

```text
┌─────────────────────────── GARAGE ────────────────────── [X] ─┐
│  [Featured 3D Vehicle Stage]       │  TOP SPEED   [█████░░]   │
│  Model Name · Plate [ABC 123]      │  ACCEL       [██████░]   │
│  Status badge: STORED / IMPOUND    │  BRAKING     [████░░░]   │
│  (subtle concentric radar rings)   │  HANDLING    [█████░░]   │
├───────────────────────────────────────────────────────────────┤
│  [Card 1] [Card 2] [Card 3] [Card 4] [Card 5] [Card 6]        │
├───────────────────────────────────────────────────────────────┤
│  [ OPEN INSIDE ]      [ OPEN TRUNK ]       [ SPAWN VEHICLE ]  │
└───────────────────────────────────────────────────────────────┘
```

- Show 4 clean horizontal stat bars beside the featured vehicle stage.
- Separate secondary outline/ghost actions (`OPEN INSIDE`, `OPEN TRUNK`) from the filled primary button (`SPAWN VEHICLE`).

---

## 6. Banking (Clean SaaS Clarity)

```text
┌────── ╭──── stepped balance header (glow wash) ───────╮ ┐
│ BANK  │  จำนวนเงินธนาคาร                               │ │
│       │  9,000,000 $                      [Name] [X]   │ │
├───────┴────────────────────────────────────────────────┘ │
│  [  ฝากเงิน  ]  [  ถอนเงิน  ]  [  โอนเงิน  ]   <- 3 tabs │
│                                                          │
│  Amount: [ 30,000                                     ]  │
│  Presets: (1,500$) (2,500$) (5,000$) (ทั้งหมด)  [ยืนยัน] │
│                                                          │
│  ── Transaction History ───────────────────────────────  │
│   ● Deposit   Salary                      +$1,000 (grn)  │
│   ● Withdraw  ATM #04                     -$1,000 (red)  │
│   ● Transfer  To ID 42                    ×$1,000 (prp)  │
│                                                          │
│  [Cash in hand: $25,400] (bottom pill)                   │
└──────────────────────────────────────────────────────────┘
```

- Generous padding (`20–24px`), quiet hairline dividers, high numeric clarity.
- Strict semantic transaction colors: **green (`+`) deposit**, **red (`-`) withdraw**, **violet (`×`/transfer)**.
- Indicate active tab with bottom underline or top glow strip instead of boxing every button loudly.

---

## 7. Auto Farm / Working Progress

```text
┌──────── AUTO FARM ────────┐
│     ╭───(SVG ring)───╮    │
│    │   [3D Item Art]  │   │
│     ╰────────────────╯    │
│          18 / 100         │
│                           │
│  BONUS                    │
│  [□] [□] [□] [□] [□] [□]  │  <- 5–6 square slots w/ corner triangle
│  NAME x100                │     + xQty label
│                           │
│  PRESS [E] FOR START      │
└───────────────────────────┘
```

- Thick circular SVG progress ring (`stroke-width: 8–10px`, rounded linecap) around the centered item art.
- Single tight horizontal row of bonus drop slots with tiny corner triangles and bold `x100` badges.

---

## 8. Quick Menu, AllMenu, Settings & Radial Wheel

- **Dual-Pane Settings / Quick Menu:**
  - Narrow left icon-tab rail (`VOLUME`, `GENERAL`, `DISPLAY`, `KEYBINDS`).
  - Right pane with structured dark cards: `ON/OFF` pill toggles + **segmented tick sliders** (`0–100`, value aligned right in `tabular-nums`).
  - AllMenu hubs can include a compact `3-column` feature/event banner row above toggles.
- **12-Slice Radial Wheel:**
  - SVG donut wheel centered on viewport with `12` equal slices (`30°` each).
  - Hovered slice illuminates with accent fill/glow and subtle radial expand (`scale(1.04)`).
  - Center hole shows active context/quest counter (e.g. `04 / 15 QUEST`) + shortcut hint.

---

## 9. Scoreboard, Miniboard, Welfare, Battlepass, Friend Code & Chat Theme

- **Scoreboard / Miniboard:** Compact **5-item stat strip** (Total Players, Police, EMS, Mechanic, Ping/Event) with left `3px` accent bar and tabular countdown (`10:00`).
- **Battlepass:** Horizontal milestone track using **hexagonal tier nodes** (`locked` / `ready` / `claimed`) split cleanly across Free and Premium rows.
- **Friend Code / Referral:** Radar-ring centered card with a large copyable code pill (`[COPY]`) and compact milestone bar.
- **Chat Theme Customizer:** Live stacked nameplate preview cards so players see exact contrast and borders before equipping.

---

## 10. Citizen Registration (50/50 Split)

```text
┌─────────────── 50% ────────────────┬─────────────── 50% ────────────────┐
│                                    │  (1 เริ่มต้น)──(2 กรอกข้อมูล)──(3 ตรวจสอบ) │
│    [Custom Character Art / 3D]     │  First Name / Last Name            │
│                                    │  Date of Birth  |  Height          │
│           [SERVER LOGO]            │  [MALE]   [FEMALE]   [LGBTQ+]      │
│                                    │  [      CONFIRM & REGISTER      ]  │
└────────────────────────────────────┴────────────────────────────────────┘
```

- Keep step pills prominent (`active`, `done`, `upcoming`).
- Use large clickable selector cards for gender/origin options instead of cramped native `<select>` dropdowns.

---

## 11. Dead UI

- Center a clean focal emblem/icon over a crisp **horizontal ECG heartbeat SVG line** (pause infinite animation when hidden).
- Pair thin leader callouts to `TIME DEAD` (`04:59` tabular countdown) and segmented skull/status pips.
- Anchor bottom action hints with crisp hex or rounded keycaps: `[E] PRESS REVIVE`, `[X] PRESS CLEAR PED`, `[K] PRESS OVERLAY`.
- Keep surrounding viewport translucent so players retain awareness of ongoing RP.

---

## 12. Notify, Announce, ProgBar, TextUI & Loading Screen

- **TextUI:** Compact floating pill (`[E] เปิดตู้เซฟ`) with left keycap chip + short Thai verb.
- **ProgBar:** Bottom-center bar (`width: clamp(240px, 20vw, 360px)`), uppercase label left, `00%` / `0.0s` right, driven by `transform: scaleX(...)`.
- **Notify:** Stacked corner toasts (max 4 visible), left `3px` semantic stripe (`info` accent, `success` green, `warning` amber, `error` red), concise 1–2 lines, slide+fade via `transform`/`opacity`.
- **Announce / Alert (`REMOVE CAR`, `RESTART SERVER`):** Top-center banner with top luminous strip or skewed `-12deg` ribbon, optional 3D asset render, tabular countdown.
- **Loading Screen:** Full-bleed atmospheric scene/video with dark vignette gradient for text contrast, minimal bottom progress bar + `%`, target server logo, and `[SPACE]` mute toggle.
