# Kopi Uncle 8-bit

A Singapore kopitiam drink-making game: voxel 3D hawker centre, golden-hour lighting, chiptune
Rasa Sayang, and a queue of very impatient customers.

## What's in this folder
| Path | What |
|---|---|
| `CLAUDE.md` | Start here (Claude Code reads it automatically): goals, target stack, layout, gotchas |
| `docs/MIGRATION.md` | Step-by-step plan to rebuild the prototype as a Vite + TypeScript project |
| `docs/ARCHITECTURE.md` | How the current prototype works, with line numbers |
| `docs/GAME_DESIGN.md` | Rules, data tables, controls, screens, audio, visual style |
| `docs/style-refs/` | Visual reference images (style targets only; don't copy their assets) |
| `reference/` | The working prototype exported from Claude Design (read-only spec) |

## Play the prototype
```bash
cd reference
python3 -m http.server 8765
```
Open http://localhost:8765/kopi-uncle.dc.html (needs internet for React and Three.js from CDNs).

## Start the migration in Claude Code
```bash
cd "<this folder>"
git init && git add -A && git commit -m "chore: handoff from Claude Design prototype"
claude
```
Then ask: *"Read CLAUDE.md and docs/MIGRATION.md, then do step 0."* Continue one step at a time.
