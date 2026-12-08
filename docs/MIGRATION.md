# Migration plan: prototype → Vite + TypeScript + Three.js

Work through the steps in order. Each step ends with: it builds, the smoke test passes, it matches
the reference (open both side by side), and a commit `migrate: step N — <name>`.

## 0. Repo setup
- `git init`, commit the handoff pack as-is (`chore: handoff from Claude Design prototype`).
- Scaffold Vite `vanilla-ts` in the repo root (keep `reference/` and `docs/`). Add `three` +
  `@types/three` at a current version, `vitest`, `@playwright/test`.
- Add `npm run e2e` that serves `dist/` and screenshots the title screen.
- Create the private GitHub repo and push (`gh repo create kopi-uncle --private --source . --push`).

## 1. Data + pure game logic (`src/game/`)
- Port ING, DRINKS, DIFF, LEVELS, CUSTS, all voice lines, POSES, ACTIONS, CHATS, SOLO, LOOKS to typed
  `data.ts`.
- Port `makeOrders`, `levelCfg`, `start`, `serve`, `resolve`, `advance`, `end`, the 100 ms `step`
  timer logic and rating maths into `rules.ts` / `state.ts` as pure functions over a state object.
- Unit tests: recipe matching ignores order but counts duplicates (Kopi Gao), tip threshold, endless
  time bonus + level ups, timeout path, queue cleared path.
- Done when: tests pass and a headless "bot" can play a shift via the API.

## 2. App shell + UI (no 3D yet)
- Stage scaling (portrait / compact / normal, aspect stretch), HUD pill, key dock, order card,
  title / pause / remap / game over overlays, drinks menu, design tokens from CLAUDE.md.
- Input: keyboard handling, remap with swap, localStorage, touch buttons (pointerdown).
- A flat placeholder where the 3D scene will go.
- Done when: a full shift is playable with the keyboard and on a phone-sized viewport.

## 3. Audio
- Port `chip()` into `audio/chip.ts` + `songs.ts`. Same melodies, chord maps, tempos, SFX.
- Unlock the AudioContext on the first gesture; mute persistence; tempo rush when time is low.
- Unit test the song builder (event counts per bar, loop length).

## 4. Pixel cup
- Port `cupLoop` into `ui/pixelCup.ts` as a class with `update(dt, state)` + `draw()`.
- Expose `layers` (id, colour, height) for the 3D cup to read.

## 5. Renderer, camera, lighting, post
- `renderer.ts`: WebGLRenderer, shadows, lite mode, dynamic resolution (keep the hysteresis numbers).
- `post/tiltShift.ts`: port both shader passes verbatim (ACES, grade with `warm`, sun glare, vignette).
- `lighting.ts`: day/golden presets + `applyLight(g)`, sky gradient texture, fog following camera.
- `camera.ts`: orbit/zoom/pan with mouse, touch pinch, keys, limits, look-up lift at low pitch.
- Note three.js API changes since r149: `outputEncoding` → `outputColorSpace`, `sRGBEncoding` →
  `SRGBColorSpace`, `ColorManagement.legacyMode` → `ColorManagement.enabled` (default true),
  light intensity units changed (physically correct lights are default since r155 — expect to retune
  intensities; match the reference by eye).

## 6. World
- `world/helpers.ts` (box/cyl/tex/material cache/`bake`/`atlasBox`), `hall.ts`, `ahHuatStall.ts`,
  `neighbourhood.ts` (HDB facade texture + landmarks).
- Keep the anti-z-fighting offsets and the static baking pass. Check `renderer.info.render.calls`.

## 7. People
- `voxelPerson.ts` (rig, LOOKS, face/torso atlas textures, setFace, fade), `queue.ts`, `uncle.ts`
  (poses, props, pour stream), `diners.ts`, `chatter.ts`, `counterCup.ts`, `steam.ts`.
- DOM overlays anchored to 3D (`ui/bubbles.ts`) updated every frame.

## 8. Wire everything together
- One `requestAnimationFrame` loop drives render + pixel cup; game logic ticks on a fixed step.
- Light-cycle and difficulty options move from Claude Design Tweaks into a small Settings panel
  (difficulty, hints on/off, tilt-shift on/off, light cycle cycle/day/golden + seconds, sound).

## 9. Parity check (definition of done for the migration)
- Side-by-side with the reference at 1280×720, 844×390 (phone landscape) and 390×844 (portrait):
  title, first order, pours, serve correct / wrong, walk-off, pause, game over, rotate 360°,
  zoom out to the skyline, golden hour.
- 60 fps on the Mac, ≥30 fps on a phone; no flicker while orbiting.
- Then tag `v1.0-migrated`.

## 10. After migration (separate PRs)
- Deploy: GitHub Pages or Vercel from `main`.
- PWA manifest + offline cache; consider Capacitor for app stores.
- See "Ideas parked" in GAME_DESIGN.md.
