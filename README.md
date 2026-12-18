# Doom for Muse Charm — Demo

The original Doom engine, compiled to WebAssembly, running on the
[Muse Charm](https://www.meta.com/) — a 480 × 480 pocketable screen — with
on-screen touch controls and Bluetooth / USB gamepad support.

This is not a clone and not a raycaster remake. It is Chocolate Doom (the
faithful port of id Software's original engine) running id Software's real
shareware game data, Episode 1: *Knee-Deep in the Dead*, all 9 maps.

Full 480×480 Charm screens — the game on top, the touch control deck below (joystick, FIRE, weapon, use, turn slider):

![E1M1 hangar — game and control deck](screenshots/shot-1-hangar.png)
![E1M1 courtyard — game and control deck](screenshots/shot-2-courtyard.png)
![Combat aftermath — game and control deck](screenshots/shot-3-combat.png)

## Run it

Any static file server will do:

```sh
python3 -m http.server 8000
# then open http://localhost:8000 in a browser and tap START ENGINE
```

The engine (~2.3 MB) and the WAD (~4.2 MB) load from the page itself; there is
no build step and nothing to install. On the Charm it runs full-screen at
480 × 480 with a touch joystick, a rotation slider, and a fire button. A
keyboard or gamepad works too.

## What's in the box

| Piece | What it is |
|---|---|
| `index.html` | The Charm wrapper: page, touch / keyboard / gamepad input translated into the engine's real key events, boot and status UI |
| `assets/websockets-doom.wasm` / `.js` | Chocolate Doom compiled to WebAssembly (Cloudflare's doom-wasm port) |
| `assets/doom1.wad` | id Software's official 1993 **shareware** IWAD — Episode 1 only |
| `assets/default.cfg` | Engine configuration |

## Licensing

- **Wrapper code** (the HTML/JS host written for the Charm): MIT — see
  [LICENSE](LICENSE). © 2026 Joshua Timothy.
- **Engine** (Chocolate Doom and the WebAssembly port): GNU GPL v2 — see
  [LICENSE-GPL-2.0.txt](LICENSE-GPL-2.0.txt). Source:
  [Chocolate Doom](https://github.com/chocolate-doom/chocolate-doom) ·
  [Cloudflare doom-wasm](https://github.com/cloudflare/doom-wasm).
- **Game data** (`doom1.wad`): id Software's shareware IWAD, freely
  redistributable under the original shareware terms. It is **not** the
  commercial `DOOM.WAD` and contains only Episode 1.

DOOM is a trademark of id Software / ZeniMax Media. This is a personal demo
project and is not affiliated with or endorsed by id Software.

## Credits

- id Software — Doom and the shareware WAD
- The Chocolate Doom team — the engine port
- Celso Martinho & contributors (Cloudflare doom-wasm) — the WebAssembly +
  WebSockets port this build is based on
- Joshua Timothy — the Muse Charm wrapper
