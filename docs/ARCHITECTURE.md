# How the prototype works

Everything lives in `reference/kopi-uncle.dc.html`. Line numbers below refer to that file.

## File anatomy
| Lines | What |
|---|---|
| 1–30 | `<helmet>`: Google Fonts (Pixelify Sans, Nunito), CSS classes `.pill .card .rbtn .cta`, keyframes |
| 33–91 | 3D scene host div + DOM overlays anchored to 3D (chat bubbles, queue "…" bubbles, order card, uncle line, float text, level banner) |
| 92–133 | HUD pill (money, ★ rating, timer, queue, served, pause) + round buttons (sound, menu, remap) |
| 134–150 | 8-bit cup card (canvas 40×48) + camera buttons (⟲ ⟳ + − reset) |
| 151–229 | Drinks menu card, key dock (landscape row / portrait 4×2 grid + Throw/Serve) |
| 230–338 | Title, Pause, Remap-keys, Game-over overlays |
| 340 | `data-props` = Claude Design "Tweaks": difficulty, showHints, tiltShift, lightCycle, cycleSeconds |
| 342–418 | Static game data (see GAME_DESIGN.md) and initial `state` |
| 419–447 | Audio wiring: `syncAudio` (phase → song, tempo/rush), `sfx`, `toggleSound` |
| 448–492 | Lifecycle: resize → stage size (portrait 720×1260–1600, compact 960×540, normal 1280×720, width stretches to screen aspect), key listeners, 100 ms `step` tick, pixel-cup rAF loop |
| 496–621 | `static chip()` — chiptune engine: pulse waves (12.5/25/50 % duty via PeriodicWave), triangle bass, noise drums, 16th-note look-ahead scheduler, songs built from melody strings + chord maps, SFX |
| 622–660 | 3D mount/unmount; Three r149 loaded from jsDelivr on demand |
| 661–710 | `CHATS` (28 table conversations), `SOLO` (14 lines), `LOOKS` (per customer type: hair, sleeves, shirt pattern, glasses, moustache, carried item, backpack) |
| 711–1371 | `build3D()` — everything static in the world (details below) |
| 1372–1499 | Pixel cup: `cupLoop` draws the 8-bit cup each frame (pours, ice, grains, steam, serve/drain/enter animations) |
| 1500–1530 | Overlay positioning helpers, camera commands/keys, `slotPos` (queue positions) |
| 1531–1797 | `loop3D` — per-frame 3D update (details below) |
| 1802–2026 | Game logic: key handling, remap, `step` (timers), `addIng`, `serve`, `resolve`, `advance`, `end`, endless `levelCfg` |
| 2027–end | `renderVals()` — maps state to template bindings |

## build3D (static world)
- **Renderer**: WebGL, PCFSoft shadows, `ColorManagement.legacyMode = false`. `W.lite` for touch
  devices / ≤4 cores: lower shadow map, no MSAA, half the diners, smaller pixel-ratio cap.
- **Helpers**: `cm()` cached MeshStandardMaterial by colour; `box()/cyl()`; `vb()` voxel box in 0.062-unit
  voxels; `tex()` canvas textures; `atlasBox()` single-material boxes for heads/torsos.
- **Lighting**: hemisphere + directional sun + lilac fill; `W.LOOK` holds two presets (daylight vs
  golden hour) for sun colour/intensity/direction, sky, ground, fill, fog, sky gradient stops;
  `W.applyLight(g)` lerps between them.
- **Room**: tiled floor 26.8×20 (x −20.4…6.4, z −3.2…16.8), slab, grass, pavements, road, trees,
  back + right walls (hideable), windows.
- **Neighbourhood**: `bake(root)` merges a group into one vertex-coloured mesh. 17 HDB blocks with a
  32×12 px facade texture (`texBox` scales UVs per face so windows are uniform). Marina Bay water +
  promenade; Singapore Flyer (wheel baked separately so it can spin), Marina Bay Sands (stepped
  splayed legs + SkyPark), Gardens by the Bay (Supertrees + domes), CBD towers. Landmarks scaled 0.8.
- **Ah Huat's stall** (counter faces −x toward the queue): steel counter, glass cabinet with kaya toast,
  posts + "AH HUAT KOPI 亚发咖啡" sign, "KOPI & TEH" sign, back counter with urns (steam sources),
  stove + kettle, tins, cups, shelf, toaster, two hanging bulbs with point lights + glow sprites.
- **Neighbour stalls** on the back wall (Chicken Rice, Char Kway Teow, Nasi Lemak, Wanton Mee, Satay,
  Fishball Noodle), fridge, ceiling fans.
- **Tables**: generated staggered grid (~40), skipping the queue lane (segment (2.6,−0.6)→(−3.9,3.9)),
  the stall front and the exit path. Red/white tops, red/blue tapered stools or white chairs,
  kaya toast, kopi, tissue "chope" packets.
- **People**: `makePerson(cust, LOOKS[type])` builds a voxel rig: legs (pivot at hip), torso
  (pattern texture), arms with shoulder + elbow pivots and a `hand` group, head group with face
  texture (16×16 px in a 32×16 atlas), hair styles (neat, spiky, perm, baldSide, bun, hardhat, helmet,
  hijab), accessories. `setFace(P, mood, blink)` swaps face material; `fade(P, opacity)` clones
  materials per person.
- **Uncle**: same rig, singlet + towel + glasses + stubble, scaled 1.08, faces the customer turned
  toward camera. Props (sock, pitcher, tin, can, spoon, kettle, scoop) are voxel groups attached to a hand.
- **Counter cup**: glass + saucer + handle; 8 layer cylinders scaled each frame; ice cubes; steam.
- **Diners**: per table seat indices; diners near the stall stay animated (`P.anim`), the rest are
  baked into static geometry (heads stay separate so faces still change). Grouped per table in
  `W.tableGroups` for chatter.
- **Static baking pass** at the end merges every untextured, non-dynamic mesh (`userData.dyn` marks
  exclusions) into a few meshes bucketed by roughness/metalness/castShadow.
- **Post**: scene → HalfFloat MSAA target → horizontal blur pass → vertical blur + ACES + golden
  grade (`warm` uniform) + sun glare (`sunUv`, `sunAmt`) + vignette → screen. Blur strength depends
  on distance from a focus band that follows the front customer.
- **Camera**: orbit around a target (`W.goal` → smoothed `W.view`: yaw, pitch, dist, tx, ty, tz).
  Mouse drag rotates/tilts, right/middle/shift-drag pans, wheel zooms, two-finger pinch/pan on touch,
  arrow keys / + − / 0. Limits: pitch 0.1–1.45, dist 5–48, target clamped to the hall. When pitch is
  low, the look-at point lifts so the skyline comes into view.

## loop3D (every frame)
1. Resize / dynamic resolution (90-frame averages, hysteresis, cooldown) → renderer + post targets.
2. Camera smoothing, wall cut-away (hysteresis), fog follows camera distance, HDB occluder hiding.
3. Light cycle `g = smoothstep(0.5 − 0.5·cos(2πt/period))` → `applyLight`; bulb intensity follows.
4. Fans spin, Flyer wheel turns.
5. Queue: create/remove customer rigs for slots −1…6, walk to `slotPos`, face movement or 3/4 to
   camera, mood → face + arm poses (angry fist, happy arm up, impatient hands on hips), fade in/out.
6. Diners: blink, occasional happy, talking mouth flap, sip animation, head turns toward speaker.
7. Chatter: up to 3 (2 portrait) active conversations; pick an on-screen table every ~1.4–3.6 s;
   line duration `clamp(1.3 + len·0.055, 2.2, 5)` s; 16 s table cooldown; avoid repeating the last 12.
8. Uncle: face from `uMood`, arm angles eased toward `POSES[pose]`, prop shown in the right hand,
   pour stream from prop to the counter cup's liquid surface.
9. Counter cup mirrors `cupA.layers` heights (29 px = glass height), serve slide / dump shrink.
10. Steam particles; screen-space anchors for order card, uncle line, queue bubbles, chat bubbles
    (DOM `style.left/top` written directly every frame).
11. Render (post or direct).

## Game state machine
`phase`: `title → playing ⇄ paused → over → (title | playing)`.
`cupPhase`: `make → serve | dump → make` (set by `resolve`, reset by `advance`).
`step()` runs every 100 ms: decrements `timeLeft` and `patience`; patience 0 → `resolve('timeout')`;
time 0 → `end('Time up')`. In endless mode correct drinks add time and every 5 correct = level up.

## Audio
`chip()` returns `{ init, play(name), stop, hold, setRate, setMuted, sfx(kind) }`. Songs: `title`
(Rasa Sayang chorus+verse+chorus, 96 bpm, gentle) and `game` (Chan Mali Chan ×2 with echo/arpeggio,
Rasa Sayang chorus, 128 bpm joget pattern with kompang-style drums). Tempo ×1.2 when time is low; endless
mode speeds up per level. AudioContext unlocks on the first pointer/key event. Mute persists in
localStorage (`kopiUncle.mute`).
