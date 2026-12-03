# Blockstar

The whole game is one file: `index.html`.

## Adding a new world

Every world must get a portal block, so players can reach it from any other world, not only from the New Game menu. When you add a world:

1. Add its entry to `PLACES` and add its key to the **end** of `DESTS` (a portal's saved data is its position in that list, so never insert into the middle).
2. Add a portal tile with `makeTile('portal_<key>', ...)` after the other `makeTile` lines.
3. Add the block with `addBlock('portal_<key>', '<World Name> Portal', 'Portal', '<description with a fun fact>', {t:'portal_<key>'}, {portal:'<key>'})`. Put it **after the last `addBlock` line**: block numbers are saved in worlds, so adding a block anywhere else breaks saved games. (The hotbar always shows portal blocks last on its own, so new blocks added after a portal still appear before the portals.)
4. Test it: place the block in a Survival game and walk through the doorway.

Also add the world to the New Game menu (the `data-newcity` buttons).

## Demo Mode

Flint the shopkeeper must never appear in a demo scene, except the "Visit Flint's shop" scene (`act:'flint'`). The main update loop hides him during every other demo scene, so new scenes and movies get this automatically: don't set `merchant.g.visible=true` in a scene's setup.

## Magnus PI (the Hawaii story) and reusable pieces

Magnus PI is a 10-chapter Hawaiian murder mystery in two worlds. Line numbers shift, so search for these comment headers:

- `// ================= MAGNUS PI: THE HAWAIIAN ISLAND` — `PLACES.hawaii`, state in `hwK`, constants in `HWC`. Chapters 1–10 build on it in order: `hwStage()` puts every character where they belong for the current chapter (`hwChapter()`), `hwGoalN()` / `hwGoalPos*()` drive the HUD goal and the gold arrow, and `hwQuestsN()` / `hwActionN()` handle each phase's story steps. Progress is saved in localStorage `blockstar_hawaii`.
- `// ================= THE HIDDEN COAST` — `PLACES.hawaii2`, state in `hw2K`, constants in `HW2C`. A secret island reached through the tunnel at the end of the main island's coast road (`// --- the secret tunnel`). Its portal block and New Game button stay locked until `hwSecretOpen()` (Kai's surf challenge passed).
- `// ================= MAGNUS PI IN DEMO MODE` — the 10 movie chapters (`OD_CH.hw1` … `OD_CH.hw10`, loaded by `loadMagnus()`).

Pieces worth reusing in a new story or world (all in the Magnus PI section):

- **Conversations** (`// --- story conversations`): `hwConvo([[who,text,optionalFn],...],done)` shows a click-to-continue panel at the bottom of the screen, and the speaker's bubble stays up until you move on. Use it (or `hwNote(text)`) for story lines, "You met…" notes and clues instead of `toast()`, which disappears too fast to read and covers speech bubbles. Quick background chatter can still use `odSay` bubbles.
- **Pop-up windows**: `hwOverlay(html,borderColor)` with `hwBtn(el,id,fn)`. Give every window a visible close button. The case file (`hwCaseHTML`) has a ✕ that stays at the top while scrolling.
- **Chess** (`// --- the chessboard`): `hwChessOpen(key,cb)` with puzzles in `HW_PUZ` (FEN, the winning line, opponent replies, hint). Check every new puzzle with python-chess (`pip install chess==1.10.0`) so the first move is the only winner.
- **Controllable rides**: surfing (`// --- SURFING`, shared by both Hawaii worlds through `hwSK()`), the helicopter, the speedboat, windsurfing and water skiing. Each one is a mode that returns `{hs:0}` from the main update before normal walking, plus a pose function that runs every frame.
- **The gold goal arrow** (`K.beacon` + `hwGoalPos`) and the HUD (`hwHud`).
- **Self-driving car scenes**: `hwAutoTick` and `hw2Finale` move `drive` along a path with `rjPath`. Remember that a scripted path skips collisions, so also drive the same route by hand in a test (that's how a water gap before the bridge was missed).

Lessons learned:

- In action handlers, check story-critical actions before casual "Talk to…" ones, and when several people are in range pick the nearest. Otherwise someone standing nearby hides the prompt you need.
- Changing terrain for worlds people already saved: either patch the saved world on load (write `world[idx(...)]` directly, then call `markDirty(x,z)` for each column, as `hwTunnelPatch` does, rather than `setBlock`, which wakes nearby water), or give the world a new `PLACES` save key so it regenerates (as the Hidden Coast did with `blockstar_hawaii2_world2`).
- `waterKind(at)` decides salt, fresh or pool water for the fish system, per world and per spot. Add new worlds with sea to it.
- Don't use real brand names or real people's names (this game uses the parody "Scott Backúla" and a made-up product, SunBlocka, labeled as made up).
- Write commit messages to a file and use `git commit -F <file>`. Quotes inside `-m` text can break the shell command.

Testing in a cloud session (the CDN for three.js is blocked there): run `npm pack three@0.128.0` in the scratchpad and extract `package/build/three.min.js`. Make a test copy of `index.html` that loads that file instead of the CDN and adds `window.__ev=s=>eval(s);` just before the final `requestAnimationFrame(frame);`, then drive it with Playwright (launch Chromium with `--use-gl=swiftshader`). Click through conversations by clicking the panel, and press real keys for the ride controls.
