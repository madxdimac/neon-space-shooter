# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Browser-based game project. Single self-contained file: `space_shooter.html` — no build step, no server required. Open directly in any browser.

`icon.svg` is the source for the game icon (FALCON ship, neon style). It's embedded in `space_shooter.html`'s `<head>` as a base64 data-URI favicon so the game stays single-file — if you edit `icon.svg`, regenerate that data URI.

## Architecture: space_shooter.html

### State machine
`state` global: `'setup'` → `'upgrades'` → `'play'` → `'dead'` → `'setup'` (loop).

- **`'setup'`**: startup screen — player picks ship and difficulty before playing; resolution is auto-detected (shown read-only in the DISPLAY panel)
- **`'upgrades'`**: reference screen showing all powerups with descriptions; SPACE/tap proceeds to play
- **`'play'`**: main game loop
- **`'dead'`**: game over overlay; SPACE returns to `'setup'`

`applySetupAndStart()` locks in the auto-detected resolution (and, on mobile, requests fullscreen + landscape orientation lock) and sets `state = 'upgrades'`. `startGame()` sets `state = 'play'`.

### Mutable canvas dimensions
`let W, H` — logical canvas size, set by `applyAutoResolution()`. `seedBackground()` must be called after changing W/H to re-seed stars and nebulae (`applyAutoResolution()` does this). All game logic references W/H dynamically.

### Auto resolution detection
No manual resolution picker. `computeAutoResolution()` reads `window.innerWidth/innerHeight` and `detectMobile()` (UA regex + iPadOS touch check + `(pointer:coarse)`/`(hover:none)` media queries, cached in `_isMobileCached`):
- **Desktop/laptop**: fills the window minus the neon border + HUD strip, capped at 1600×900 so large monitors stay framed. Bordered canvas, `#ui` strip visible.
- **Mobile**: always widescreen — `w = max(vw,vh)`, `h = min(vw,vh)` — so play is landscape-only. Adds `.fs` class (no border), hides `#ui`.

`applyAutoResolution()` sets W/H, sizes the canvas backing store at **logical resolution** (`canvas.width = W`, no devicePixelRatio scaling — this is a shadowBlur-heavy design and 2×/3× backing stores tank fill rate; CSS upscales the canvas to fill the screen), toggles `.fs`, and re-seeds the background. Called on init, on `goToSetup()`, and (debounced) on `resize`/`orientationchange` — but only while `state` is `'setup'`/`'upgrades'`, never mid-play, so entities are never left off-screen.

### Orientation lock (`#rotate` overlay + `updateRotateGate()`)
DOM overlay (`#rotate`, `position:fixed`, animated CSS phone icon), shown via `.show` class whenever `deviceIsMobile && innerHeight > innerWidth`. `updateRotateGate()` is called at the top of `loop()` (returns early, freezing the game — `update()` never runs, `frame` doesn't advance) and guards `applySetupAndStart()` and the canvas `touchstart` handler so a portrait tap can't launch.

### Resolution (legacy note)
The `RESOLUTIONS` array and `selectedRes` / `Digit1-3` setup keys were removed in favor of auto-detection.

### Difficulty system (DIFFICULTIES object + selectedDiff)
Three options (Z/X/C on setup screen): `easy`, `normal`, `hard`. Each defines `enemySpeedMult`, `fireRateMult`, `playerHpBonus`, `dropRate`, `bossDrops`. Applied in `spawnEnemy()` to enemy `vx` and `fireTimer`, in `startGame()` to `player.maxHp`, and in `dropPowerup()` for drop chance and boss drop count.

| Difficulty | enemySpeedMult | fireRateMult | playerHpBonus | dropRate | bossDrops |
|---|---|---|---|---|---|
| easy | 0.55 | 0.47 | 2 | 35% | 4 |
| normal | 0.85 | 0.85 | 0 | 28% | 3 |
| hard | 1.19 | 1.32 | 0 | 20% | 3 |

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
- **Boss defeat**: `bossDefeatRestore()` resets lives to 3 and HP to maxHp, triggers green particle burst and a "FULL RESTORE!" HUD notification (`restoreNotif` countdown)

### Active powerup system
`player.pw` object: `{ spread, double, aoe, shield, speed, rapid, freeze }` — frame countdown timers.

**PW config** (PW object + PW_KEYS array):
| Key | Effect | Duration |
|-----|--------|----------|
| spread | 5-way spread fire (angles ±0.32, ±0.16, 0) | 480f |
| double | bullet damage = 2 | 480f |
| aoe | explosive bullets — `aoeBlast()` on hit (90px radius) | 360f |
| shield | absorbs one hit, clears on any hit | 600f |
| speed | acceleration × 1.55 | 480f |
| rapid | fire cooldown 16→6 frames (~2.7× faster) | 480f |
| freeze | enemies move and fire at 25% speed (`freezeMult`) | 300f |
| bomb | instant — `activateBomb()` destroys all non-boss enemies | — |
| health | instant +1 HP (no timer) | — |

`collectPowerup()` applies effects; handles `health`, `bomb`, and timed powerups as separate cases. `hitPlayer()` checks `player.pw.shield` first.

**Drops**: per-difficulty `dropRate` chance per regular enemy kill; boss drops `bossDrops` guaranteed. If HP is full, 'health' is excluded from pool.

**FREEZE implementation**: `freezeMult = player.pw.freeze > 0 ? 0.25 : 1` computed once per frame in the enemy update loop; applied to `e.vx`, `e.vy`, and `e.fireTimer` decrement.

**RAPID implementation**: fire cooldown = `player.pw.spread>0 ? 9 : (player.pw.rapid>0 ? 6 : 16)`.

**BOMB implementation**: `activateBomb()` iterates enemies in reverse, skips boss, awards points, calls `dropPowerup()`, splices, then fires `sndBigBoom()` and a large screen ring.

### Active powerup HUD
`drawActivePowerups()` — draws glowing 54×36px boxes bottom-center for each active (timed) powerup, with icon and shrinking timer bar. Uses `roundRect()` helper for rounded corners.

### Upgrades screen (`drawUpgradesScreen`)
Shown between setup and play (`state = 'upgrades'`). Displays a 3×3 grid of powerup cards — one per entry in PW_KEYS — each showing icon, name, description, and duration badge. SPACE/tap calls `startGame()`.

### Entity arrays (filtered each frame)
`bullets`, `enemyBullets`, `enemies`, `particles`, `powerups`

### Enemy types (spawnEnemy)
`grunt`, `speeder`, `tank`, `boss` — each returns a config object pushed to `enemies[]`. Boss sets `bossActive = true` and triggers at score > 800 with 12% roll chance. While `bossActive`, no other enemies spawn.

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
All draw calls use `ctx.shadowColor` / `ctx.shadowBlur` for neon glow. Background: parallax star layers + slow drifting nebulae (both re-seeded via `seedBackground()` on resolution change). Setup/upgrades option boxes use `drawOptionBox()` with `hsl()` color strings (hex colors break the hsla opacity trick used for selected-state backgrounds).
