# One More Sunset · 晚霞纪行 3D

A self-contained, 60fps **real-time 3D WebGL (Three.js)** Genshin-inspired open-world RPG web experience uniting six sculpted 3D real-world destinations (visited memories and future travel wishlist cities) on one seamless 3D continent — featuring 360° third-person orbit camera, **30K–40K-triangle 100% CC0 VRoid 3D anime protagonists** with 54-bone skeletal animation, skinned anime ink outlines, flowing Genshin-style Traveler half-capes & hair spring physics, **Genshin-style 3D Free-Climbing onto the Marina Bay Sands 57F Swimmable Rooftop Infinity Pool**, a **rideable 20-capsule Singapore Flyer**, **7 handwritten stationery letters woven into regional quests**, full 3D open-sea swimming, smooth building/object collisions, custom Makoto Shinkai GLSL sunset sky, PMREM sunset IBL & reflective ocean shaders, automatic 3D regional climate outfits, swirling 3D wind currents & Sunset Wind Gliders, real-life redeemable keepsake vouchers, landscape-first mobile controls, a **3-movement multi-instrument Web Audio adaptive soundtrack** (concert strings, romantic piano waltz & fingerpicked acoustic folk), and `localStorage` persistence.

## Live Website

- **Play Online**: https://haoxiangntu.github.io/one-more-sunset/

> Runs directly in modern desktop and mobile WebGL browsers with zero external runtime CDN dependencies.

## Features

- **Seamless 360° 3D Six-Region Continent (All Regions Upgraded to Landmark Detail)**:
  - **Shenzhen Bay (Visited)**: Climbable 33m Spring Bamboo Tower, Shenzhen Bay Cable-Stayed Bridge, Minghua Waterfront Cruise Ship, Prince Bay K11 Seaside Café Pavilion, sunset promenade, waterfront gazebo, and bougainvillea planters.
  - **Yangshuo, Guilin (Visited)**: Karst limestone peaks, two-tier West Street Archway, two-story northern Guangxi stilted wooden townhouses, turquoise Yulong River pool with three-arch stone bridge, and animated floating bamboo rafts.
  - **Highland Star-Lake (Visited)**: White marble Celestial Colonnade, rotating 3D golden Celestial Orrery, floating wooden Star-Pier with brass telescope, rising 3D Sky Lanterns, 3D fireworks, and the `江门 ⇄ 汕头 · 23:55` railway clock monument.
  - **Sichuan Jinli (Wishlist)**: Jinli Ancient Street Archway, 3-tier climbable Wangjiang Pagoda, Koi lotus pond with zigzag bridge & 6 swimming 3D Koi, animated bamboo-munching 3D Giant Panda, swept-eave teahouse, Mandarin-duck copper hotpot terrace, bamboo forest & Mount Gongga peaks.
  - **Northeast China (Wishlist)**: Climbable St. Sophia Cathedral red-brick green-onion-dome snow landmark, Harbin Ice & Snow World crystal ice-sculpture castle, Xuexiang snow cottages draped with hanging golden corn & red chilies, scarf snowman, climbable 26.8m Changbai Snow Peak, frozen Songhua River ice-fishing lake, and warming firepit boardwalk.
  - **Singapore Marina Bay (Wishlist)**: **Rideable 20-capsule Truss Singapore Flyer** (board panoramic glass gondolas and ascend to 32m above the bay), **Architectural Marina Bay Sands** (curved leaning A-frame glass towers, Bayfront Express Sky-Lift, climbable facades, **Swimmable Recessed 57F Rooftop Infinity Pool** & cantilevered Ship Bow Observation Deck), Gardens by the Bay Supertrees & OCBC Skyway, Helix Bridge, Merlion & Baby Merlion Fountain Park, Cloud Forest (with indoor waterfall) & Flower Dome Conservatories, 10-Petal ArtScience Lotus Museum, Esplanade Concert Hall, and gliding Singapore River bumboats.
- **High-Poly 30K–40K-Triangle 100% CC0 VRoid 3D Anime Characters & Climate Wardrobe (`O`)**:
  - Powered by **100% CC0 Public Domain studio anime GLB rigs** (`models/boy.glb` at 39.5K triangles & `models/girl.glb` at 28.9K triangles) enhanced with skinning-aware whisper-fine anime ink outlines, flowing 3D Genshin-style Traveler half-capes with golden clasps, and a custom **54-bone Three.js humanoid animation controller** supporting Idle, Walk/Run, Jump, Wind-Gliding, Open-Sea & Infinity-Pool Swimming, 3D Wall Climbing, and Singapore Flyer Riding, plus real-time VRM hair spring-bone sway and natural blink/expression morph targets.
  - Features a clean short layered haircut (no ponytail) with navy-gold Traveler cape for him and golden-blush hair with emerald silk ribbon & princess fantasy dress for her, 3 regional climate looks (**Classic**, **Dongbei Winter** with 3D beanie/earmuffs/scarf, and **Singapore Summer** with woven straw sunhat & vintage film camera), accompanied by outlined 3D Luo Xiaohei and a nodding 3D New Year Penguin.
- **True 3D Genshin-Style Exploration & 7 Handwritten Quest Letters**:
  - **360° Orbit Camera, 3D Free-Climbing, Open-Sea Swimming & Building Collisions**: Free camera drag & scroll zoom with wall/water collision guard, WASD / 360° touch joystick, solid cylinder & oriented-box sliding collisions, Genshin-style 3D wall-climbing onto Marina Bay Sands, Spring Bamboo Tower, Wangjiang Pagoda, St. Sophia Cathedral, and Supertrees (`Space` climb-leap & back-jump kick-off to glide), 11 swirling 3D updraft wind currents, and dual-wing **3D Sunset Wind Gliders**.
  - **7 Handwritten Stationery Letters**: Original keepsake prose woven into all six regional story quests plus a 7th bonus sky-apex letter unlocked atop the Singapore Flyer, collected in the Codex (`信笺`).
  - **6 Teleport Waypoints, 20 Hinged-Lid 3D Chests & Open-World Puzzles**: Light Waypoints, follow 6 glowing 3D Seelies, solve 3D fire-brazier puzzles, beat 3D aerial sky-ring gliding trials, pulse the **3D Treasure Compass (`V`)**, and track live regional exploration `%` on the rotating circular minimap.
- **Real-Life Redeemable Keepsake Vouchers & Stamped Ticket Generator**:
  - Redeem earned Starlight Coins and `50% / 100%` World Exploration milestones for 9 real-life keepsake vouchers (including selectable Sichuan/Dongbei/Singapore travel ticket and a custom blank wish voucher), each rendering a downloadable Retina vintage notched PNG ticket with serial number, seal, and copyable WeChat redemption code.
- **Landscape-First Mobile RPG Experience (Native, Auto-Rotated & Anti-Double-Tap-Zoom)**:
  - Automatically opens in crisp widescreen landscape on smartphones (even with iOS Safari / WeChat Portrait Lock enabled, with full 1:1 remapped touch joystick, 360° camera orbit & mini-game coordinates), blocks accidental browser double-tap/pinch zoom during rapid Jump/Glide taps with zero-latency touch controls, transitions seamlessly on physical rotation, and includes a one-tap portrait/landscape toggle plus a compact Genshin-mobile landscape HUD.
- **Replayable Mini-Games & Zero-Emoji Vector UI**:
  - Live 3D Sunset Sundial (moves the real 3D sun & sky dome), Coastal Fishing, Night-Market Dessert Rush, 00:54 Frosted Window, Rooftop Star Catcher, 24-stage Starry Finale, and bespoke fine-line SVG iconography throughout.

## Controls

| Input | Desktop | Mobile / Touch |
| :--- | :--- | :--- |
| Move / Climb | `W` `A` `S` `D` or Arrow keys (walk into climbable walls to climb) | Bottom-left 360° virtual joystick |
| Camera | Drag mouse to orbit 360° · Scroll wheel to zoom | Drag viewport to orbit 360° |
| Jump / Glide / Leap | `Space` (mid-air Wind Glider · Climb-Leap while climbing · `S`+`Space` kick-off) | `▲` Jump / Glide / Leap button |
| Sprint / Interact | `Shift` Sprint · `E` / `F` / `Enter` Interact (board Flyer, open letters & chests) | Dash button & golden Interact pill |
| Shortcuts | `M` Map · `V` 3D Compass · `O` Wardrobe · `C` Codex · `H` Hug | Top-right HUD toolbar & circular minimap |

## Architecture & Credits

- **Bundle**: Compiled into a self-contained `index.html` bundling Three.js (`0.149`) + `GLTFLoader`, modular vanilla JS (`icons.js`, `world3d.js`, `characters3d.js`, `engine3d.js`, `minigames.js`, `vouchers.js`, `ui.js`), custom GLSL sunset sky & reflective ocean shaders, PMREM sunset sky IBL, painterly foliage & procedural architectural canvas textures, Web Audio API music, and optimized GLB anime character assets (`models/boy.glb`, `models/girl.glb`).
- **3D Character Asset Credits**: Base 3D anime character meshes (`models/boy.glb` and `models/girl.glb`) are derived and web-optimized from Pixiv **VRoid Studio** official **CC0 1.0 Universal (Public Domain)** sample models — `Sakurada_Fumiriya` (CC0) and `Victoria_Rubin` (CC0).
- **Audio Engine**: Original 3-movement procedural Web Audio API soundtrack with concert-hall delay/reverb send, dynamically shifting between a cinematic string ensemble + piano movement, a 3/4 romantic piano & celesta waltz, and a fingerpicked acoustic guitar + soft flute folk movement across regions.
