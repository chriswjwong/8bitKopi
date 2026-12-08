# Kopi Uncle — notes for Claude Code

A Singapore kopitiam drink-making game. You are Ah Huat, the kopi uncle. Customers queue at the
stall, shout an order in Singlish ("Uncle, Kopi C one!"), you press ingredient keys to build the
drink in the cup, then serve before their patience runs out. Voxel 3D world, 8-bit UI touches,
chiptune Singapore folk music.

This repo starts as a **migration**: the whole game currently lives in one prototype file,
`reference/kopi-uncle.dc.html` (~2,200 lines, built in Claude Design). The job is to rebuild it as a
proper Vite + TypeScript + Three.js project **with the same behaviour and look**, then keep growing it.

Read these before changing anything:
- `docs/MIGRATION.md` — the step-by-step plan and the definition of done for each step.
- `docs/ARCHITECTURE.md` — how the prototype works, system by system, with line numbers.
- `docs/GAME_DESIGN.md` — rules, data tables, controls, audio, visual style.
- `docs/style-refs/` — the visual targets the owner picked (03 is the main one).

## Running the reference prototype
```bash
cd reference && python3 -m http.server 8765
# open http://localhost:8765/kopi-uncle.dc.html  (needs internet: React from unpkg, Three r149 from jsDelivr)
```
`support.js` is the Claude Design runtime that turns the `.dc.html` template + `class Component` into
React. It is **not** part of the target project — only needed to run the reference.

## Target stack
- Vite + TypeScript (strict), `three` pinned to a current version as an npm dependency (no CDN).
- No UI framework required. Prefer plain TS + DOM for the HUD, or a tiny one (Preact) if state
  syncing gets painful. Do not add React just because the prototype used it.
- Web Audio for music/SFX (no audio files needed — everything is synthesized).
- Vitest for pure logic (orders, scoring, recipe matching, chiptune sequencing).
- Playwright for a smoke test that boots the game and screenshots title + gameplay.

## Commands (once scaffolded)
```bash
npm install
npm run dev        # vite dev server
npm run build      # production bundle in dist/
npm run test       # vitest
npm run e2e        # playwright smoke test
```

## Proposed layout
```
src/
  main.ts                 boot: create game, mount UI, start loops
  game/                   pure logic, no DOM/Three (unit-tested)
    data.ts               ING, DRINKS, DIFF, LEVELS, CUSTS, lines, POSES, CHATS, SOLO
    state.ts              game state shape + reducer-style actions
    rules.ts              makeOrders, serve/resolve, advance, endless levelCfg, scoring, rating
    input.ts              key bindings, remap, localStorage persistence
  render/                 Three.js
    renderer.ts           WebGLRenderer, resize, dynamic resolution, post pipeline
    post/tiltShift.ts     2-pass blur + ACES + golden grade + sun glare shader
    lighting.ts           sun/hemi/fill, day <-> golden-hour cycle, sky gradient, fog
    camera.ts             orbit/zoom/pan, inputs (mouse, touch pinch, keys), wall cut-away, HDB hiding
    world/
      helpers.ts          box/cyl/tex helpers, material cache, bake() mesh merging, atlasBox
      hall.ts             floor, walls, neighbour stalls, fans, tables & stools (table grid)
      ahHuatStall.ts      counter, cabinet, urns, tins, signs, bulbs
      neighbourhood.ts    HDB blocks (facade texture) + Marina Bay landmarks + bay/promenade
    people/
      voxelPerson.ts      makePerson(), LOOKS, face/torso pixel textures, setFace, fade
      queue.ts            customer queue movement + mood poses
      diners.ts           seated diners (animated near stall, baked far away)
      uncle.ts            uncle rig, arm poses from POSES, props, pour stream
      chatter.ts          table conversation scheduler
    counterCup.ts         3D glass on the counter, mirrors the pixel cup
    steam.ts              particles
  ui/
    hud.ts, dock.ts, orderCard.ts, overlays.ts (title/pause/over/controls), bubbles.ts
    pixelCup.ts           40x48 canvas 8-bit cup animation (source of truth for fill levels)
    styles.css            design tokens below
  audio/
    chip.ts               Web Audio chiptune engine + SFX (pulse waves, noise, scheduler)
    songs.ts              Rasa Sayang / Chan Mali Chan melodies + chord maps
tests/                    vitest + playwright
reference/                untouched prototype (do not edit; it is the behaviour spec)
docs/
```

## Rules of the road
- **Behaviour parity first.** Until MIGRATION step 9 is done, match the prototype exactly
  (numbers, timings, colours, camera framing, text). Put improvements in a separate commit/PR.
- `reference/` is read-only. When unsure how something should behave, run the prototype.
- Keep `src/game/` free of DOM and Three imports so it stays testable.
- Commit after every migration step with a message like `migrate: step 4 — voxel people`.
- Run `npm run build` and the smoke test before each commit.
- Target 60 fps on an M-series MacBook and ≥30 fps on a mid-range phone. Watch
  `renderer.info.render.calls` — the prototype got ~640 draw calls per frame after baking; don't regress.

## Gotchas already learned (keep these!)
- **Colour management**: the prototype sets `THREE.ColorManagement.legacyMode = false` (r149 API).
  Without it everything looks washed out. In current three.js this is the default
  (`ColorManagement.enabled = true`) — keep linear workflow and sRGB output.
- **Tone mapping happens in the post shader**, not the renderer, when tilt-shift is on (the scene
  renders to a HalfFloat target). With post off, the renderer uses ACESFilmic.
- **Z-fighting**: the floor plane sits at y=0 and the slab top at y=-0.02 on purpose. Sign faces sit
  3.5 cm proud of their boards, windows 4 cm off the wall. Don't make surfaces coplanar.
- **Draw calls**: static untextured meshes are merged into a few vertex-coloured meshes (`bake`).
  Heads/torsos use a single "atlas box" material (front face = face/pattern texture, other faces
  sample a flat colour region) so each is one draw call, not six.
- **Dynamic resolution** has hysteresis + cooldown; changing pixel ratio every few frames causes
  visible popping while the camera moves.
- **Walls and HDB blocks** hide when they sit between camera and shop (with hysteresis).
- **Speech bubbles / order card** are DOM elements positioned every frame from projected 3D points
  (not just on React renders) so they don't lag the camera.
- The pixel cup (`cupA` state) is the single source of truth for fill levels; the 3D counter cup
  reads from it. A finished drink fills to 23/29 px (≈4/5) split evenly over the recipe length.
- Golden-hour sun moves with the light cycle, so shadows creep slowly — expected, not a bug.

## Design tokens (UI)
- Fonts: `Pixelify Sans` (titles, numbers), `Nunito` 800–900 (body, key letters). Key caps are white
  Nunito 900 on `#2d2a26` rounded badges for legibility.
- Colours: ink `#2d2a26`, muted `#8a7470`, card `#fffdf8`, chip bg `#f6efe9`, primary green
  `#2d6a5a` (dark `#1f4d41`), red `#d8392b`, gold `#e8b23a`, star `#f2b52a`.
- Shapes: pills (999px), cards 22–28px radius, chunky inset bottom shadow on buttons
  (`inset 0 -6px 0 <darker>`), soft drop shadow `0 5px 0 rgba(60,40,40,.16), 0 14px 34px rgba(50,25,35,.22)`.

## Owner preferences
- Owner: Chris (Singapore). Keep the Singlish voice warm and funny, never mean-spirited or
  stereotyping. Characters are original — don't copy assets or characters from the reference games
  in `docs/style-refs`; match the *style* only.
- Music is arranged from public-domain folk tunes (Rasa Sayang, Chan Mali Chan). Don't add
  copyrighted songs.
