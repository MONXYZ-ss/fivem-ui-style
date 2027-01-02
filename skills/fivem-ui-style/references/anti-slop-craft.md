# Anti-Slop Guide & Human Design Thinking

What separates a **human-crafted FiveM NUI** from **obvious AI slop** — and how to think deliberately before writing a single line of UI code.

---

## 1. AI Slop Tells vs Human-Crafted Replacements

Scan every design and diff against this table. If two or more slop tells appear, redesign before shipping.

| AI Slop Tell | Why It Looks Generated | Human-Crafted FiveM Replacement |
|---|---|---|
| Generic SaaS box (`bg-slate-900/90 rounded-2xl border-slate-700/50`) pasted center screen | Looks like an admin dashboard, not a game interface | Grounded dark matte panel with accent-tinted `1px` hairline, intentional silhouette, and GTA V sightline awareness |
| Rainbow/indigo-to-pink gradients on headings, borders, and every button | Screams default LLM styling | `90 / 8 / 2` budget: matte dark surface, quiet structural borders, **one** theme accent doing the talking |
| Full-screen `backdrop-blur-xl` frosted soup + stacked glowing shadows | Washes out game world, tanks CEF FPS, lacks focal point | Clean translucent dark fill (`0.88–0.92`), restrained blur (or none on large panels), single top-edge luminous strip |
| Identical rounded-square icon boxes (`bg-blue-500/20 rounded-lg p-2`) repeated for every stat | Monotonous, zero hierarchy | Vary container by meaning: SVG radial ring for live `%`, diamond/hex for focal badge, bare crisp icon in dense rows |
| Unicode emojis (`🔥`, `💎`, `✨`, `⚡`, `💰`, `🚗`) as UI icons | Breaks visual cohesion across fonts and looks cheap | Uniform-stroke SVG icons (`1.5–1.75px` stroke, consistent size) or clean rendered game item images |
| Wordy marketing copy (`"Welcome to the Advanced Garage System — manage vehicles seamlessly!"`) | No real player reads paragraphs in RP | Terse in-world labels: `GARAGE` / `คลังรถ` / `ABC 123` / `STORED` / `[SPAWN]` |
| Cookie-cutter 3-column bento cards with filler sparklines & fake tags | Decorative noise with no gameplay job | Show only decisions the player actually makes right now (equip, craft, spawn, transfer, close) |
| Same modal shell copy-pasted across CarHUD, Banking, Dead UI, and Crafting | Feels templated and soulless | Keep shared *DNA* (theme, fonts, keycaps, hairlines), vary *silhouette* (3-wing HUD, stepped header, diamond stage, ECG line) |
| Everything at medium brightness & medium font weight | Flat eye path; player hunts for the number | Extreme contrast in scale & tone: huge crisp value (`000`, `9,000,000`) beside quiet `10–11px` muted label |
| Uniform padding/margins ignoring game rhythm | Wastes screen space or clips at `720p` | Tight data grouping inside sections, generous breathing room around focal hero stages, edge-anchored safe margins |
| Idle bouncing/pulsing animations on buttons & icons | Distracts during RP and wastes frame budget | Still by default; crisp `140ms` `transform`/`opacity` response on hover, press, open, and state change |
| Same flat `#0f172a` or `backdrop-blur-xl` background pasted on every screen | Ignores gameplay visibility and makes every module feel identical | Choose **viewport backdrop + panel material** deliberately per screen (`transparent`/`scrim`/`vignette`/`scene-media` + `matte`/`glass`/`wash`/`grid`/`dots`/`stripe`/`radar-ring`) |
| Box-in-box-in-box (`rounded-2xl` → `rounded-xl` → `rounded-lg`, all bordered) | Classic nested SaaS card soup | Max 1 outer container; divide inside with **fading `1px` hairlines** and **recessed L2 wells** (`rgba(3,5,8,0.60)` + inset shadow) |
| `transform: scale(var(--ui-scale))` on whole modals | Blurs text and softens `1px` borders in CEF | Pixel-sharp `clamp()` font sizes + `min()`/`vw`/`vh` dimensions |
| Corny AI sci-fi filler (`// MK-II`, `SYSTEM // ONLINE`, `OUTPUT //`, `PROTOCOL`) | Instant LLM giveaway | Real terse RP labels (`CRAFTING`, `โต๊ะคราฟต์`, `อัตราสำเร็จ`, `ABC 123`) |
| Weak scale contrast (`18px` title / `14px` body, uniform `gap: 16px`) | Flat eye path; feels templated | **≥ 2.2–2.5×** hero-to-body ratio + asymmetric gaps (`4px` / `10px` / `28px`) |
| **Muddy tinted panel fill** (washing whole panel into brown/orange/olive `#3b2010`) | Looks cheap, dirty, and low-contrast | Keep L1 **neutral rich obsidian/graphite** (`#0B0E13`–`#12151B`); spend theme color ONLY on crisp hairlines, active bar, & 1 CTA |
| **Solid-color active grid tile** (whole box filled orange/brown/blue blob) | Heavy, noisy, overwhelms the vehicle/item PNG | Keep active tile dark L3 raised + **`1px` crisp accent border + top/bottom thin indicator** |
| **Candy gradient pill CTA** (`border-radius: 999px` glossy orange/blue gradient) | Looks like a 2018 mobile gacha / web template | Crisp **`4–6px` architectural button**, flat solid accent + `1px` specular top edge + `[E]` keycap |
| **Floating ungrounded PNG leaking past panel edge** | Stickers pasted on bare wall with zero depth | Contain inside `overflow: hidden` safe stage + **elliptical contact shadow + subtle floor spotlight/pedestal + faint hairline bay mark** |
| **Mismatched gauges (`72` bigger than `88`) & numberless stat bars** | Broken visual balance; unreadable at a glance | Identical ring diameters + uniform `stroke-width` + **right-aligned `tabular-nums` values** on every stat bar |
| **Hard-sliced bottom row in scroll grid** | Looks broken / cut off mid-car | Add **`mask-image: linear-gradient(to bottom, #000 84%, transparent)`** + quiet scrollbar |
| **Weak lowercase header (`main garage`) & clashing coral heart emoji** | Zero typographic conviction; cheap icon mismatch | Strong uppercase EN / crisp TH title hierarchy + uniform monochrome SVG icons (`currentColor`, accent only when active) |
| Unaligned `1px` ticks, wobbly digits, clipped Thai tone marks | Immediately breaks perceived craft | `tabular-nums` + fixed `ch` widths, crisp optical alignment, `line-height: 1.45+` on Thai pills/buttons/tabs |

---

## 2. How to Run the Design Thinking Gate (3 Worked Examples)

Always reason through **Context → Silhouette → 90/8/2 Budget → Typography/Data → Human Craft Touch** *before* coding. Notice how three screens in the **same server** use the **same design DNA** yet feel purposefully crafted for different moments:

### Example A — Vehicle CarHUD
- **Context & Sightlines:** High-speed driving (`0.2s` glance). Center road, minimap bottom-left, and chat top-left must stay completely clear.
- **Silhouette:** Low, wide 3-wing polygonal cockpit tucked at `bottom: 2.5vh` (left Speed/Fuel, center triangular car silhouette + icon states, right Gear/RPM/Damage). No modal box!
- **Background:** `transparent` viewport backdrop + `matte` dark wings (keeps road crystal clear and zero blur cost while driving).
- **90 / 8 / 2 Budget:** Dark matte translucent wings (`90%`), faint hairline dividers & muted `KM/H` / `FUEL` ticks (`8%`), active accent only on the RPM peak/gear indicator and seatbelt/damage warning (`2%`).
- **Typography & Data:** Giant `tabular-nums` `000` (`min-width: 3ch`) with whisper-quiet uppercase `SPEED` / `KM/H`. No Thai sentences while driving.
- **Human Craft Touch:** Crisp glowing corner bracket flanking the wings + tiny monochrome icons that flip amber/red only when a state actually demands attention (seatbelt off, lights off at night, engine low).

### Example B — Crafting Table
- **Context & Sightlines:** Safe standing interaction (`2–5s` scanning). Player wants to answer one question immediately: *"Do I have enough materials to craft this?"*
- **Silhouette:** 3-column stage (left selectable recipe list, center hero focal stage, right ingredient checklist + action CTA).
- **Background:** `scrim` viewport backdrop + `wash` modal shell with `radar-ring` behind the center diamond stage and clean `matte` side panes.
- **90 / 8 / 2 Budget:** Quiet dark list & checklist panes (`90%`), faint concentric radar rings & hairline dividers (`8%`), accent on selected recipe + guarantee bar + primary `CRAFT` button (`2%`), semantic red (`#E02424`) strictly on missing `[have/need]` pills.
- **Typography & Data:** `CRAFTING` uppercase EN header + concise TH recipe names (`เสื้อเกราะกันกระสุน`), `tabular-nums` ratios `[4/5]` so deficits jump out in one scan.
- **Human Craft Touch:** Center item suspended inside a **45° rotated diamond frame** backed by 2 faint CSS radar rings — empty space feels engineered instead of empty.

### Example C — Banking Dashboard
- **Context & Sightlines:** Calm menu task (`5–10s` focused reading). Trust, calm accuracy, and fast preset transfers matter more than sci-fi flair.
- **Silhouette:** Clean rounded SaaS-clarity modal (`14px`) with a **stepped/notched top balance header** separating the hero bank balance from profile/close chips.
- **Background:** `scrim` viewport backdrop + `wash` balance header transitioning into a calm `matte` body (zero distracting grid/stripe behind money rows).
- **90 / 8 / 2 Budget:** Matte dark card with generous `20–24px` breathing room (`90%`), quiet row hairlines & muted timestamps (`8%`), single luminous top-left gradient wash + active tab underline (`2%`). Strict semantic ledger colors: green `+` deposit, red `-` withdraw, violet `×` transfer.
- **Typography & Data:** Huge tabular balance (`9,000,000 $`) paired with crisp `IBM Plex Sans Thai` labels (`ฝากเงิน`, `ถอนเงิน`, `โอนเงิน`, `ทั้งหมด`).
- **Human Craft Touch:** Subtle cash-in-hand pill anchored bottom-left so players verify both balances without switching tabs.

---

## 3. Common Red Flags During Self-Critique

Stop and revise before answering if you catch yourself thinking or emitting any of these:
- *"I'll just wrap this in a dark rounded Tailwind card with a nice purple-blue gradient."* → Stop. Pick a deliberate screen silhouette and `90/8/2` color budget.
- *"Let's add glowing shadows on every slot/item card so it looks futuristic."* → Stop. Glow loses all meaning when repeated 30 times. Reserve glow for hover, selected, and primary CTA.
- *"A quick emoji icon will look friendly here."* → Stop. Replace with crisp uniform SVG icon.
- *"I'll add a cool welcome subtitle and extra stats row to fill the space."* → Stop. Leave intentional negative space or faint radar rings; cut filler copy.
- *"I can just hardcode `top: 640px; left: 1520px`."* → Stop. Anchor relative to viewport edges with safe margins and `clamp()`.
- *"The user only asked for a small edit, so I'll skip thinking about hierarchy."* → Stop. Small edits are how visual inconsistency creeps into a server UI.
