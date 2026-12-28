# Turbo Highway 3D — v2 (UI redesign, vehicles, garage, power-ups, graphics)

This is your existing game, modified in place. The rendering engine (pseudo-3D canvas
highway), the road/sky/hills/props, traffic (car / auto-rickshaw / "HORN OK PLEASE" truck),
the chase mode and all original controls are kept. Everything added sits on top of that.

## Files in this ZIP

| File | What it is |
|---|---|
| `index.html` | The complete game — one self-contained file, no build step, no external assets, no CDN links, no image or audio files. |
| `index.backup-original.html` | Your original file, byte-for-byte, kept as the backup. |
| `README.md` | This file. |
| `screenshots/` | Reference screenshots of the new UI (menu, garage, gameplay). |

## How to run

1. Unzip the folder.
2. Double-click `index.html` (or drag it into Chrome / Edge / Firefox / Safari).

That is all — there are no imports, no asset paths and no dependencies to install
(the original was also a single file, so nothing was lost).

Optional: if you prefer a local server, run `python3 -m http.server` in the folder and
open `http://localhost:8000/`.

Progress (coins, cars, upgrades, power-up stock, records, graphics setting) is saved in
the browser's `localStorage` under the same key the old build used (`racing_game_save`),
so your coins, unlocked cars and high scores carry over. To wipe progress, open the
browser console and run `localStorage.removeItem('racing_game_save')`, then reload.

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
cooldown as a dark fill and the badge shows remaining seconds while active.

## Phase 5 — Graphics

* **Low / Medium / High** in Settings (menu → SETTINGS, or the pause screen).
  * Low — flat shading, no fog, no reflections, no particles, no colour grading, no glow.
  * Medium — horizon fog, colour grading + vignette, up to 40 particles, speed lines,
    moving clear-coat highlight, light screen shake.
  * High — everything above plus car reflections on the tarmac, neon glow shadows,
    up to 150 particles.
* PBR-style touches: gradient body shading with a specular clear-coat band that sweeps
  the paint, glass gradient + highlight, radial alloy wheels, ground contact shadows,
  brake-light glow, sun bloom, tail-light glow (High).
* Fog band at the horizon, warm/cool colour grade and vignette, screen shake, particles
  (coin sparkles, boost trails, crash sparks, shield pops, smash debris).

## v2.1 — power-up buttons moved to the side

The power-up buttons used to sit centred under the speedometer and covered the road and
the car. They now form a vertical column on the left edge (portrait phones: 2-column
block in the same corner). Nothing else changed.

## Phase 6 — Testing notes

Tested in headless Chromium (desktop 1280×800, tablet 900×600, phone landscape 844×390,
phone portrait 390×844) by scripted runs, checking the console for errors:

* No JavaScript errors in any run (page errors and console errors both monitored).
* Menu → garage → upgrade purchase (coins deducted, level up, stat bars update),
  locked car cannot be selected, unlock works, all 6 cars render.
* Adventure, High Traffic and Chase modes start; driving raises speed/score; gear shifts.
* Power-ups: pickup stores stock and does **not** activate; `usePower` starts the timer
  and cooldown and decrements stock; Repair restores hull; Magnet pulls coins in;
  Shield absorbs a crash; Super Boost smashes traffic.
* Crash without shield reduces hull, hull 0 ends the run; game-over screen shows
  score, coins earned, distance and top speed; records are saved.
* Quality levels, all four maps, pause/resume, driver colours and settings all work.

Known limits, stated plainly:

* **Crash model changed.** The old build ended the run on the first collision. Now a
  collision costs hull (about 35–120 depending on the vehicle hit, relative speed and
  Armor) and the run ends at hull 0. This is what makes Armor and Repair mean anything.
  Everything else about collisions (speed drop, no crash-through) is the same.
* The old `brakes` and `nitro` upgrade keys in an existing save are ignored; the new
  keys are `tires`, `suspension`, `turbo`, `armor`. Coins, cars, records survive.
* "Factory Run" and "Car Battle Royal" are still not playable — they show the same
  "not playable in this build" note, now via the mode cards.
* The two reference images you mentioned were not in the upload (only `index.html` was),
  so the UI follows the existing neon/arcade look rather than the references. Send them
  and the palette/layout can be matched.
* Tested in headless Chromium only — not on a physical phone or in Safari/Firefox.
