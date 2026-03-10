# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

This is a browser-based game project. Currently contains a single-file HTML5 canvas game (`space_shooter.html`).

## Running the Game

Open `space_shooter.html` directly in a browser — no build step, no server required.

## Architecture: space_shooter.html

Single self-contained HTML file with inline CSS and JavaScript. Key sections:

- **State**: `state` (`'title'|'play'|'dead'`), `score`, `lives`, `level`, `frame` — global primitives
- **Entity arrays**: `bullets`, `enemyBullets`, `enemies`, `particles`, `powerups` — filtered each frame
- **Stars/Nebulae**: Parallax background layers scrolled by modifying `.x` each frame
- **Player object**: Position, velocity, cooldowns; drawn via `drawPlayer()` / `drawShip()`
- **Enemy spawning**: `spawnEnemy(type)` returns a config object pushed to `enemies[]`; types: `grunt`, `zigzag`, `shooter`, `tank`, `boss`
- **Collision**: AABB checks inside `update()` — bullets vs enemies, enemy bullets vs player, enemy bodies vs player
- **Particles**: Three subtypes (`spark`, `smoke`, `ring`) unified in `particles[]`, drawn and aged each frame
- **Game loop**: `loop()` calls `update()` then `draw()` via `requestAnimationFrame`

All draw calls use `ctx.shadowColor`/`ctx.shadowBlur` for the neon glow aesthetic.
