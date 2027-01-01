# One More Sunset · 晚霞纪行

A self-contained, 60fps Genshin-inspired 2D open-world watercolor RPG web experience connecting six hand-painted real-world destinations (both visited memories and future travel wishlist cities), featuring multi-tier platforming, updraft wind currents, wind gliding, regional climate outfits, open-world puzzles, replayable mini-games, procedural scene-adaptive music, and persistent `localStorage` progression.

## Live Website

- **Play Online**: https://haoxiangntu.github.io/one-more-sunset/

> Works directly in modern desktop and mobile browsers with zero external runtime dependencies.

## Features

- **Six Seamless Hand-Painted Real-World Regions**:
  - **Visited Footprints**: Shenzhen Bay Sunset Desk, Yangshuo West Street Lanterns, Jiangmen ⇄ Shantou New Year Starry Lake.
  - **Future Travel Wishlist**: Sichuan Jinli Bamboo Teahouse & Snow Mountains, Northeast China Snow Village & Ice Lanterns, Singapore Marina Bay Tropical Sunset.
- **Genshin-Style Open-World Exploration**:
  - **Multi-Tier Verticality, Wind Currents & Sunset Glider**: Leap across 24 elevated balconies, eaves, and sky ledges; ride 10 swirling updraft wind currents; deploy the hand-painted **Sunset Wind Glider** with a curved stamina wheel and wind dash.
  - **18 Sunset Oculi & Resonance Shrine (`Lv.1 → Lv.6`)**: Collect floating Oculi across high ledges and sky currents, then offer them at the Sunset Shrine to permanently expand stamina and glider agility.
  - **6 Teleport Waypoints, 18 Four-Tier Chests & Open-World Puzzles**: Unlock regional Waypoints, guide 6 Starlight Seelies to their courts, solve multi-brazier lantern puzzles, beat timed sky-ring gliding trials, and track per-region `0% → 100%` exploration progress.
  - **Sunset Treasure Compass (`V`) & Live Radar**: Pulse a golden directional wind arc pointing straight to the nearest hidden Chest, Oculus, Seelie, or Waypoint.
- **Hand-Painted Characters & Climate Travel Wardrobe (`O`)**:
  - Illustrated watercolor chibi sprites & circular party portraits with automatic climate-based outfit changes (**Classic City Trench Coat**, **Northeast Snow Parka & Earmuffs**, **Singapore Tropical Summer Linen & Sunhat**), plus a manual Wardrobe switcher and recruitable black cat companion (`Lv.2+`).
- **Real-Life Redeemable Keepsake Vouchers & Stamped Ticket Generator**:
  - Turn earned Starlight Coins and `50% / 100%` World Exploration milestones into 9 real-life keepsake vouchers (from milk tea, iced coffee, fries, and coastal sunset walks to a selectable real-life travel city ticket and a custom blank wish voucher). Each redeemed voucher renders a Retina notched vintage PNG keepsake ticket with serial code, seal, one-click image download / long-press save, and copyable redemption note.
- **Replayable Mini-Games & Codex**:
  - Coastal timing-bar fishing (`12 R/SR/SSR` catches), 30s Night-Market Dessert & Tea Rush, Rooftop Shooting-Star Catcher, 00:54 Frosted Window, Live Marina Bay Sundial, interactive lake-reflected fireworks, Starlight Shop, and 48-entry Codex.
- **Bespoke Zero-Emoji Iconography & Procedural Web Audio**:
  - Unified fine-line SVG & `Path2D` vector RPG icons throughout the UI and world canvas, paired with a real-time Web Audio music-box soundtrack.

## Controls

| Input | Desktop | Mobile / Touch |
| :--- | :--- | :--- |
| Move | `A` / `D` or `←` / `→` (or click ground) | Left/Right D-pad (or tap ground) |
| Jump / Glide | `Space` / `W` / `↑` (press again mid-air to glide) | `▲` Jump / Glide button |
| Drop / Dash | `S` / `↓` drop ledge · `Shift` Wind Dash | Automatic updraft wind-current lift |
| Interact | `E` / `Enter` (or click landmark/chest) | Contextual gold interact pill |
| Shortcuts | `M` Map · `V` Compass · `O` Wardrobe · `C` Codex · `H` Hug · `Esc` Close | Top-right HUD toolbar & Party Avatars |

## Architecture

Compiled into a single self-contained `index.html` with inlined CSS, modular vanilla JavaScript (`icons.js`, `exploration.js`, `engine.js`, `minigames.js`, `ui.js`), Canvas 2D + Web Audio API, and compressed WebP hand-painted watercolor art so it loads cleanly on GitHub Pages and runs offline.
