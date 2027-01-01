# One More Sunset · 晚霞纪行 3D

A self-contained, 60fps **real-time 3D WebGL (Three.js)** Genshin-inspired open-world RPG web experience uniting six sculpted 3D real-world destinations (visited memories and future travel wishlist cities) on one seamless 3D continent — featuring 360° third-person orbit camera, 3D cel-shaded anime characters, automatic 3D regional climate outfits, 3D updraft wind currents & Sunset Wind Gliders, open-world puzzles, real-life redeemable keepsake vouchers, replayable mini-games, procedural Web Audio music, and `localStorage` persistence.

## Live Website

- **Play Online**: https://haoxiangntu.github.io/one-more-sunset/

> Runs directly in modern desktop and mobile WebGL browsers with zero external runtime dependencies.

## Features

- **Seamless 360° 3D Six-Region Continent**:
  - **Visited Footprints**: Shenzhen Bay Sunset Promenade & Statue of the Seven, Yangshuo Guilin Karst Peaks & West Street Lanterns, Jiangmen ⇄ Shantou Highland Starry Lake & 3D Fireworks.
  - **Future Travel Wishlist**: Sichuan Jinli Upturned-Eave Teahouse, Bamboo Forest & Mount Gongga Peaks, Northeast China Xuexiang Snow Cottages & Harbin Ice-Lantern Pavilions, Singapore Marina Bay Supertrees with Walkable OCBC Skyway & Marina Bay Sands Sunset.
- **True 3D Genshin-Style Exploration**:
  - **360° Third-Person Orbit Camera, 3D Gliding & Wind Currents**: Free camera drag & scroll zoom, WASD / 360° touch joystick, sprint dash with curved stamina ring, 10 swirling 3D updraft wind currents, and dual-wing **3D Sunset Wind Gliders**.
  - **6 Teleport Waypoints, 18 Rotating 3D Oculi, 18 Hinged-Lid 3D Chests & Puzzles**: Light Waypoints, offer Oculi at the 3D Statue of the Seven (`Lv.1 → Lv.6`), follow 6 flying 3D Seelies, solve 3D fire-brazier puzzles, beat 3D aerial sky-ring gliding trials, pulse the **3D Treasure Compass (`V`)**, and track live regional exploration `%` on the rotating circular minimap.
- **3D Anime Characters & Climate Travel Wardrobe (`O`)**:
  - Sculpted cel-shaded 3D characters with hand-painted anime face textures and automatic 3D climate outfits (**Classic City Trench Coat**, **Northeast Fur-Hood Snow Parka & Earmuffs**, **Singapore Tropical Summer Linen & Straw Sunhat**), plus a 3D black cat companion (`Lv.2+`).
- **Real-Life Redeemable Keepsake Vouchers & Stamped Ticket Generator**:
  - Redeem earned Starlight Coins and `50% / 100%` World Exploration milestones for 9 real-life keepsake vouchers (including selectable Sichuan/Dongbei/Singapore travel ticket and a custom blank wish voucher), each rendering a downloadable Retina vintage notched PNG ticket with serial number, seal, and copyable WeChat redemption code.
- **Replayable Mini-Games & Zero-Emoji Vector UI**:
  - Live 3D Sunset Sundial (moves the real 3D sun & sky dome), Coastal Fishing, Night-Market Dessert Rush, 00:54 Frosted Window, Rooftop Star Catcher, 24-stage Starry Finale, and bespoke fine-line SVG iconography throughout.

## Controls

| Input | Desktop | Mobile / Touch |
| :--- | :--- | :--- |
| Move | `W` `A` `S` `D` or Arrow keys | Bottom-left 360° virtual joystick |
| Camera | Drag mouse to orbit 360° · Scroll wheel to zoom | Drag viewport to orbit 360° |
| Jump / Glide | `Space` (press again mid-air to deploy 3D Wind Glider) | `▲` Jump / Glide button |
| Sprint / Interact | `Shift` Sprint · `E` / `F` / `Enter` Interact | Dash button & golden Interact pill |
| Shortcuts | `M` Map · `V` 3D Compass · `O` Wardrobe · `C` Codex · `H` Hug | Top-right HUD toolbar & circular minimap |

## Architecture

Compiled into a single self-contained `index.html` bundling Three.js (`0.149`), modular vanilla JS (`icons.js`, `world3d.js`, `characters3d.js`, `engine3d.js`, `minigames.js`, `vouchers.js`, `ui.js`), procedural GLSL sunset sky shader, cel-shaded toon materials, Web Audio API music, and compact WebP calligraphy/portrait art.
