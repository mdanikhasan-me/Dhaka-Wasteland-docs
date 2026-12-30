# Dhaka Wasteland

This repository holds the public documentation for Dhaka Wasteland, a 3D browser game set in Dhaka, Bangladesh.

* [Play Dhaka Wasteland](https://mdanikhasan-me.github.io/Dhaka-Wasteland-source/)
* [Project page on mdanikhasan.com](https://mdanikhasan.com/work/dhaka-wasteland/)

The game source code, 3D map build tools, and multiplayer server code live in a separate private repository (`Dhaka-Wasteland-source`).

![Night traffic and lit storefronts at Gulshan 2 in Dhaka Wasteland](./.github/assets/dhaka-wasteland-preview.webp)

## Why I built it

In [United City Live](https://mdanikhasan-me.github.io/United-City-Live/), I made a smaller playable world around my university campus at United International University. With Dhaka Wasteland, I wanted to go past the campus gates and build a larger part of Dhaka that runs straight in a browser.

You can start near Gulshan 2 or the UIU campus, drive through local traffic, step out of your car at any speed, and walk back through the same crossing. Moving the clock to night turns on the street lights, shop fronts, and curved corner video screens around Gulshan 2 Circle.

## What you can do

### Walk, drive, or fly

Switch between walking, driving, and flying at any time without a loading screen. On foot you can run, sprint, jump, greet people, or walk up to any car or bike on the street and take it.

### Pick a ride

Press `B` to switch between a 1975 Porsche 911 Turbo, a KTM 1290 Super Duke R, and a Jeep Renegade. Open the Cars menu to pick straight from the city traffic pack, including local sedans, motorbikes, CNG auto-rickshaws, battery rickshaws, city buses, BRTC double-deckers, and campus shuttles.

### Change time and weather

Drag the time slider across all 24 hours. Switch weather live between Auto, Clear, Cloudy, Overcast, Rain, Storm, and Morning fog.

### Use the city map

Press `M` to open the full map of Dhaka, check pinned landmarks, and drop a route pin to guide you across town on the minimap radar.

### Play online

Press `L` or click Multiplayer to join the public Gulshan 2 lobby, or share a private 6-letter room code. Each room holds up to 60 players with synced movement, shared street traffic, text chat, and live ping.

### Desktop and mobile

Desktop uses keyboard controls and mouse look with pointer lock. Phones and tablets switch to touch controls and fall back to a lower-memory safe mode when a device is tight on RAM.

## Documentation

Read the guides in `docs/` for how each part works:

1. [World and landmarks](./docs/world-and-landmarks.md) covers the map data, street districts, landmarks, Gulshan 2 screens, and islands.
2. [Gameplay, controls, and vehicles](./docs/gameplay-and-vehicles.md) lists all controls for walking, driving, flying, picking vehicles, weather, and mobile play.
3. [Architecture and rendering](./docs/architecture-and-rendering.md) explains Three.js rendering, Jolt Physics, LOD streaming, sector workers, and the GitHub Pages build.
4. [Multiplayer and relay](./docs/multiplayer-and-relay.md) explains the Cloudflare Durable Objects relay, the 128-byte binary pose packet, rooms, and traffic sync.
5. [Credits and licenses](./docs/credits-and-licenses.md) lists the map datasets, 3D models, audio samples, animations, and fonts used in the game.

## License

This repository is public so people can read the docs and follow the project. You may not copy, reuse, or redistribute original text or game assets without written permission. See [LICENSE](./LICENSE) and [credits and licenses](./docs/credits-and-licenses.md) for third-party terms.

## Contact

* Website: [mdanikhasan.com](https://mdanikhasan.com/)
* Email: `hello@mdanikhasan.com`
* GitHub: [@mdanikhasan-me](https://github.com/mdanikhasan-me)
