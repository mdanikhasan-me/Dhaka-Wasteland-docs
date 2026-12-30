# Multiplayer and relay

Dhaka Wasteland has optional online multiplayer running on Cloudflare Workers and Durable Objects. Solo play never talks to a game server except for a passive ping check.

## Lobbies

Each room runs in its own `DhakaLobbies` Durable Object.

* Clicking Join Gulshan 2 connects to the shared public `DHAKA1` room. It uses an `apac` location hint to keep ping low for players near Dhaka.
* Private rooms use 6-character codes (`A-Z` and `0-9`).
* Each room holds up to 60 players.
* The Worker uses WebSocket hibernation and alarms. Idle rooms clear from memory while keeping each player's last pose attached to their socket, so late joiners still see stationary players without a database.

## Binary pose packet

Player movement goes over WebSockets in a fixed 128-byte binary packet every 50 ms:

* Byte `0`: player slot assigned by the server so clients cannot spoof another player.
* Byte `1`: travel mode (`0` foot, `1` car or other vehicle, `2` fly, `3` bike).
* Byte `2`: flag showing whether a character skeleton is visible.
* Byte `3`: vehicle model index when driving a traffic vehicle (with paint info for alternate colors).
* Bytes `4–15`: world X, Y, Z position as three little-endian `float32` numbers.
* Bytes `16–23`: body orientation quaternion packed as four `int16` numbers.
* Bytes `24–35`: character root offset and hip position in millimeters as `int16` numbers.
* Bytes `36–127`: character facing plus 22 body joint quaternions (hips, spine, arms, legs, wrists, and toes) packed as `int8` numbers so walking, running, and riding animations match on other screens.

## Shared traffic, chat, and ping

Rooms sync nearby street traffic across connected players (`SharedTraffic`).

While in a room, press `Ctrl + Enter` to send a chat message up to 160 characters. Opening chat releases mouse pointer lock and clears held movement keys.

When playing solo, the HUD checks `/health` over HTTP to show an estimated ping without joining a room or sending player data. Once joined, it displays live WebSocket ping/pong time instead.

## Origin and safety checks

The relay checks every socket before letting a player join:

* Only `https://mdanikhasan-me.github.io` and local dev ports (`8631`–`8633` on `localhost` or `127.0.0.1`) pass the origin check.
* The room code travels inside `Sec-WebSocket-Protocol` (`dhaka.v3.<CODE>`), never in the HTTP URL path. Player names, positions, and reconnect tokens stay out of logs.
* Every binary packet is checked for exact length, valid quaternion length, finite world coordinates, and per-second rate limits.
* For testing temporary relay tunnels, the owner signs short-lived invite links with an offline private key kept outside version control. The browser client rejects expired or changed links.
