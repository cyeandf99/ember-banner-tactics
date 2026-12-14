# Ember Banner Tactics

An original turn-based tactics game for the make.fun "best turn-based tactics
game" bounty. Static files under `game/` — open `game/index.html` in desktop
Chrome, no network needed. Keyboard + mouse.

## How to play
- Command 4 heroes — **Knight, Archer, Mage, Healer** — through 3 battles:
  Dawn Meadow, River of Embers, and The Ember Keep (boss: the Ember Warlord).
- Units act once per round in **speed order** (turn-order bar at the top).
- On a hero's turn click a **blue tile** to move, then a **red foe** to attack
  (or attack without moving). The Healer clicks a **green ally** to heal 10 HP.
- Terrain matters: forest/ruins +2 defence, hills +1 defence and +1 attack,
  rivers/lava/walls are impassable, bridges are chokepoints. Movement costs
  vary by terrain (Dijkstra range preview with path dots).
- Archers shoot range 2-3, mages splash neighbours for 3, defenders
  counter-attack at half strength, 10% critical hits, damage numbers,
  particles, WebAudio sound effects (M to mute).
- Enemy AI advances over terrain, picks attack tiles and focus-fires the
  weakest hero. Heroes earn XP, level up (+attack/+health), and carry
  progress between battles. Win by defeating every foe; lose if all heroes fall.
- Keys: arrows/WASD + Enter, Space = wait, H = help, M = mute, R = restart.
  Undo-move button included.

## Entry layout
- `main.ts` (Node 22) copies `game/` + `screenshots/` to `/output` and writes
  `dossier.json` via the vendored `vendor/makefun-game.ts` (kit copy, unchanged).
- Local check: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
- Serve locally: `node serve.ts` then open http://localhost:8080
- Screenshots are real headless-Chrome renders of deterministic `?shot=` states.
