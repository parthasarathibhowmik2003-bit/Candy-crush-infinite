direct link: https://profound-empanada-158bc1.netlify.app/

# Infinite Color Crush
Endless match-3 in plain HTML/CSS/JS. No build step, no backend, works offline.

## Run
Unzip and double-click `index.html` (or serve the folder: `python3 -m http.server`).

## Structure
- `index.html` – layout, HUD, menu
- `css/style.css` – responsive navy/purple arcade theme
- `js/score.js` – `Config` (all tuning), BigInt `ScoreManager`, `formatScore`, milestones
- `js/save.js` – `SaveManager` (validated localStorage, BigInt as strings)
- `js/audio.js` – `AudioManager` (Web Audio sfx + music loop)
- `js/game.js` – engine: board, matching, gravity/cascades, obstacles, powers, difficulty director, canvas renderer, input, UI

Scripts are classic (not ES modules) so the game runs straight from `file://`.

## Features
8×8 board, 6 colours with distinct shapes; swap/revert, cascades, uncapped combo multipliers, 4-match Lightning gem, 5+-match Rainbow gem, multi-match bonus, auto-shuffle; BigInt score (K…Dc, then scientific); milestones at 1K/10K/100K/1M/1B/1T then every ×1000 (temporary ×2); stone blocks and ice; Hammer, Bomb, Lightning, Rainbow, Double Score powers; difficulty director with recovery windows and Frenzy events; save/restore run; achievements; pause/restart/settings; touch, mouse, keyboard.

## Known limitations
Only 2 of 12 obstacle types and 5 of 12 power-ups are implemented; cosmetic unlocks are not included; no automated test suite.
