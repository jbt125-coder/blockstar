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

Music: when the player picked their own song (a file or a YouTube link), it keeps playing through every scene, Shorts included. A new Short or movie calls `shortMusic()` in its setup (never `musicStop()`), and its own music checks `odUserSong()` and stays quiet then.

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

## Space Journey (the U.S.S. Wayfinder)

A starship in 2489 that you captain. Chapters 1–8 are playable; Chapters 9–10 (the Meridian Network mystery) and the demo-mode movies come later. Search for `// ================= SPACE JOURNEY: THE U.S.S. WAYFINDER`.

- `PLACES.wayfinder`, layout constants in `SJC` (deck floor heights `SJC.G[1..3]`: Deck 1 Command, Deck 2 Crew, Deck 3 Engineering), rooms in `SJ_ROOMS` / `SJR`, doors in `SJ_DOORS`, windows in `SJ_WINDOWS`. `generateWayfinder` carves the rooms out of a solid hull box, then `sjGenExtras` adds the saved furnishings (garden beds, pond, quarantine glass, crates).
- The hull can't be broken: every ship block has `hull:true`, `setBlock` refuses to change hull blocks unless `sjBuild` is true, and `doBreak` says so. Doors and big furniture use the invisible `sjsolid` block, written straight into `world` (`sjDoorSync`, `sjSolid`), so no remesh is needed. Flying is off aboard.
- State is in `sjK`; progress is saved in localStorage `blockstar_space` (`sjSave`). The player is the captain: `K.cap` holds the case file, name and look; `sjCapLook` forces the Command-teal uniform with four pips (rank pips are the `pips` look option, uniform is `top:'sjuni'`).
- Uniform colors (`SJ_DIV`): Command teal, Operations amber, Science/Medical violet.
- The crew (`SJ_CREW`) walk a watch schedule (`SJ_PLAN`, a new watch every `SJ_WATCH` seconds of play) using `sjRoute` over the room/door/lift graph. `sjStorySpots` overrides where they stand during a story step. Before Chapter 1 is done the senior staff wait at `SJ_POST`.
- Things to use go in `K.acts` (`act(...)` inside `sjDecor`) with a priority; `sjAction` picks story steps first, then the nearest thing or person.
- Chapter 1 steps live in `K.done` and drive `sjGoal` (HUD and gold arrow), `sjSteps` (the journal), `sjStoryAction`.
- Reusable pieces: `sjOverlay(html,color,modal)` (closes with any `[data-x]` button and freezes the player while open), the journal (`sjJournal`, tabs incl. a drawn deck map), the beam effect `sjSiteToSite(to,yaw,done)`, the warp `sjWarp`, the viewscreen (`sjVsShow('voss'|'moon'|'signal')`), the looping title sequence (`sjIntro` / `sjCineCam`, 20-second loop until you tap; its original theme is synthesized live in `sjThemeStart` / `sjThemeTick` from `SJ_MEL` and `SJ_CHORDS`, and the pictures follow the music's clock), captain creator (`sjPickCaptain` → `sjCustomize`, reusing the character studio), mini-games (`sjTacOpen`, `sjBeamGame`, `sjArcade`).
- Mysteries and side quests are listed in `SJ_MYST` (found flags `K.found.m_<key>`), oddities for the ready-room shelf in `SJ_ODD`. Stateroom 2-8 (`kind:'sealed'`) and the Reality Theater (`kind:'lock'`, opens with `K.done.theater`) are saved for later chapters.
- Chapter 2 (First Contact): ship steps are `K.done.c2_*` flags (`sjVoss2`, the Aurelia-9 nav entry with `K.warpTo`, `sjScan2`, `sjBeamDown`, `sjVoss3`), listed by `sjSteps2`. `sjChapterCard(n)` shows a chapter's end card.

- Chapter 3 (The Ship Has a Secret) is all aboard the ship: search for `// ================= SPACE JOURNEY: CHAPTER 3`. Steps are `K.done.c3_*` flags (`sjSteps3`, `sjGoal3`, `sjC3Action`, story spots in `sjC3Spots`); props are built by `sjC3Build` into `K.c3` and shown or hidden by `sjC3Show`. Clues: Nimi and the Star Seed (`c3_lab`), three energy readings in Engineering (`K.found.c3e0..2`), the storage terminal, Ensign Rook. The Secure Storage keypad code is `SJ3.code` (2357). Until the device is found, `sjC3Glitch` flickers the lights and opens doors (`o.ghost`).
- Chapter 3 added two rooms, `mtun` (Maintenance Tunnel 3-S) and `vault` (Void Space 3-N7, behind Engineering's Bulkhead 3-N7), with the secret doors `mpanel` and `bulk`. `sjC3Patch` carves them into ships saved before Chapter 3. Secret doors count as routes for the crew once found (`sjLinks` is rebuilt then). The device is the Pathstone ("THE PATHS ARE OPENING. THE SEVEN MUST BE RECONNECTED."). The finale (`sjC3Finale`, from the captain's chair) uses the viewscreen mode `'ring'` and `K.shake`.

- Chapter 4 (The Meridian Gate): search for `// ================= SPACE JOURNEY: CHAPTER 4`. Steps are `K.done.c4_*` flags (`sjSteps4`, `sjGoal4`, `sjC4Action`, `sjC4Spots`); props and space objects (the gateway, its drones, the nebula, the conduits) are in `K.c4`, shown by `sjC4Show`. Mini-games, reusable with a callback: `sjPatternGame`, `sjPipeGame(title,color,cb)`, `sjTractorGame`, `sjDefendGame`, `sjFlyGame`. Crew opinions of the gate are `SJ_C4TALK` (found flags `c4t_<key>`).
- The derelict freighter Long Patience is built from blocks beside the hull (x84–94) by `sjC4Dock(on)` only while it's docked (`c4_tractor` and not `c4_escape`); `sjC4Show` keeps the saved world in step. Its rooms (`dbridge`, `dhold`, `dcore`) and door `dseal` are in `SJ_ROOMS` / `SJ_DOORS` but never on the map. You reach it by beaming (`sjSiteToSite`), not by walking. After Chapter 3 the planets Tavros, Lumen and Aurelia-9 are hidden: the ship is far away now.

- Chapter 5 (Battle in the Nebula): search for `// ================= SPACE JOURNEY: CHAPTER 5`. Steps are `K.done.c5_*` (`sjSteps5`, `sjGoal5`, `sjC5Action`, `sjC5Spots`); props (the Null Fleet, the survey ship Kestrel, sparks, fires, corridor debris, emergency strips) are in `K.c5`, shown by `sjC5Show`. The power choice is `K.found.c5pw` ('eng' or 'wpn') and changes the helm and tactical games. The power cut uses `sjC5Light('dark'|'dim'|null)` (fog, scene lights and the block tint; `clearSjLife` restores them). Engineering's door is jammed while `c5_dark` and not `c5_door` (in `sjDoorLocked`). More mini-games: `sjShieldGame`, `sjLockGame`, `sjTimingGame(title,color,text,n,cb)`, `sjTuneGame`; `sjFlyGame(cb,{title,desc,hp,neb})` takes options.

- Chapter 6 (The Reality Theater): search for `// ================= SPACE JOURNEY: CHAPTER 6`. Steps are `K.done.c6_*` (`sjSteps6`, `sjGoal6`, `sjC6Action`, `sjC6Spots`); `K.done.theater` unlocks the theater door. The program console (`sjC6Menu`, programs in `SJ6P`) starts a program with `sjC6Go(key)` and `sjC6Exit()` ends it. A 3D program is built from blocks in the empty layer above the hull (y 26–31) by `sjC6Layer`; while one runs, `K.sim` holds its state and meshes (`K.sim.g`), `K.root` is hidden, and `sjAction`/`sjGoal`/`sjHud` hand over to `sjC6SimAct` and `K.sim.goal`. `sjC6Clean` empties that layer when the ship loads, so a world saved mid-program is safe. Breaking and building are off inside programs.
- The story program, Ysh-Varra: the knight, queen and archivist (`sjC6Knight`/`Queen`/`Arch`), the Sky Engine puzzle (`sjRuneGame`), snapjaws (`sjC6Mob`/`sjC6Mobs`, bonk or avoid, hearts in `K.sim.hp`), the three ship objects (`K.found.c6g0..2`), the clearing, terminal, Meridian symbol and star map, then the crash (`K.sim.derez`), the theater core (`sjPipeGame`) and the Pathstone in the vault. Optional programs, any time: obstacle course (`sjC6ObTick`, best time `K.found.c6_obt`), dinosaur survival, `sjBoxGame`, `sjSkyshipGame`, `sjCookGame` and chess (`HW_PUZ.sjc1..3`, checked with python-chess).

- Chapter 7 (The Lost World of Vanthara), the ship's side: search for `// ================= SPACE JOURNEY: CHAPTER 7`. Steps are `K.done.c7_*` flags (`sjSteps7`, `sjGoal7`). It starts 5 s after `ch6` (`sjC7Tick`), then the Voss call from the chair (`sjC7Voss`), the helm (`sjC7Nav`, `K.warpTo='vanthara'`, the planet `K.vant`), the science scan (`sjC7Scan`) and the Beamer (`vnBeamDown`). Back aboard, `sjC7Home` and `sjC7Report` (viewscreen mode `'nodes'`: seven nodes, two awake) end the chapter.

- Chapter 8 (The Seven Signals) is all aboard the ship: search for `// ================= SPACE JOURNEY: CHAPTER 8`. Steps are `K.done.c8_*` (`sjSteps8`, `sjGoal8`, `sjC8Action`, `sjC8Spots`, props in `K.c8` shown by `sjC8Show`, spots and places in `SJ8`). Lab analysis (`sjC8Lab`), then four pieces in any order, checked by `sjC8Check`: the recordings (`sjC8Rec`), three crew opinions (`SJ_C8TALK`, flags `c8t_<key>`), the Auralith call from the communications console (`sjC8Aur`, viewscreen mode `'sohl'`), four data fragments (`SJ8.frag`, `K.found.c8f0..3`). Then the map in the theater (`sjC8MapGame`, drawn by `sjC8DrawMap`, also used by the briefing), the signal trace to Unit 7's alcove (beeps and bars from `sjC8SigDist`; the `q7` door opens for it), Unit 7's memory (`sjC8MemGame`), the Architect (`sjC8Arch` speaks through Unit 7) and the trust choice `K.found.c8trust` ('trust', 'verify' or 'no'; use it in Chapters 9–10), and the briefing (`sjC8Brief`). Chapter 9 (The Heart of the Network) is next.

### Vanthara (Chapter 7's planet)

Search for `// ================= SPACE JOURNEY: VANTHARA`. `PLACES.vanthara`, constants in `VNC` (ground `G` 30, tunnels at feet `tun` 14, chamber floor `chF` 6), generated by `generateVanthara`; state in `vnK` (same save fields as `sjK`, so `sjSave`, `sjOverlay`, `sjJournal`, `sjHud` and `sjSiteToSite` use `sjK||auK||vnK`). Portal block and New Game button stay locked until `vnOpen()` (`done.c7_land`). Flying is off until `ch7`.

- Layout: landing meadow (south) → transit station on legs → the rail over the canyon (river, waterfalls, a secret cave behind the falls at `VNC.cave`) → north station → the city: plaza with a fallen statue, library (west), market hall (east), watchtower with a square stair inside and floating stones (`vnStep`) to the shrine, and the Hall of Records with its sealed gate. Under it: tunnels, the plate door, the Deep Chamber with the data core, and the escape shaft (east, glyph seals at both ends).
- Story: `vnGoal`, `vnAction` (story first), `vnTick` (triggers by position), `vnPatch(K)` (makes saved worlds match the story: gate open, rubble gone, plate door, collapse). Steps: `vnLanding` → `vnStation` → `vnWakeCar` (`vnCoilGame`) → `vnRide` / `vnRideTick` (scripted, skips physics; `vnCallCar` brings the car back empty) → `vnCity` (random gate code in `found.vncode`) → three data crystals (`found.vnc0..2`, glyphs `VN_GLY`) → `vnGate` (`vnGateGame`) → `vnUnder` → `vnAnte` → plates (`K.plate`, teammates walk to `a.post`) → `vnChamber` → `vnHolo` (the Architect: the Great Silence, the faulty emergency protocol, "command vessel candidate: Wayfinder") → `vnTakeCore` (`vnBeamGame`, mirrors) → the escape (`K.esc`: timer, falling rocks, out of the shaft, then the plaza circle) → `vnEscaped` beams you up.
- Hazards: steam vents (`VN_VENTS`) and energy arcs (`VN_ARCS`) hit through `vnHit`, which uses the suit shield (`K.sh`, 3 pips, recharges) and sends you back to the checkpoint `K.cp` when it runs out.
- Side activities: Xenobiologist scans (`VN_LIFE`, `found.vf_*`), the waterfall cave (`found.vn_cave`), the fallen head.
- The walking routes were checked with a key-driving bot (stairs, tower, floating stones, tunnels, shaft); check them the same way after changing terrain.

### Aurelia-9 (Chapter 2's planet)

Search for `// ================= SPACE JOURNEY: AURELIA-9`. `PLACES.aurelia`, constants in `AUC`, generated by `generateAurelia`; state in `auK`, which carries the same save fields as `sjK`, so `sjSave`, `sjOverlay`, `sjJournal`, `sjHud` and `sjSiteToSite` work on the planet too (they use `sjK||auK`).

- Beaming: `sjBeamDown` (ship) sets `auArrive` and travels; `auBeamUp` sets `sjBeamIn`. Each `build*Life` puts you on the landing spot or the Beamer pad with the sparkle effect. Beaming down from the ship makes no doorway back (you beam up by talking to Commander Zyrak).
- The portal block and the New Game button stay locked until `auOpen()` (you've beamed down once, `done.c2_land`).
- Story: `auGoal` (HUD and gold arrow), `auAction` (story steps first), `auStage` (where the Auralith stand), and the steps `auLanding` → `auSpotted` → `auSongGame` (Simon-style Song Stone) → `auElder` → `auTam` (three tuning shards, `K.found.shard0..2`) → `auTuneGame` (wave-matching slider) → `auSymbol` (the Old Stone) → `auScanArt` (the Hollow's artifact and star map).
- People: the Auralith (`AU_FOLK`, species `'auralith'` in `sjFaceTex` / `sjSpecies`, crest crystals in `R.crest`); Zyrak and Nimi follow you (`auTick`). Wildlife: hoplings and drifters (`auMkCritters`); scanning them and a lantern tree is the "Field biologist" side assignment (`AU_LIFE`). The Floating Stair (`auStep`) climbs to the Sky Garden (`found.au_sky`).


## The Void Reaper and the landmark Shorts

Search for `// ================= THE VOID REAPER`, `// ================= LIBERTY BLOCKBUSTER` and `// ================= TIMELINE TRAGEDY: THE TAJ MAHAL`.

- The Void Reaper is the recurring villain of the landmark episodes. Keep him the same everywhere: `vrModel()` builds him (black armor, hood, cloak, red/blue/purple eyes), `vrPose`/`vrTrail` animate him, `vrPortal`/`vrPortalAt`/`vrPortalTick` make warp portals (purple, or blue for the hero), `vrBolt` fires his energy blasts, `vrArrowAt`/`vrArrowTick` fire the hero's exploding arrows that burst in the air beside him (he dodges).
- Shared effects for these episodes: `vxFx(K)` (debris, sparks, smoke, flashes), `vxHolo(K,cells,color)`, `libBlast` (removes real blocks), `libFxTick`. They need `shortK.vx` plus `K.floor`, `K.sea`, `K.cx`, `K.cz`.
- Liberty Blockbuster (`act:'liberty'`): the statue already stands; the Reaper comes through a portal and destroys it (`libReaper`, shots in `LB_SHOTS`), the hero drops in and blasts him away (`LB_HERO`, the hit is `libKnock`), he escapes, and the hero rebuilds every missing block (`libPlan` diffs the world against `K.orig`). The script's fractions are in `LB_U`; the hero is hidden (`K.hide`) until he arrives. The hero's arrows never break blocks.
- Timeline Tragedy: Taj Mahal (`act:'tajmahal'`): a demo-only stage (`tjWorldGen`), the control room set far above it (`tjRoom`, screen text in `tjDrawScreen`). The script in `tjPilot` is in 30-second time (`T`), stretched for 45/60. The rebuild restores every block that differs from `K.orig`.
- The hero's watch shows no words: `tjWristMake` builds the band and a hologram projected above it (`K.wh`), and `tjHolo(K,'portal'|'taj'|'reaper'|'')` picks what it shows (a tiny portal, the mini Taj plan that grows into the full-size plan, the Reaper's head). During the rebuild the hero always flies, circling just outside the monument (`K.br` follows `K.rmax[y]`, the widest part of each layer, worked out by `tjPlan`) and throwing each block to its spot.
- The Void Reaper: Earth Declared (`act:'earthdec'`, Short `SHORTS.earth`, search `// ================= THE VOID REAPER: EARTH DECLARED`): his origin story. Every set is in one demo-only world (`edWorldGen`, 128×96×128): the mountain with four carved faces (`ED_FACES`, removed by the beam from `ED.faceCells`) is on the ground, and the space view, the warship bridge (`edBridge`), the command center (`edCmd`) and the lair (`edLair`) are built far above it at the heights in `ED`. The script in `edPilot` is in 30-second time (`T`); `edTick` moves the sets and effects, `edCam` picks the shots. The warship is `edShip` (it blows apart into chunks with `edShipBreak`). Screens are canvases drawn by `edDraw(mode)`. Lines are spoken with `edSay(K,who,text,secs)`: a subtitle (`#shortSub`, also drawn into recordings by `recDraw`) plus a synthesized voice (`edVoice`); sounds are `edSfx`. The carved faces stay generic: never name or copy the real people.

## Kaiju Protocol (the Void Titan Shorts)

Search for `// ================= KAIJU PROTOCOL: TOKYO UNDER ATTACK`. Episode 001 is `act:'kaiju1'`, Short `SHORTS.kaiju` (file `kaiju-protocol-001-tokyo-under-attack`), 60 s by default, vertical, no closing caption.

- One demo-only world, `kpWorldGen` (160×104×160, no portal block): night Tokyo on land at z<100 (Shinjuku towers in the northwest, neon Shibuya and the scramble crossing at `KP.sc`, Tokyo Tower `kpTower` at `KP.tw`, the docks and cranes, the Rainbow Bridge `kpBridge` at `KP.br`), the bay to the south and Odaiba in the far corner. Every building is listed in `KP.blds` (`kpBld` returns its box; `kpBldAt(x,z)` finds one). The Void Ark (`kpArk`, at `KP.sp`) and its genetic lab (`kpLab`, at `KP.lab`) are built far above the city.
- New blocks for it (hidden from the hotbar): the five `neon_*` colors and `lit_window`. They use `glow:2`, which lights a face at 2.4 brightness, so neon still shines when the city's night tint (`blockMat.color`) darkens everything else.
- The Void Titan is `kpTitan()`: boxes on pivots (Komodo head and jaw, gorilla chest and arms, an eel's glowing plates `Ti.plates` and tail), scaled by `KP.TS`. `kpPose(Ti,dt,A)` takes A = walk, roar, punch [arm,f], swipe, reach [arm,f], blast, stagger, twist. `kpTiPt(K,part)` gives a world point (chest, head, mouth, fistL, fistR, tail). `K.charge` lights the plates one by one, `K.glowAll` makes the whole body glow.
- The script, in 30-second time (`T`), is `kpPilot` (the hero's part is `kpHero`), `kpTick` runs the places and effects, `kpCam` picks the shots (it lifts the camera out of any block it lands in, but check that buildings don't block the view). Destruction breaks real blocks: `kpCarve` (a body pushing through), `kpCollapse` (a building sinks floor by floor), `kpGrab`/`kpChunkTick` (a block of a building thrown as one piece), `libBlast` for stray arrows. Also `kpWave` (rings and crests that toss the ships `kpShips` and spray the shore), `kpFling` (cars `kpCars`), `kpArc` (electric arcs), `kpZapAt` (his bolts), `kpStrike` (lightning), the big screens `kpScreen` ('ad' or 'alert').
- Sound is `kpSfx`; the score is `kpMusic` and `kpBraam`, both quiet when `odUserSong()`.
- Taking over (`kpPlay`, `kpPlayTick`): you fly with the exploding bow and the Titan keeps fighting, turning to face you and firing bolts; arrows that hit it make it stagger.
- Camera lessons: the Titan is about 70 blocks tall, so close shots of it fill a vertical frame with one color. Frame it from 40+ blocks away, from over the bay (z>110 is open water), and from above the rooftops when inside the city. Additive glow sprites and fire puffs near the camera wash the frame out; keep them small for close shots.
