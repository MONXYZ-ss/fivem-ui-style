# Gold-Standard Reference UIs (Zero-Slop Anchors)

Study these three complete HTML+CSS references **before writing any FiveM NUI**. Notice what makes them look human-crafted instead of AI slop:
- **Zero box-in-box-in-box** — zones split by **surface tone shifts + fading `1px` hairlines + whitespace**, not nested bordered rectangles.
- **True 3-level surface ladder** — L1 panel (`#0B0D11`) → L2 recessed well (`rgba(2,4,7,0.58)` + inset shadow) → L3 raised control (`#161B22` + `1px` top specular highlight).
- **Zero `transform: scale()`** — crisp `1px` borders and sharp Thai text across `720p`–`21:9` via `clamp()` and `min()`.
- **Monumental scale ratios** — `60px` speed / `44px` balance / `26px` modal title against `10px` tracked labels and `13px` Thai copy.
- **Max 2 subtle glows** per screen — never neon box-shadow soup.

---

## Reference 1: Crafting Workbench (`monochrome` — Architectural Sharp, `grid` + `radar-ring`)

*Background pair:* `scrim` backdrop + `matte` obsidian panel + faint `grid` inside focal chamber only + concentric `radar-ring` + corner L-brackets.

```html
<!doctype html>
<html lang="th" data-theme="monochrome">
<head>
<meta charset="UTF-8" />
<style>
  :root {
    --font-display: "Chakra Petch", "Rajdhani", "Kanit", system-ui, sans-serif;
    --font-body: "IBM Plex Sans Thai", "Noto Sans Thai", system-ui, sans-serif;
    --font-mono: "JetBrains Mono", ui-monospace, monospace;
    --bg-scrim: rgba(4, 6, 9, 0.56);
    --bg-panel: rgba(11, 13, 17, 0.94);
    --bg-well: rgba(3, 4, 7, 0.62);
    --bg-raised: #171b22;
    --hairline: rgba(255, 255, 255, 0.08);
    --hairline-strong: rgba(255, 255, 255, 0.22);
    --specular: inset 0 1px 0 rgba(255, 255, 255, 0.08);
    --well-inset: inset 0 2px 10px rgba(0, 0, 0, 0.52), inset 0 1px 0 rgba(255, 255, 255, 0.03);
    --accent: #f4f4f5;
    --accent-fg: #0b0d11;
    --ok: #34d399;
    --bad: #e02424;
    --text-1: #f8fafc;
    --text-2: rgba(248, 250, 252, 0.68);
    --text-3: rgba(248, 250, 252, 0.40);
  }
  *, *::before, *::after { box-sizing: border-box; margin: 0; }
  html, body {
    width: 100%; height: 100%; overflow: hidden;
    background: transparent; color: var(--text-1);
    font-family: var(--font-body); user-select: none;
  }
  .scrim {
    position: fixed; inset: 0; display: grid; place-items: center;
    background: var(--bg-scrim); padding: 24px;
  }
  .bench {
    position: relative; width: min(1040px, 94vw); height: min(560px, 84vh);
    display: grid; grid-template-rows: auto 1fr auto;
    background: var(--bg-panel);
    border: 1px solid var(--hairline-strong);
    border-radius: 3px;
    box-shadow: 0 32px 80px rgba(0, 0, 0, 0.68), var(--specular);
  }
  /* Corner registration ticks */
  .bench::before, .bench::after {
    content: ""; position: absolute; width: 12px; height: 12px; pointer-events: none;
    border-color: var(--accent); border-style: solid;
  }
  .bench::before { top: -1px; left: -1px; border-width: 2px 0 0 2px; }
  .bench::after  { bottom: -1px; right: -1px; border-width: 0 2px 2px 0; }

  .bench-head {
    display: flex; align-items: flex-end; justify-content: space-between;
    padding: 20px 28px 16px;
    border-bottom: 1px solid var(--hairline);
  }
  .eyebrow {
    font-family: var(--font-display); font-size: 10px; font-weight: 600;
    letter-spacing: 0.2em; text-transform: uppercase; color: var(--text-3);
    margin-bottom: 3px;
  }
  .bench-title {
    font-family: var(--font-display); font-size: clamp(22px, 2vw, 28px);
    font-weight: 700; letter-spacing: 0.04em; line-height: 1.1;
  }
  .bench-sub { font-size: 13px; color: var(--text-2); line-height: 1.45; margin-left: 12px; }
  .head-left { display: flex; align-items: baseline; flex-wrap: wrap; }
  .tabs { display: flex; gap: 20px; }
  .tab {
    background: none; border: 0; color: var(--text-3); cursor: pointer;
    font-family: var(--font-body); font-size: 13px; font-weight: 500;
    line-height: 1.45; padding: 4px 0 8px; position: relative;
  }
  .tab.is-on { color: var(--text-1); }
  .tab.is-on::after {
    content: ""; position: absolute; left: 0; right: 0; bottom: -17px;
    height: 2px; background: var(--accent);
  }

  /* Main 3-zone grid separated ONLY by 1px hairlines (zero nested card borders) */
  .bench-grid {
    display: grid; grid-template-columns: 270px 1fr 290px; min-height: 0;
  }
  .col-list {
    border-right: 1px solid var(--hairline);
    padding: 12px 0; overflow-y: auto;
  }
  .recipe {
    width: 100%; display: grid; grid-template-columns: 22px 42px 1fr auto;
    align-items: center; gap: 12px; padding: 11px 20px;
    background: transparent; border: 0; border-left: 2px solid transparent;
    color: inherit; text-align: left; cursor: pointer;
    transition: background 140ms, border-color 140ms;
  }
  .recipe:hover { background: rgba(255, 255, 255, 0.03); }
  .recipe.is-on {
    background: linear-gradient(90deg, rgba(255, 255, 255, 0.075), transparent 85%);
    border-left-color: var(--accent);
  }
  .idx { font-family: var(--font-mono); font-size: 10px; color: var(--text-3); }
  .thumb {
    position: relative; width: 42px; height: 42px; display: grid; place-items: center;
    background: var(--bg-well); box-shadow: var(--well-inset); border-radius: 2px;
  }
  .thumb[data-tier="rare"]::after {
    content: ""; position: absolute; top: 0; right: 0; width: 10px; height: 10px;
    background: var(--accent); clip-path: polygon(100% 0, 0 0, 100% 100%);
  }
  .r-name { font-size: 13px; font-weight: 500; line-height: 1.45; }
  .r-cat { font-family: var(--font-display); font-size: 10px; letter-spacing: 0.1em; color: var(--text-3); }
  .r-time { font-family: var(--font-mono); font-variant-numeric: tabular-nums; font-size: 11px; color: var(--text-2); }

  /* Center monumental focal chamber with faint grid + radar rings */
  .col-stage {
    position: relative; display: grid; place-items: center;
    background-image:
      linear-gradient(rgba(255, 255, 255, 0.024) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255, 255, 255, 0.024) 1px, transparent 1px);
    background-size: 32px 32px;
    padding: 24px;
  }
  .ring {
    position: absolute; border-radius: 50%; border: 1px solid rgba(255, 255, 255, 0.055);
    pointer-events: none;
  }
  .ring.a { width: 196px; height: 196px; }
  .ring.b { width: 276px; height: 276px; border-style: dashed; opacity: 0.7; }
  .stage-core { position: relative; z-index: 1; display: grid; justify-items: center; gap: 22px; }
  .diamond {
    width: 116px; height: 116px; transform: rotate(45deg);
    display: grid; place-items: center;
    background: var(--bg-well);
    border: 1px solid var(--hairline-strong);
    box-shadow: var(--well-inset), 0 0 36px rgba(255, 255, 255, 0.06);
  }
  .diamond > * { transform: rotate(-45deg); }
  .stage-meta { text-align: center; display: grid; gap: 4px; }
  .stage-title { font-size: 20px; font-weight: 600; line-height: 1.4; }
  .chance-row {
    width: 240px; display: grid; gap: 6px;
  }
  .chance-labels { display: flex; justify-content: space-between; font-size: 11px; color: var(--text-2); }
  .track {
    height: 4px; background: var(--bg-well); box-shadow: var(--well-inset); overflow: hidden;
  }
  .track > i { display: block; height: 100%; background: var(--accent); transform-origin: left; transform: scaleX(0.85); }

  /* Right material ledger (rows divided by fading hairlines, NO pill soup) */
  .col-mats {
    border-left: 1px solid var(--hairline);
    padding: 20px 24px; display: flex; flex-direction: column; gap: 18px;
  }
  .mat-row {
    display: grid; grid-template-columns: 36px 1fr auto; align-items: center; gap: 12px;
    padding: 10px 0;
    border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  }
  .mat-well {
    width: 36px; height: 36px; display: grid; place-items: center;
    background: var(--bg-well); box-shadow: var(--well-inset); border-radius: 2px;
  }
  .mat-name { font-size: 13px; line-height: 1.45; }
  .mat-qty {
    font-family: var(--font-mono); font-variant-numeric: tabular-nums;
    font-size: 12px; font-weight: 600; padding: 3px 8px; border-radius: 2px;
  }
  .mat-qty.is-ok  { color: var(--ok); background: rgba(52, 211, 153, 0.10); }
  .mat-qty.is-bad { color: #ffffff; background: var(--bad); }

  .qty-bar {
    margin-top: auto; display: flex; align-items: center; justify-content: space-between;
    background: var(--bg-well); box-shadow: var(--well-inset); padding: 6px;
  }
  .qty-btn {
    width: 32px; height: 32px; border: 0; border-radius: 2px;
    background: var(--bg-raised); box-shadow: var(--specular);
    color: var(--text-1); font-size: 16px; cursor: pointer;
  }
  .qty-val { font-family: var(--font-mono); font-variant-numeric: tabular-nums; font-size: 15px; font-weight: 600; min-width: 3ch; text-align: center; }

  .bench-foot {
    display: flex; align-items: center; justify-content: space-between;
    padding: 14px 24px; border-top: 1px solid var(--hairline);
    background: rgba(5, 7, 10, 0.55);
  }
  .hint { display: inline-flex; align-items: center; gap: 8px; font-size: 12px; color: var(--text-2); }
  .key {
    font-family: var(--font-display); font-size: 11px; font-weight: 700;
    padding: 3px 8px; border-radius: 2px; line-height: 1.25;
    background: var(--bg-raised); color: var(--text-1);
    border: 1px solid var(--hairline-strong);
    box-shadow: 0 2px 0 rgba(0, 0, 0, 0.55);
  }
  .key--bad { background: var(--bad); border-color: rgba(255, 255, 255, 0.25); color: #fff; }
  .btn-primary {
    display: inline-flex; align-items: center; gap: 10px;
    padding: 10px 26px; border: 0; border-radius: 2px; cursor: pointer;
    background: var(--accent); color: var(--accent-fg);
    font-family: var(--font-body); font-size: 14px; font-weight: 600; line-height: 1.45;
    box-shadow: 0 0 22px rgba(255, 255, 255, 0.14);
    transition: transform 110ms, opacity 140ms;
  }
  .btn-primary:active { transform: translateY(1px); }
  .btn-primary .key { background: var(--accent-fg); color: var(--accent); border-color: transparent; box-shadow: none; }
</style>
</head>
<body>
  <div class="scrim">
    <section class="bench" aria-label="Crafting Bench">
      <header class="bench-head">
        <div>
          <div class="eyebrow">WORKBENCH</div>
          <div class="head-left">
            <h1 class="bench-title">CRAFTING</h1>
            <span class="bench-sub">โต๊ะคราฟต์อุปกรณ์</span>
          </div>
        </div>
        <nav class="tabs">
          <button class="tab is-on" type="button">ทั้งหมด</button>
          <button class="tab" type="button">อุปกรณ์</button>
          <button class="tab" type="button">ป้องกัน</button>
        </nav>
      </header>

      <div class="bench-grid">
        <aside class="col-list">
          <button class="recipe is-on" type="button">
            <span class="idx">01</span>
            <span class="thumb" data-tier="rare">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
            </span>
            <span><div class="r-name">เกราะกันกระสุน Lv.2</div><div class="r-cat">PROTECTION</div></span>
            <span class="r-time">00:25</span>
          </button>
          <button class="recipe" type="button">
            <span class="idx">02</span>
            <span class="thumb">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/></svg>
            </span>
            <span><div class="r-name">กล่องซ่อมเครื่องยนต์</div><div class="r-cat">UTILITY</div></span>
            <span class="r-time">00:18</span>
          </button>
          <button class="recipe" type="button">
            <span class="idx">03</span>
            <span class="thumb">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><rect x="3" y="11" width="18" height="10" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
            </span>
            <span><div class="r-name">ชุดสะเดาะกุญแจ</div><div class="r-cat">TOOL</div></span>
            <span class="r-time">00:12</span>
          </button>
        </aside>

        <main class="col-stage">
          <div class="ring a"></div>
          <div class="ring b"></div>
          <div class="stage-core">
            <div class="diamond">
              <!-- Replace with <img src="nui://.../item.png" width="64" height="64" draggable="false" /> -->
              <svg width="42" height="42" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
            </div>
            <div class="stage-meta">
              <div class="eyebrow">GRADE II</div>
              <div class="stage-title">เกราะกันกระสุน Lv.2</div>
            </div>
            <div class="chance-row">
              <div class="chance-labels"><span>อัตราสำเร็จ</span><span style="font-family:var(--font-mono);font-variant-numeric:tabular-nums">85%</span></div>
              <div class="track"><i></i></div>
            </div>
          </div>
        </main>

        <aside class="col-mats">
          <div>
            <div class="eyebrow">REQUIREMENTS</div>
            <div style="font-size:15px;font-weight:600;line-height:1.45">วัตถุดิบที่ต้องใช้</div>
          </div>
          <div>
            <div class="mat-row">
              <span class="mat-well"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><polygon points="12 2 22 8.5 22 15.5 12 22 2 15.5 2 8.5 12 2"/></svg></span>
              <span class="mat-name">แผ่นเคฟลาร์</span>
              <span class="mat-qty is-bad">2 / 3</span>
            </div>
            <div class="mat-row">
              <span class="mat-well"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><rect x="4" y="4" width="16" height="16" rx="1"/></svg></span>
              <span class="mat-name">เศษเหล็ก</span>
              <span class="mat-qty is-ok">14 / 6</span>
            </div>
            <div class="mat-row">
              <span class="mat-well"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="12" cy="12" r="7"/></svg></span>
              <span class="mat-name">ด้ายเสริมแรง</span>
              <span class="mat-qty is-ok">8 / 4</span>
            </div>
          </div>
          <div class="qty-bar">
            <button class="qty-btn" type="button">−</button>
            <span class="qty-val">1</span>
            <button class="qty-btn" type="button">+</button>
          </div>
        </aside>
      </div>

      <footer class="bench-foot">
        <span class="hint"><span class="key key--bad">ESC</span> ปิดหน้าต่าง</span>
        <button class="btn-primary" type="button"><span class="key">E</span> เริ่มคราฟต์ (00:25)</button>
      </footer>
    </section>
  </div>
</body>
</html>
```

---

## Reference 2: CarHUD (`cyan` — Zero-Box 3-Wing Cockpit)

*Background pair:* `transparent` backdrop + `matte` chamfered wings (road stays crystal clear, zero blur cost while driving).

```css
/* Core geometry & typography only — anchor at bottom-center, pointer-events: none */
.carhud {
  position: fixed; left: 50%; bottom: 2.8vh; transform: translateX(-50%);
  display: grid; grid-template-columns: 168px 76px 168px; align-items: end; gap: 6px;
  pointer-events: none; user-select: none;
}
.wing {
  padding: 12px 16px;
  background: rgba(10, 14, 19, 0.88);
  border-top: 2px solid rgba(255, 255, 255, 0.14);
}
.wing--left  { clip-path: polygon(0 0, 100% 0, 92% 100%, 0 100%); text-align: right; }
.wing--right { clip-path: polygon(0 0, 100% 0, 100% 100%, 8% 100%); text-align: left; }
.speed-num {
  font-family: "Chakra Petch", sans-serif; font-size: 56px; font-weight: 700;
  line-height: 0.92; font-variant-numeric: tabular-nums; min-width: 3ch;
  color: #f8fafc; letter-spacing: -0.02em;
}
.speed-num .zero { color: rgba(248, 250, 252, 0.22); } /* dim leading zeros: 000 -> 142 */
.unit { font-size: 10px; font-weight: 600; letter-spacing: 0.22em; color: rgba(248, 250, 252, 0.45); }
.gear { font-family: "Chakra Petch", sans-serif; font-size: 38px; font-weight: 700; line-height: 1; color: #00e5ff; }
.seg-track {
  display: grid; grid-template-columns: repeat(12, 1fr); gap: 2px; height: 5px; margin-top: 8px;
}
.seg-track i { background: rgba(255, 255, 255, 0.12); transform: skewX(-18deg); }
.seg-track i.on { background: #00e5ff; }
.seg-track i.red { background: #e02424; }
.core-car {
  display: grid; justify-items: center; gap: 6px; padding: 8px 6px 6px;
  background: rgba(10, 14, 19, 0.88);
  clip-path: polygon(50% 0, 100% 34%, 100% 100%, 0 100%, 0 34%);
}
.car-flags { display: flex; gap: 7px; color: rgba(248, 250, 252, 0.30); }
.car-flags .is-warn { color: #f59e0b; }
.car-flags .is-on   { color: #00e5ff; }
```

*Notice:* Leading zeros dimmed (`<span class="zero">0</span>84`), `56px` speed vs `10px` unit (**5.6:1 ratio!**), segmented skewed RPM ticks, zero wrapper box, zero blur, zero idle pulse!

---

## Reference 3: Banking Header Pattern (`violet` — Stepped Balance Contour)

*Background pair:* `scrim` backdrop + `wash` stepped balance header transitioning smoothly into a quiet `matte` body (zero grids/stripes behind financial digits).

```css
.bank {
  width: min(680px, 92vw); overflow: hidden; border-radius: 12px;
  background: rgba(14, 13, 22, 0.94);
  border: 1px solid rgba(255, 255, 255, 0.09);
  box-shadow: 0 32px 72px rgba(0, 0, 0, 0.64), inset 0 1px 0 rgba(255, 255, 255, 0.07);
}
.bank-top {
  display: grid; grid-template-columns: 1fr auto; align-items: end;
  padding: 28px 28px 22px;
  background: radial-gradient(ellipse 85% 95% at 15% 0%, rgba(139, 92, 246, 0.22), transparent 68%);
  border-bottom: 1px solid rgba(255, 255, 255, 0.07);
}
.bank-bal {
  font-family: "Chakra Petch", sans-serif; font-size: clamp(36px, 4vw, 48px);
  font-weight: 700; line-height: 1; font-variant-numeric: tabular-nums;
  letter-spacing: -0.02em; color: #f8fafc;
}
.bank-tabs { display: flex; gap: 28px; padding: 0 28px; border-bottom: 1px solid rgba(255, 255, 255, 0.07); }
.bank-tab {
  position: relative; padding: 14px 0; background: none; border: 0;
  font-size: 13px; font-weight: 500; line-height: 1.45; color: rgba(248, 250, 252, 0.45); cursor: pointer;
}
.bank-tab.is-on { color: #f8fafc; }
.bank-tab.is-on::after {
  content: ""; position: absolute; left: 0; right: 0; bottom: -1px; height: 2px; background: #a855f7;
}
.tx-row {
  display: grid; grid-template-columns: 1fr auto; padding: 12px 28px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.045); font-size: 13px;
}
.tx-in  { color: #34d399; font-family: var(--font-mono); font-variant-numeric: tabular-nums; }
.tx-out { color: #f87171; font-family: var(--font-mono); font-variant-numeric: tabular-nums; }
.tx-mv  { color: #c084fc; font-family: var(--font-mono); font-variant-numeric: tabular-nums; }
```

*Notice:* Calm typography-driven hierarchy (`48px` balance vs `13px` labels — **3.7:1 ratio**), hairline rows instead of boxed cards, quiet single accent wash ONLY on the balance header, zero glowing boxes!

---

## Reference 4: Vehicle Garage Bay (`obsidian` + Amber Accent — Grounded PNG Stage, Zero Mud)

*Key anti-slop rules shown here:* Neutral obsidian L1 (`#0C0E12`, **never muddy brown `#3b2010`**), `mask-image` scroll fade on the fleet grid, dark L3 active tile with crisp `1px` amber rim (**never a solid brown blob**), **grounded PNG stage** (`overflow: hidden` + contact shadow ellipse + subtle floor spotlight so cars never float or leak outside the panel!), **equal-size** fuel/engine rings, **numeric `tabular-nums` stat bars**, clickable recessed `เปิดในรถ` / `เปิดท้ายรถ` wells, and crisp `4px` primary button with `[E]` keycap (**never a candy gradient pill**).

```css
.garage-shell {
  width: min(1080px, 94vw);
  height: min(610px, 86vh);
  display: grid;
  grid-template-columns: 1.18fr 410px;
  background: rgba(12, 14, 18, 0.94);          /* neutral obsidian — NOT muddy tinted brown */
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 6px;
  overflow: hidden;                             /* never let vehicle PNG poke outside panel */
  box-shadow: 0 36px 90px rgba(0, 0, 0, 0.72), inset 0 1px 0 rgba(255, 255, 255, 0.08);
}

/* Scrollable fleet grid with clean bottom fade mask (never hard-slice bottom cars) */
.fleet-scroll {
  overflow-y: auto;
  padding: 4px 20px 28px;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 10px;
  align-content: start;
  -webkit-mask-image: linear-gradient(to bottom, #000 84%, transparent 100%);
  mask-image: linear-gradient(to bottom, #000 84%, transparent 100%);
}
.veh-tile {
  position: relative; display: grid; gap: 6px; padding: 10px;
  background: rgba(4, 6, 9, 0.56);
  box-shadow: inset 0 2px 10px rgba(0, 0, 0, 0.48);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 4px; text-align: left; cursor: pointer;
}
/* Active tile stays DARK — razor 1px accent rim + subtle 2px top accent (no solid brown blob!) */
.veh-tile.is-active {
  background: #171a20;
  border-color: rgba(245, 158, 11, 0.78);
  box-shadow: inset 0 2px 0 #f59e0b, inset 0 1px 0 rgba(255, 255, 255, 0.08);
}
.veh-tile img { width: 100%; aspect-ratio: 16 / 9; object-fit: contain; pointer-events: none; }

/* Right showcase bay: grounded floor shadow + soft overhead spotlight (zero sticker look!) */
.bay-stage {
  position: relative; overflow: hidden;
  display: grid; place-items: center; min-height: 220px; padding: 16px 24px 28px;
  background: radial-gradient(ellipse 68% 48% at 50% 68%, rgba(245, 158, 11, 0.10), transparent 72%);
}
.bay-stage::after {
  content: ""; position: absolute; bottom: 26px; left: 50%; transform: translateX(-50%);
  width: 72%; height: 22px; border-radius: 50%;
  background: radial-gradient(ellipse at center, rgba(0, 0, 0, 0.82) 0%, transparent 72%);
  pointer-events: none;
}
.bay-stage img { position: relative; z-index: 1; width: 100%; max-height: 180px; object-fit: contain; }

/* Equal-size gauges (72 & 88 match identically!) + stat rows with tabular numbers */
.gauge-pair { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }
.gauge { width: 76px; height: 76px; display: grid; place-items: center; position: relative; }
.stat-line {
  display: grid; grid-template-columns: 64px 1fr 28px; align-items: center; gap: 10px;
  font-size: 12px; line-height: 1.45;
}
.stat-line b { text-align: right; font-family: var(--font-mono); font-variant-numeric: tabular-nums; }

/* Architectural primary button (4px radius + [E] keycap — NEVER a glossy candy pill!) */
.btn-spawn {
  display: inline-flex; align-items: center; justify-content: center; gap: 10px;
  padding: 11px 22px; border: 0; border-radius: 4px; cursor: pointer;
  background: #f59e0b; color: #0b0d11; font-weight: 700; font-size: 14px; line-height: 1.45;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.35);
}
```
