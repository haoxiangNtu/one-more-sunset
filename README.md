# One More Sunset · 晚霞纪行

A self-contained, 60fps open-world 2D side-scrolling watercolor RPG web experience featuring six seamlessly connected hand-painted regions, companion & pet AI, replayable mini-games, procedural scene-adaptive music, and persistent `localStorage` progression.

## Live Website

- **Play Online**: https://haoxiangntu.github.io/one-more-sunset/

> Works directly in modern desktop and mobile browsers with zero external runtime dependencies.

## Features

- **Six Seamless Hand-Painted Watercolor Regions**: Explore continuously from the sunset desk station, evening lantern alley, afternoon botanical tea corner, snowy midnight rooftop, and coral sunset coastline to the starry mountain lake.
- **Hand-Painted Characters & Pet Companion**: Illustrated chibi watercolor character sprites with breathing, stride tilt, jump squash-and-stretch physics, spring-follow companion AI, and a recruitable black cat companion (`Lv.2+`).
- **Replayable Core Gameplay**:
  - **Coastal Fishing**: Timing-bar ocean fishing with 12 collectible `R / SR / SSR` catches.
  - **Night-Market Dessert & Milk-Tea Rush**: 30-second combo-scoring order challenge with saved high scores.
  - **Rooftop Star Catcher & Frosted Window**: Shooting-star catching game and interactive condensation-wipe window.
  - **Live Coastal Sundial & Lake Fireworks**: Real-time sunset sky/lighting control and interactive lake-reflected fireworks with unlockable shell styles.
- **RPG Progression & Save System**: Starlight currency, fast-travel World Map, Starlight Shop upgrades, 48-entry 3-tab Codex, and automatic `localStorage` persistence.
- **Procedural Web Audio Soundtrack**: Scene-adaptive music-box soundtrack and interactive sound effects synthesized in real time via Web Audio API.

## Controls

| Input | Desktop | Mobile / Touch |
| :--- | :--- | :--- |
| Move | `A` / `D` or `←` / `→` (or click ground) | Left/Right D-pad (or tap ground) |
| Jump | `Space` / `W` / `↑` | `▲` Jump button |
| Interact | `E` / `Enter` (or click landmark) | Contextual gold interact pill |
| Shortcuts | `M` Map · `C` Codex · `H` Hug · `Esc` Close | Top-right HUD icons |

## Architecture

The live site is compiled into a single self-contained `index.html` with inlined CSS, vanilla JavaScript (Canvas 2D + Web Audio API), and WebP watercolor artwork so it loads cleanly on GitHub Pages and runs offline.
