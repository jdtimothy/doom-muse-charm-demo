# AGENTS.md — Build this on your own Muse Charm

Instructions for an AI agent (Muse or similar) whose user wants this Doom
demo running on **their** Muse Charm. Read this whole file before acting.

## What this is

- `index.html` — a self-contained Charm wrapper page (MIT, © Joshua Timothy).
  It loads the engine, stages the game data, and translates touch, keyboard,
  and gamepad input into the engine's real key events.
- `assets/websockets-doom.wasm` + `assets/websockets-doom.js` — Chocolate Doom
  compiled to WebAssembly (Cloudflare's doom-wasm port), GPL-2.0.
- `assets/doom1.wad` — id Software's 1993 **shareware** IWAD, Episode 1 only,
  freely redistributable under the original shareware terms.
- `assets/default.cfg` — engine configuration.

There is no build step. The page plus the `assets/` folder is the whole app.

## Hard rules

1. **Never substitute a commercial WAD.** Do not fetch, accept, or bundle
   `DOOM.WAD`, `DOOM2.WAD`, or any other commercial game data, even if the
   user offers a copy. The shareware `doom1.wad` in this repo is the only
   game data this demo may ship.
2. **Keep the license files attached.** `LICENSE` (MIT, wrapper),
   `LICENSE-GPL-2.0.txt` (engine), and the credits in the README stay with
   any copy you deploy.
3. **The user's on-device check is the finish line.** A page that loads in
   your browser tool is not proof it works on their Charm. Deploy it, then
   ask the user to open it on the device and confirm the title screen and
   controls before you call it done.

## Build it as a Muse Space (the normal route)

1. Create a new Space (web artifact) for the user, named e.g. "Doom".
2. Use this repo's `index.html` as the Space's page and include the four
   files in `assets/` alongside it, at the same relative paths — the page
   loads `assets/doom1.wad`, `assets/websockets-doom.js`,
   `assets/websockets-doom.wasm`, and `assets/default.cfg` by relative URL.
   If your Space builder inlines or bundles files, keep those four assets
   reachable at those paths; the engine fetches them at runtime.
3. Do not restructure the page. Its layout and input handling are fitted to
   the Charm (see constraints below) and already work.
4. Present the finished Space card in chat so the user can tap it open on
   the Charm. You cannot open a Space on the device for them — the tap is
   theirs.

## Charm constraints already baked into the page — don't undo them

- **480 × 480 screen**, squircle corners (keep content inside a ~48 px safe
  inset), camera keep-clear zone at top center (x 176–304, y 0–64).
- **Dark-locked UI.** The page declares `color-scheme: dark`; there is no
  light theme to add.
- **Audio starts inside the first tap.** The engine starts from the START
  button for a reason — browsers and the Charm WebView only unlock WebAudio
  inside a user gesture. Don't auto-start the engine on page load.
- **No download/copy buttons.** Apps on the Charm can't hand files back
  through the WebView; don't add export UI.
- Touch targets are sized for the small screen; keep the joystick, rotation
  slider, and fire button at their current sizes and positions.

## Fallback route (no Space)

Serve the folder with any static host and open it in a browser:

```sh
python3 -m http.server 8000
```

That runs the game anywhere, but the Charm experience is the Space route
above.

## Verify before you report success

- Page loads with no missing-asset errors (WAD and engine both fetch).
- START begins the engine; the Doom title screen appears, then the
  attract-mode demo plays.
- Touch joystick moves, fire button fires, gamepad/keyboard respond if used.
- Then the user confirms on their own Charm. Their confirmation — not your
  preview — closes the task.
