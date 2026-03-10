# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Browser-based game project. Single self-contained file: `space_shooter.html` — no build step, no server required. Open directly in any browser.

## Architecture: space_shooter.html

### State machine
`state` global: `'setup'` → `'play'` → `'dead'` → `'setup'` (loop).

- **`'setup'`**: startup screen — player picks resolution and ship before playing
- **`'play'`**: main game loop
- **`'dead'`**: game over overlay; SPACE returns to `'setup'`

### Mutable canvas dimensions
`let W, H` — set by resolution choice in `applySetupAndStart()`. `seedBackground()` must be called after changing W/H to re-seed stars and nebulae. All game logic references W/H dynamically.

### Difficulty system (DIFFICULTIES object + selectedDiff)
Three options (Z/X/C on setup screen): `easy`, `normal`, `hard`. Each defines `enemySpeedMult`, `fireRateMult`, `playerHpBonus`. Applied in `spawnEnemy()` to enemy `vx` and `fireTimer`, and in `startGame()` to `player.maxHp`.

### Resolution options (RESOLUTIONS array)
- 900×550 Standard, 1280×720 HD, Fullscreen (window.innerWidth × window.innerHeight + `canvas.requestFullscreen()`)

### Ship system (SHIPS object)
Three ships selectable on startup screen (Q/W/E keys):
- **VIPER**: speed=6.5, maxHp=2, hue=80, sleek swept-wing polygon
- **FALCON**: speed=4.0, maxHp=3, hue=190, standard diamond (default)
- **TITAN**: speed=2.5, maxHp=5, hue=240, wide blocky polygon

`startGame()` reads `selectedShip` and applies ship stats to the `player` object. `drawShip(x, y, w, h, hue, style, flip)` branches on `style` ('viper'/'falcon'/'titan') for distinct polygon shapes.

### Player HP vs Lives
- `player.lives` — displayed as ♥ symbols top-right; decrements when HP reaches 0
- `player.hp` / `player.maxHp` — per-life HP bar; resets to maxHp on life loss
- All ships start with 3 lives; maxHp varies by ship

### Active powerup system
`player.pw` object: `{ spread, double, aoe, shield, speed }` — frame countdown timers.

**PW config** (PW object + PW_KEYS array):
| Key | Effect | Duration |
|-----|--------|----------|
| spread | 5-way spread fire (angles ±0.32, ±0.16, 0) | 480f |
| double | bullet damage = 2 | 480f |
| aoe | explosive bullets — `aoeBlast()` on hit (90px radius) | 360f |
| shield | absorbs one hit, clears on any hit | 600f |
| speed | acceleration × 1.55 | 480f |
| health | instant +1 HP (no timer) | — |

`collectPowerup(type, x, y)` applies effects. `hitPlayer()` checks `player.pw.shield` first.

**Drops**: 20% chance per regular enemy kill; boss drops 3 guaranteed. If HP is full, 'health' is excluded from pool.

### Active powerup HUD
`drawActivePowerups()` — draws glowing 54×36px boxes bottom-center for each active powerup, with icon and shrinking timer bar. Uses `roundRect()` helper for rounded corners.

### Entity arrays (filtered each frame)
`bullets`, `enemyBullets`, `enemies`, `particles`, `powerups`

### Enemy types (spawnEnemy)
`grunt`, `zigzag`, `shooter`, `tank`, `boss` — each returns a config object pushed to `enemies[]`. Boss sets `bossActive = true` and triggers on score thresholds.

### Collision system
Uses **reverse index loops** (`for i = arr.length-1; i >= 0; i--`) so splicing mid-loop is safe. Bullet damage reads `b.damage` (default 1, 2 with double powerup). AOE blast called before bullet splice.

### Web Audio (no external files)
All sounds synthesized via Web Audio API. `ac()` lazily creates the `AudioContext`. `playTone(opts)` creates an oscillator + gain envelope; `playNoise(dur, gain, freq, q)` creates filtered noise. Named wrappers: `sndShoot`, `sndSpread`, `sndEnemyDie`, `sndBigBoom`, `sndPlayerHit`, `sndShield`, `sndCollect`, `sndLevelUp`, `sndGameOver`, `sndBossAlert`. Audio context is resumed on first user gesture (keydown, click, or touchstart).

### Touch controls
`touchEnabled` flag set on first touchstart. `touch` object tracks two independent touch points:
- Left half of canvas → virtual joystick (`stickId`, `stickOx/y`, `stickX/Y` normalized -1 to 1)
- Right half → fire button (`fireId`, `firing`)

`drawTouchControls()` renders the joystick ring + nub and fire button; only shown when `touchEnabled`. Movement in `update()` checks both `keys[]` and `touch.stickX/Y`. Shooting checks `keys['Space'] || touch.firing`.

### Particle subtypes
`spark`, `smoke`, `ring` — unified in `particles[]`, aged and drawn each frame.

### Visual style
All draw calls use `ctx.shadowColor` / `ctx.shadowBlur` for neon glow. Background: parallax star layers + slow drifting nebulae (both re-seeded via `seedBackground()` on resolution change).
