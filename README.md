# NetGameX 2048 Sprint (Phaser 3 + Vite + TypeScript)

High‑end 2048 sprint prototype with a clean scene flow, runtime balance config, mock rewarded ads, and a premium “Midnight Glass” UI. Runs with zero external assets (Graphics/Text only).

## Tech Stack
- Phaser 3 (game engine)
- Vite (dev/build)
- TypeScript (strict)
- Vitest (engine unit tests)

## Quick Start

```bash
npm install
npm run dev
```

## Scripts
```bash
npm run dev      # start Vite dev server
npm run build    # build to dist/
npm run preview  # preview dist/ locally
npm run test     # run engine unit tests
```

## Project Structure
```
game/
  assets/               # optional art/audio (served as /assets/*)
  docs/                 # runtime config and specs (served as /docs/*)
src/
  ads/                  # rewarded ad interface + mock provider
  config/               # balance loader
  game/engine/          # pure 2048 engine
  scenes/               # Boot/Preload/Menu/Play/Result
  storage/              # localStorage helpers
  telemetry/            # telemetry stub
  ui/                   # BoardView + UI components
```

## Runtime Config (Balance)
- Loaded at runtime from `/docs/BALANCE.json` (served by Vite from `game/docs`).
- No gameplay constants are hard‑coded; tunables live in balance.
- Optional UI theme fields are backward‑compatible (defaults in code).

## Scene Flow
Boot → Preload → Menu → Play → Result

## Gameplay Notes
- 2048 engine is pure and testable (move/merge/spawn/undo/hasMoves).
- Undo uses a capped history and consumes `undoRemaining`.
- Rewarded ad is abstracted behind an interface and uses a mock provider by default.
- Telemetry logs to console only when enabled in balance.

## Assets
The game runs without external assets. If you add assets under `game/assets`, they are available via `/assets/*`.

## Notes
- Vite `publicDir` is set to `game/`.
- Local storage keys: `bestScore`, `bestMaxTile`, `settings.soundOn`.
