# Kopi Uncle — game design

## Core loop
1. A customer reaches the counter and says an order ("Boss, Teh C ah."). Patience bar starts draining.
2. Press ingredient keys to add to the cup (max 6 ingredients). Order doesn't matter, counts do.
3. Space serves. Correct → paid (+20¢ tip if served with >60% patience), happy customer, uncle cheers.
   Wrong → no pay, angry customer. Patience runs out → customer walks off.
4. Shift ends when the timer hits 0 or the queue is cleared.

## Ingredients (default keys)
| Key | Id | Name | Colour |
|---|---|---|---|
| Q | kopi | Kopi (coffee) | #3a2214 |
| W | teh | Teh (tea) | #9a4e22 |
| E | susu | Condensed Milk | #f0dfae |
| R | c | Evaporated Milk | #f7f2e6 |
| A | gula | Sugar | #ffffff |
| S | air | Hot Water | #cfe3ea |
| D | ais | Ice | #dff2fa |
| F | milo | Milo | #5b3a24 |
Space = serve, Backspace = throw away, Esc = pause, M = sound. All remappable (stored in
localStorage `kopiUncle.keys`); clashing keys swap.

## Drinks (price in cents)
Kopi = kopi+susu 140 · Kopi O = kopi+gula 120 · Kopi C = kopi+c+gula 150 · Kopi O Kosong = kopi 110 ·
Teh = teh+susu 140 · Teh O = teh+gula 120 · Teh C = teh+c+gula 150 · Milo = milo+susu+air 180 ·
Kopi Peng = kopi+susu+ais 180 · Teh Peng = teh+susu+ais 180 · Teh C Kosong = teh+c 140 ·
Milo Peng = milo+susu+ais 200 · Kopi Gao = kopi+kopi+susu 160 · Kopi Po = kopi+susu+air 140 ·
Cham = kopi+teh+susu 160.
The menu shown is the first N drinks for the difficulty.

## Shifts
| Id | Label | Time | Orders | Patience | Menu |
|---|---|---|---|---|---|
| easy | Kopi Break | 120 s | 10 | 26 s | 8 |
| lunch | Lunch Rush | 120 s | 18 | 18 s | 12 |
| peak | Peak Hour | 100 s | 25 | 13 s | 15 |
| endless | Unlimited | 40 s start | rolling | 22 s → min 6 s | 6 → 15 |
Endless: each correct drink adds `max(2.5, 8 − 0.75(level−1))` s, +1.5 s if fast, +streak bonus
(up to 3 s); level = 1 + floor(correct/5); best run saved in localStorage `kopiUncle.best`.
Levels: Morning Kopi, Office Break, Lunch Crowd, Lunch Rush, Peak Hour, Hawker Hell, Uncle Overload.
Rating shown in the HUD: `(5·correct + 10) / (served + 2)`.

## Customers
Auntie Lim (perm, floral blouse, handbag) · Ah Pek Koh (bald, singlet, shorts, newspaper) ·
Mr Tan from office (shirt + tie, glasses, phone) · Sec 3 boy (spiky hair, school uniform, backpack) ·
Ah Ma (bun, samfu, cane) · Ah Beng (orange spiky hair, shades, gold chain) · Site worker Bala
(hard hat, hi-vis vest, moustache) · Nurse Siti (tudung, nurse uniform) · Delivery rider (helmet,
delivery box) · Uncle Raju (white hair + moustache).
Moods: neutral, impatient (<40% patience), happy (served right), angry (wrong / walked off).

## Voice lines
Order lines, customer happy/angry/timeout lines, uncle OK/bad/timeout lines are in the data tables
(lines 388–394 of the reference). Table chatter: 28 multi-speaker conversations + 14 solo lines
(lines 661–696). Keep the Singlish natural and affectionate.

## Screens
Title (shift picker, keys, music toggle, camera help, start) · HUD pill · drinks menu (toggle) ·
8-bit cup card · camera buttons · key dock · order card beside the front customer · pause ·
remap keys · game over (stats + uncle quote).
Layouts: landscape 1280×720 (stretches wider on wide screens), compact landscape 960×540 for phones
held sideways, portrait 720×1260–1600 (scene on top, 4×2 key grid + Throw/Serve below).

## Visual style
- Target: `docs/style-refs/03-voxel-kopitiam-target-style.jpg` — voxel characters, isometric-ish
  orbit camera, warm tilt-shift diorama, crowded kopitiam with red/white tables and plastic stools.
- Light cycles between white daylight and golden hour (default 90 s, Tweak `lightCycle`
  cycle/day/golden). Golden hour = low orange sun, long shadows, lilac shadow tint, sun glare.
- Neighbourhood: pastel HDB slabs with laundry poles; Marina Bay skyline (Flyer, MBS, Supertrees).
- UI: white rounded pills/cards, Pixelify Sans + Nunito, dark key-cap badges.

## Audio
Chiptune arrangements of public-domain folk songs Rasa Sayang (title) and Chan Mali Chan
(gameplay medley), joget bass + kompang-style percussion. SFX: per-ingredient blips, coin, tip,
wrong buzzer, walk-off wah-wah, dump whoosh, level-up arpeggio, win/lose jingles, countdown ticks.

## Ideas parked for after the migration
Save progress / unlocks, more stalls to run, leaderboards, a proper settings menu (replacing Claude
Design Tweaks), PWA install + offline, Capacitor app builds, haptics on mobile, accessibility pass
(screen-reader labels for the order, reduced-motion mode), the "miniature city" follow-camera mode.
