# Architecture and rendering

Dhaka Wasteland runs as a static web app. Solo play needs no backend server. Rendering, physics, traffic, and audio all run inside the browser.

## Core stack

* Three.js (r128) handles 3D rendering, with custom GLSL shaders for sky, weather, rain reflections, night street lights, and curved video screens.
* Jolt Physics compiled to WebAssembly handles rigid-body collisions and vehicle physics.
* Python scripts with Shapely, NumPy, and SciPy bake OpenStreetMap, Overture Maps, and Copernicus elevation data offline into compact binary tiles.
* A Node.js build script (`next/build.mjs`) bundles the runtime, applies district and grade patches, packs compressed assets, and checks JavaScript syntax before writing files.
* GitHub Actions builds the `site/` folder and deploys it to GitHub Pages.

## Physics with Jolt

Every road, bridge, ramp, and terrain cell is a solid body in Jolt Physics. That lets one road pass over another, such as flyovers and campus bridges, without cars falling through or snapping to the wrong deck.

* Road and ground geometry welds to 1 cm precision into static Jolt mesh shapes, paired with a 512 by 512 heightfield for open terrain.
* Kerbs, guard rails, and posts merge into static compound box bodies so an entire street block takes one physics body.
* Traffic vehicles run as kinematic bodies while following lanes. If you hit one, it switches to a dynamic rigid body (0.2 to 9 tonnes) and returns to lane control later.
* Player vehicles run as dynamic rigid bodies with tuned center-of-mass offsets and suspension.

## Streaming and frame budget

Busy areas like Gulshan 2 Circle use several limits to keep frame times steady in a browser:

* Background workers build city blocks per 120 m tile off the main thread so each block culls on its own.
* Traffic models share one vertex buffer across three index-buffer detail levels. Pedestrians also use three detail levels with hysteresis so models do not flicker at the swap distance.
* Static opaque groups cache frustum, fog, and occlusion checks for each camera epoch until you move far enough or a new tile loads.
* Street fittings, walking rigs, and nearby sectors warm up their shaders under the loading screen so the first turn or vehicle exit does not stutter.
* Far-away traffic vehicles drop out before entering the active road grid, and traffic spawning slows down when queues are full.
* The canvas drawing buffer stays at a fixed scale instead of resizing up and down during frame spikes.

## Build and deploy flow

Every push to `main` in the private source repo runs the GitHub Pages workflow:

1. Installs root and relay dependencies with `npm ci --ignore-scripts`.
2. Runs the multiplayer relay unit tests (`npm test --prefix next/relay`).
3. Runs `node next/build.mjs site`, which hashes assets, writes content-hashed worker and multiplayer folders, wraps street video clips into `.wdm` files, copies `CREDITS.md`, and writes `revision.txt`.
4. Uploads `site/` and deploys it to `https://mdanikhasan-me.github.io/Dhaka-Wasteland-source/`.

The private source repo also has Playwright browser tests for driving clearance, night lighting, bridges, Gulshan screens, touch pads, multiplayer invites, and frame budgets.
