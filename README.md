# Turbo Highway 3D — v2 (UI redesign, vehicles, garage, power-ups, graphics.

## Controls (unchanged)

| Action | Keyboard | Touch |
|---|---|---|
| Steer | ← → / A D | ◀ ▶ buttons |
| Accelerate / brake | ↑ / ↓ (W / S) | GAS / BRAKE |
| Nitro tank (hold) | Space | NOS |
| Gear up / down | Shift / Ctrl | G+ / G− |
| Fire missile (chase mode) | F or Enter | FIRE |
| Power-up 1–5 | 1 Nitro · 2 Shield · 3 Magnet · 4 Repair · 5 Super Boost | power-up buttons on the left edge |
| Pause | P or Esc | II button (top right) |

## Phase 1 — UI redesign

* New loading screen, main menu, garage, car selection, upgrade panel, driver style,
  high scores, settings, pause and result screens — all rebuilt in a bright arcade style
  (animated striped backdrop, gradient hero card, mode cards, SVG power-up icons).
* The menu shows your current car on a live canvas with its name and ability.
* HUD: score / coins / map on the left, speed + gear + nitro tank in the centre,
  hull bar + pause on the right. The power-up buttons sit in a vertical column on the
  **left edge** so the middle of the road stays clear while you drive (on a portrait
  phone they wrap into a 2-column block in the same corner).
* Responsive: the stage is the largest 5:3 box that fits the screen. Layouts adapt at
  820 px, 560 px and 560 px-height breakpoints; touch controls scale with `vmin`.
  On a portrait phone the stage sits centred with a "rotate to landscape" hint.
* Animations: menu reveal, hover/active states, mode-card lift, power-up pulse.

## Phase 2 — Vehicles (6 cars)

Each car has its own body proportions (width/height), wheel radius and spoke count,
wing style (none / ducktail / big wing / lip / double-deck track wing), paint and trim,
plus its own stats and a working ability.

| # | Car | Price | Top speed | Ability |
|---|---|---|---|---|
| 0 | Street Racer | free | 120 | **Slipstream** — nitro tank refills 40% faster |
| 1 | Neon Phantom | 500 | 150 | **Coin Magnet** — coins are worth +40% and pull in from further away |
| 2 | Hyper Beast | 1200 | 190 | **Overdrive** — every power-up lasts 30% longer |
| 3 | Cyber Truck | 2500 | 220 | **Iron Hide** — +25 hull and 30% less crash damage |
| 4 | Vayu GT | 4200 | 260 | **Aero Grip** — 25% sharper steering, less speed lost in curves |
| 5 | Rudra R | 6500 | 300 | **Afterburner** — Nitro and Super Boost push 25% harder |

Unlocking: pick a car in the garage and press **UNLOCK** (coins are deducted, the car is
stored in the save). Selection: the same button becomes **SELECT**.

## Phase 3 — Garage upgrades

Five upgrades, five levels each, priced per level (`base × (level+1)`), bought per car.

| Upgrade | Cost per level (L0→L5) | What it changes in gameplay |
|---|---|---|
| Engine | 320 · 640 · 960 · 1280 · 1600 | Top speed +4% per level, acceleration +6 per level |
| Tires | 280 · 560 · 840 · 1120 · 1400 | Steering rate 1.70 → 2.45 |
| Suspension | 260 · 520 · 780 · 1040 · 1300 | Less speed lost uphill (up to −45%) and at the road edge |
| Turbo | 300 · 600 · 900 · 1200 · 1500 | Nitro tank 100 → 160, stronger nitro thrust, slower drain |
| Armor | 340 · 680 · 1020 · 1360 · 1700 | Crash damage −8% per level, up to −40% |

Stat previews: every upgrade row shows the exact next-level change (e.g.
"Top speed 120 → 125 km/h"). Hover or tap a row and the performance bars show a green
"→ next" segment for the stat that upgrade affects.

## Phase 4 — Abilities and power-ups

Power-ups spawn on the road, are **collected into stock** (saved in localStorage, shown
in the garage as "POWER-UP STOCK" and on the HUD badge) and **only fire when you press
their button or key 1–5**. Nothing auto-activates.

| Power-up | Key | Duration | Cooldown | Effect |
|---|---|---|---|---|
| Nitro | 1 | 4 s | 9 s | Thrust burst (+35% top speed, strong acceleration) |
| Shield | 2 | 8 s | 12 s | Absorbs one crash; the car takes no damage and the shield ends |
| Magnet | 3 | 10 s | 12 s | Pulls every coin within ~150 m into your lane |
| Repair | 4 | instant | 10 s | Restores hull to 100% |
| Super Boost | 5 | 6 s | 20 s | ~2× top speed and smashes through traffic (+150 score each) |

Cooldown starts when you activate the power-up; the button shows the remaining
cooldown as a dark fill and the badge shows remaining seconds while active
