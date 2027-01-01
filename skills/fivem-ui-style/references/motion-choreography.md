# Motion Choreography — Game-UI Animation Guide

Real game UIs feel **snappy, weighted, and alive** — never sluggish web fades and never distracting `animate-bounce` / `animate-pulse` slop. Plan motion **per screen** inside the mandatory `DESIGN BRIEF` before writing code.

---

## 1. Motion Tokens (`:root`)

```css
:root {
  /* Game-tuned curves (fast launch, crisp settle — never linear or mushy ease) */
  --ease-in-ui: cubic-bezier(0.16, 1, 0.3, 1);    /* arrive: quick punch, silky stop */
  --ease-out-ui: cubic-bezier(0.4, 0, 1, 1);      /* leave: ~30% faster than arrive */
  --ease-press: cubic-bezier(0.2, 0, 0, 1);       /* tactile button/keycap click */

  /* Snappy RP timings (players open/close menus constantly!) */
  --dur-micro: 90ms;   /* press, keycap down, gear pop */
  --dur-fast: 140ms;   /* hover, row select, tab underline */
  --dur-enter: 200ms;  /* panel / modal arrival */
  --dur-exit: 130ms;   /* panel / modal close */
  --dur-data: 240ms;   /* stat bar scaleX, radial ring fill, toast progress */
}
```

---

## 2. Screen-Specific Motion Signatures (Vary Feel by Job!)

Never slap the same generic `fadeIn` on every screen. Match physics to what the player is doing:

| Screen | Enter / Exit | Interaction & Data Feedback | Idle / Live State |
|---|---|---|---|
| **Crafting Bench** | Panel rises `10px → 0` + fades (`200ms`); exits faster (`130ms`) | First 6 recipe rows stagger `25ms` (`rowIn`); selected diamond pops `scale(0.92 → 1)`; quantity digit ticks; missing-mat craft click runs horizontal `matShake` (`±4px`, `220ms`) | Radar dashed ring rotates slowly (`18s linear infinite`) **ONLY while crafting is active** |
| **CarHUD** | Left/right wings slide inward from `±16px` (`200ms`); center car rises `10px` on enter vehicle | Gear change micro-pop (`scale(1.18 → 1)`, `110ms`); RPM segments flip cleanly; fuel bar scales smoothly via `scaleX()` | Still while parked/cruising; no idle glow blink |
| **Banking** | Calm lift `12px → 0` (`200ms`) | Sliding active tab indicator (`transform: translateX`); new ledger row slides down (`-8px → 0`) + brief color settle; balance bumps subtly on confirm | Completely still |
| **Garage** | Modal lift `10px → 0` (`200ms`) | Vehicle switch cross-fades hero (`translateX(12px → 0)`, `180ms`); 4 stat bars stagger `40ms` apart via `scaleX()` (`240ms`); spawn button presses down `1px` | Completely still |
| **Inventory / Hotbar** | Quick `130ms` snap (`scale(0.97 → 1)` centered) | Dragged item lifts `scale(1.06)`; valid drop slot shifts border cleanly; hotbar select pops top strip | Completely still |
| **Radial / Quick Menu** | Donut expands `scale(0.90 → 1)` (`140ms`) | Hovered slice expands outward `scale(1.04)` + crisp label reveal (`90ms`) | Completely still |
| **Notify / TextUI / ProgBar** | Toast slides from edge (`translateX(18px → 0)`); TextUI unfolds from keycap (`-10px → 0`) | Toast timer bar & ProgBar drain strictly via `transform: scaleX()` | Zero pulsing |
| **Dead UI** | Vignette fades in calmly (`260ms`) | Countdown digits swap cleanly (`tabular-nums`); keycap press feedback | Single ECG `stroke-dashoffset` sweep (pause immediately on hide/revive) |

---

## 3. Hard Motion Banlist (Zero Slop)

- **NO `transition: all ...`** — always list exact GPU properties (`transform, opacity` or `border-color, background-color`).
- **NO animating layout properties** (`width`, `height`, `top`, `left`, `margin`, `padding`, `border-width`, `filter`, or `box-shadow` in loops).
- **NO idle `animate-bounce`, `animate-pulse`, or breathing neon glows** on static buttons, menus, or icons.
- **NO slow web entrances (`> 320ms`)** on menus players open 50 times per session.
- **NO runaway stagger** — cap stagger to the **first 6 visible items** (`<= 150ms` total delay), never `i * 60ms` on a 30-item inventory!
- **Always pause/unmount** keyframes when a screen hides (`display: none` or unmount) so FiveM CEF spends `0.00ms` when closed.
- **Always include `@media (prefers-reduced-motion: reduce)`** fallback disabling non-essential motion.

---

## 4. GPU-Only Copy-Paste Keyframes

```css
/* Panel arrival & quick exit */
@keyframes uiEnter {
  from { opacity: 0; transform: translate3d(0, 10px, 0) scale(0.985); }
  to   { opacity: 1; transform: translate3d(0, 0, 0) scale(1); }
}
@keyframes uiExit {
  from { opacity: 1; transform: translate3d(0, 0, 0) scale(1); }
  to   { opacity: 0; transform: translate3d(0, 6px, 0) scale(0.99); }
}

/* Staggered row reveal (apply --i: 0..5 only!) */
@keyframes rowIn {
  from { opacity: 0; transform: translate3d(-6px, 0, 0); }
  to   { opacity: 1; transform: translate3d(0, 0, 0); }
}
.row-anim {
  animation: rowIn var(--dur-enter) var(--ease-in-ui) both;
  animation-delay: calc(min(var(--i, 0), 5) * 25ms);
}

/* CarHUD wing arrival */
@keyframes wingInL { from { opacity: 0; transform: translate3d(-18px, 0, 0); } to { opacity: 1; transform: translate3d(0, 0, 0); } }
@keyframes wingInR { from { opacity: 0; transform: translate3d(18px, 0, 0); }  to { opacity: 1; transform: translate3d(0, 0, 0); } }

/* Crisp focal / value pop (gear change, recipe switch, qty tick) */
@keyframes valuePop {
  0%   { transform: scale(1.16); opacity: 0.75; }
  100% { transform: scale(1); opacity: 1; }
}

/* Missing-material / invalid-action micro-shake (trigger by re-adding class) */
@keyframes matShake {
  0%, 100% { transform: translate3d(0, 0, 0); }
  22%      { transform: translate3d(-4px, 0, 0); }
  55%      { transform: translate3d(4px, 0, 0); }
  80%      { transform: translate3d(-2px, 0, 0); }
}

/* Active-only crafting radar spin */
@keyframes radarSpin {
  to { transform: rotate(360deg); }
}
.is-crafting .ring-dashed { animation: radarSpin 18s linear infinite; }

/* ECG sweep (Dead UI only — remove/unmount when alive) */
@keyframes ecgSweep {
  from { stroke-dashoffset: 320; }
  to   { stroke-dashoffset: 0; }
}

/* Reduced motion safety */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

### Triggering One-Shot Animations Cleanly in JS
```js
function replay(el, cls) {
  el.classList.remove(cls);
  void el.offsetWidth; // flush only on user click/event, never in a frame loop
  el.classList.add(cls);
}
```

*(Note: Keep animations `0` on `text-shadow` / `box-shadow` and never call `replay()` inside a 60fps tick — only on discrete state transitions like gear change, recipe click, or failed craft.)*
