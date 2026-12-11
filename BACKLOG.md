# The Scenic Route: backlog

Updated 2026-12-11 for v0.11.0. BC decides the order.

Sources reviewed: art of rally (Funselektor), over the hill (Funselektor and Strelka Games), Slow Roads, Easy Breezy Drive, Easy Delivery Co. and round-ups of relaxed driving games.

## Done

- v0.11.0 (2026-12-11), Cherry Blossom Hills (BC, 2026-12-10: "Cherry Blossom Hills"): the seventh biome from the biome plan, with pink and pale blossom trees, falling petals (half on Picture Low or Battery saver), a new main road, a seventh lap circuit, 34 new finds (232 in all) and its own song, "Happy, but a little off" by Holizna (CC0). Fresh review (G7.14): no must fix, should fix items fixed.

### Judgment calls in v0.11.0 (BC to confirm or change)

1. The ground stays green with pink trees. A pink ground tint blended to a dull beige, so it was left out.
2. Patch.gg had no butterfly, kite, lantern or koi pictures. The 34 finds are farm animals, garden life, blossom and spring flowers.
3. Some pictures may read oddly: Yarrow, Husky Pup, Bamboo and Wreath. Swap any you dislike.
4. Some Snow Pass finds moved to new spots, because the pass now shares an edge with the new hills. Saves keep every find.
5. Old saves keep Grand Tour and Circuit Master if already earned with six biomes.
6. The song was checked for level (-18 LUFS) but not listened to in full. Its loop seam is unchecked.
7. The Map shows the new biome in green, from its grass colour.

- v0.10.0 (2026-12-09), Find your way (BC, 2026-12-09: "yes start .10.0"): map screen with finds left per biome (item 25), fast travel to visited circuits (29), finder arrow, off by default (26). Map on N and D-pad down, in Change controls. A message when a circuit joins the map. Fresh review (G7.14) findings fixed.

### Judgment calls in v0.10.0 (BC to confirm or change)

1. Finder arrow is off by default, so the hunt stays your choice.
2. The arrow is a 2D gold chevron on a ring around the car, not a 3D arrow on the road: from the high chase camera a 3D one would be a few pixels across.
3. A circuit counts as visited within 60 m of its gate. Old saves start with none.
4. Fast travel lands about 26 m before the gate, facing it. The lap starts when you drive through.
5. The map is drawn from the game's own ground colours, with the six circuits in red when visited and grey when not.

- v0.9.1 (2026-12-08), Smoother drive (BC, 2026-12-08: "0.9.1 fixes first", after a whole-game review): loading screen (item 30), messages queue (42), landing and lap sounds (43), knocked cones and boards go back when you drive away (55), the phone buzzes (vibrate permission, kit 1.23.0 finding), a slot's ghosts go with the slot, the best lap and its ghost save together, Reset car stops a lap, auto drive backs out when stuck, a ghost switched on mid-lap shows at once, letters always get a road spot. Kit 1.29.0. Fresh review (G7.14): no must fix, two should fix items fixed.

### Judgment calls in v0.9.1 (BC to confirm or change)

1. Auto drive unstick: while backing up the wheels turn away from the road, so the nose swings back toward it. Third stuck in a row resets the car.
2. A message sent while the game is paused waits in the queue and shows on Resume. Going to the title card clears the queue.
3. Reset car also disarms the lap gate, so a reset onto the gate starts no lap.
4. Cones and boards go back only when the car is over 120 m away. A far camera may see one stand back up.
5. Test drives keep their ghosts in slot 0, which no player save uses.

- v0.9.0 (2026-11-20): ghost car of your best lap on each circuit (items 48 and 15), with a Settings switch. Handling, chase camera, jumps, drifts and lap timing now from kit 1.21.0 (K5, K11), same drive as 0.8.3. No 60 frame cap on phones (G6.20). The version shown in game fixed (0.8.3 showed 0.8.2). BC, 2026-11-20: "move to updating scenic route first".

- v0.8.3 (2026-11-19): Godot 4.7.2 (G6.19), no change to play. BC's Needs work on drive feel and jumps waits for his details.

- v0.8.2 (2026-11-18): start screen title (G5.21 Title, asked for by BC). The name sits in the dead center, above the buttons, in Righteous (SIL Open Font License 1.1), on the start screen, the game page and the Game Shelf card. Kit 1.15.0.

- v0.8.1 (2026-11-18): start screen music (G5.21, asked for by BC). The title track is "Summer Day" (Kevin MacLeod, CC BY 4.0), `audio/title.ogg`. The biome music fader plays it while the start screen shows and fades into the biome's song on Play. On Android and desktop it starts with the start screen, in a browser on the first press. No two games share a title track.

- v0.8.0 (2026-11-18), Release 8 (Back at the top and both orientations, kit 1.13.0): Back at the top left of Settings, the slot list, How to play and the Journal (asked for by BC, G5.30). Plays fully upright and sideways (asked for by BC, G6.18): an upright camera with a narrower side-to-side view so the car keeps its size, the Menu row under the speed readout and the lap clock under it. Turning the phone mid-drive keeps the drive. `tests/orient_test.py` and `tests/look_shot.gd`.

### Judgment calls in v0.8.0 (confirmed by BC 2026-11-19)

1. Upright, the camera keeps a 40 degree side-to-side view (landscape shows about 51). The car stays about the same size and more road shows ahead. BC to judge on a phone.
2. The Journal and How to play keep their header at the top: Back on the left (was Close on the right).
3. The Menu row and Menu button fade out while the Journal or How to play is open, so only Back shows at the top.
4. Touch steering reach now uses the short side of the screen, so an upright drag steers as far as a sideways one.
5. The APK turns with the phone but follows Android's rotation lock (fullUser).
6. Version 0.8.0, a minor: new layouts and camera (G6.11).

- v0.7.0 (2026-11-18), Release 7 (standards review, kit 1.12.0): Records page for the 15 achievements and 7 stats, Change controls with Gas Hold or Toggle, Picture and Battery saver, backup codes, old-save checks, an error log and music at one loudness level.

- v0.1 Car feel test: one car, test ground, three handling choices, touch, controller and keyboard.
- v0.1.2 Camera pulled back and raised to match BC's art of rally reference photos.
- v0.2 The world:
  - Three biomes on one 1.3 km map: Pine Lakes (gravel, lakes), Golden Hills (tarmac) and Snow Pass (packed snow).
  - A 3 km main loop through all three, plus two roads across the middle.
  - Water. A swim puts the car back on the road.
  - 100 things to find: the six letters S-C-E-N-I-C and 94 keepsakes with pictures from Keeper of the Hollow.
  - Journal, find counter and a save file.
  - Music from the Patch.gg library, one track per biome.
  - Auto drive: the car works gas and brake and slows for bends. The player only steers.
  - First Android APK and a game page with Play and Download buttons.
- v0.2.1 Removed the light beams over finds (playtest: they looked like a line in the air). A ground glow marks finds instead.

- v0.3 Red Desert and things to do (playtest requests from BC):
  - Red Desert biome, 33 new finds (133 in total), one more Patch.gg song.
  - Ramps with jump distance and a best jump record. Cones to knock over.
  - A lap circuit in each biome with a lap clock and a saved best lap.
  - Records: best laps, best jump, longest drift, top speed and miles driven.
  - Bridges with decks and railings. Road works with cones and barriers.
  - Drift button made much stronger. Works with auto drive.
  - Road fixes: junction flicker on phones, colour blending between biomes, surface label.

- v0.4 Autumn Woods and more to do:
  - Autumn Woods biome, 33 new finds (166 in total), a Patch.gg song and a fifth lap circuit.
  - Broken bridges to jump. 15 achievements. A Christmas theme that turns on and off.
- v0.5.3 Standards catch-up (no new roads or biomes): the shared Settings menu (Music and Sound in five levels, Full screen, Frame rate, Rumble, Auto drive, Camera, Handling, Christmas theme, Text size, Reset settings), five save slots with Delete, pause while any panel is open and when the controller drops, the Menu row Resume, Settings, How to play, Journal, Reset car, Title, a How to play page, full Xbox controller play (journal moved to D-pad up), controls on the title card for the device in use, rumble on big jumps and finds, Tester tools behind a code, Copy bug report, its own app icon, a privacy page, GitHub Releases, source moved to the private repo, kit 1.8.1. Closes items 34, 36 in part, 37, 40, 41 in part, 54 in part and 67.
- v0.5.2 Engineering standards: `STANDARDS.md` and `STANDARDS_OVERRIDES.md` added. HUD keeps inside the screen's safe area, saves are written whole and on pause or close, 60 frames a second cap and lighter 3D drawing on phones, smoother motion on fast screens, touch pads hide for keyboard and gamepad, Android back button opens the menu, journal no longer runs off the screen.
- v0.5.1 Fixes from playtest: joining roads tuck in under the main road with no blunt ends, railings keep clear of junctions, and grass, sand and deep snow no longer slow the car, so off-road run-ups and jumps work.
- v0.5 Coast Road biome: shore road, palms, the sea, a circuit, a Patch.gg song and 32 new finds (198 in total, all new pictures from Patch.gg).
- v0.4.2 One Menu button at the top right opens the row of options (BC's request). First game standards handoff zip.
- v0.4.1 Fixes from playtest: clean roads (raised road beds with their own collision), solid railings, trees, rocks and bushes.
- v0.5.4 (2026-11-16), sound fix (BC 2026-11-16: no music in the browser). The Music and Sfx buses come from `default_bus_layout.tres` instead of `AudioServer.add_bus()` at runtime, which left every sound silent in the browser build. New `tests/audio_test.py` measures the page's real sound output. Version code 11.

- v0.5.5 (2026-11-16), browser crash fix: the Sfx bus in `default_bus_layout.tres` had no send. Godot 4.6's `set_bus_layout()` looks each send up before the bus exists, so an empty send read past the end of the bus list at random: "memory access out of bounds" on startup (seen in Lo-Fi League on the Retroid Pocket Flip 2). Sfx now sends to Master, which also routes the sound effects in the browser. `tests/audio_test.py` fails on a bus with no send. Engine moved to Godot 4.6.3. Version code 12.

## Now

- Next release: BC picks. Choices: Tropical Island (the next biome, about 34 finds), car select and paint (items 1 and 2 under Asked for by BC), signposts at junctions (28), journal by biome with hints (27), or drive feel and jumps from BC's notes.
- Done in v0.11.0: the three game page pictures are new, from this build (G1.13). The Game Shelf card picture is Cherry Blossom Hills from 2026-12-11 (BC: "you can choose the shelf pictures this time").
- Notes from the 0.9.1 fresh review: a landing at a lap gate cuts the lap chime (one chime player), "Back on the road" twice in a row shows twice, a restored backup code keeps that slot's old ghost files on disk (hidden by the time match), no test drives the real Tester tools paths that delete ghosts.
- Notes from the 0.11.0 fresh review: no test key goes to Cherry Blossom Hills (Tester tools does), petals could skip their tick when faded out, petals start above the camera and some end under the ground, `--track=` in look_shot.gd has no range check.
- Still waiting on BC's details: drive feel and jumps (Needs work, 2026-11-19).
- Done in v0.9.0: full screen by default in the browser (kit 1.17.0) and no 60 frame cap (G6.20).
- Playtest sweep results (BC, 2026-11-19, 8:59 PM):
  - Good: upright view and upright touch steering.
  - Needs work (details asked): overall drive feel and jumps.
  - All judgment calls from v0.6.0 to v0.8.0 confirmed.

## Asked for by BC (2026-11-14), not built yet

1. Multiple cars to select from.
2. A colour wheel to paint the car.
3. Car upgrades to make them faster.
4. A proper game startup menu: Start, select a car, game saves (save slots), settings and quit. Save slots and Settings are done in v0.5.3. Car select is still to come. Quit: a browser and an Android app close from outside the game, so there is no Quit button.
5. Suno music, first in line (BC, 2026-11-16, waits on G8.7). One track per biome made for this game: Pine Lakes, Golden Hills, Snow Pass, Red Desert, Autumn Woods and Coast Road. Today it shares four Holizna tracks with Lo-Fi League.

## Quality of life review (2026-11-14)

A review of the whole game at v0.5.1, aimed at smoother play and reasons to come back. BC picks by number.

Finding your way
25. Done in v0.10.0. Map screen: your position, roads, circuits, ramps and how many finds are left in each biome.
26. Done in v0.10.0. Finder arrow: a small arrow or a warmer and colder chime that points to the nearest thing you have not found. On and off in the menu.
27. Journal by biome, with each item's name and a hint for the missing ones.
28. Signposts at junctions that name the biome or circuit each road leads to.
29. Done in v0.10.0 (circuits only). Fast travel from the map to any biome or circuit you have visited.

Starting and stopping
30. Done in v0.9.1. Loading screen with a progress bar while the world builds. Today the screen sits blank for a few seconds.
31. Start where you left off: save the car's position and the biome.
32. First-run tips: three short cards for steering, the menu and finds.
33. "What is new" card after an update.
34. Done in v0.5.3. Pause while the menu or journal is open.
35. Save backup code, so progress moves between phone, Retroid and browser.

Controls and comfort
36. Settings page: steering sensitivity, camera distance, button size and left-handed touch layout.
37. Done in v0.5.3 as five levels each for Music and Sound.
38. Camera option that stays pointing north, for players who dislike the swing.
39. Picture quality setting: shadows off and fewer trees for slower devices.
40. Done in v0.5.3: Rumble on big jumps and finds, on and off in Settings.
41. Larger text option and glow colours that work for colour-blind players.

Feedback while you drive
42. Done in v0.9.1. Messages queue up. Today a new message replaces the last one, so an achievement hides a jump result.
43. Done in v0.9.1. Sounds for a jump landing, a lap start and a lap finish.
44. Lap clock shows the gap to your best while you drive.
45. A find chime that rises in pitch as a biome's set nears completion.

Reasons to come back
46. Daily goals with no penalty: find three things, jump 300 feet in total, drive two miles.
47. Medals on each circuit against set times (bronze, silver and gold), still with no opponents.
48. Ghost car of your best lap. Done in v0.9.0.
49. Rewards for finds, letters and achievements: paint colours, stickers and cars.
50. Hunt again: reset the finds and shuffle where they hide.
51. Stats page: totals, percent complete for each biome and time played.
52. Photo mode with a shareable picture.
53. Time of day and weather that change from visit to visit.

Housekeeping found in the review
54. Remove the number-key test shortcuts from release builds. They let a player trigger Grand Tour without driving. Done in the source on 2026-11-15 for G7.8: test keys work only with `?test` or in the editor. Ships with the next release.
55. Done in v0.9.1. Cones and boards stay scattered until the game reloads. Put them back when you drive away.
56. The open menu needs two rows on some screens. Group options or shorten labels.
57. Bridges sit on raised banks. Build true spans.
58. Item pictures come in mixed styles. Redraw or replace the odd ones.
59. The download is large (about 45 MB in the browser). Look at trimming it and at an install-to-home-screen option.

## Ideas to choose from (BC picks, then they move up)

Cars and garage
1. Garage screen: pick a car, paint it and see its stats.
2. Unlock cars by finding letters or keepsakes.
3. Stickers, numbers and stripes.
4. Horn and headlights buttons.

World
5. Day and night with headlights and glowing windows.
6. Weather: rain, fog and snow that come and go.
7. Villages with houses, barns, fences and signposts.
8. Wildlife beside the road: deer, sheep and birds.
9. Tunnels, hairpins and a mountain switchback road.
10. A ferry or a train crossing to watch.

Things to do
11. Map screen with fast travel to circuits, ramps and biomes.
12. Photo mode with a free camera.
13. Delivery errands with no timer: carry a parcel between villages.
14. Stunt park: a loop of ramps, a jump over water and a drift zone.
15. Ghost car of your own best lap on each circuit. Done in v0.9.0.
16. Daily find: one keepsake glows gold each day.
17. Hay bales, signs and snowmen to knock over.
18. Coins or stars along the roads to spend on upgrades and paint.

Comfort
19. Done in v0.4.2: one Menu button opens the options.
20. Settings: camera distance, steering sensitivity, touch layout and picture quality.
21. Full autodrive that also steers.
22. Radio: skip track and pick a song.
23. Controller vibration.
24. Replay of your last jump.

## Now: ideas from the early polish list (BC picks)

1. Roadside dressing: marker posts, fences, barns, cabins, hay bales and signposts (seen in the reference photos).
2. True bridges over open water (today they sit on a raised bank), plus hairpins and dirt side tracks.
3. Signposts and a map screen so circuits, ramps and biomes are easy to find. Fast travel to each circuit.
4. Day and night cycle with headlights. House windows glow at night (art of rally does this).
5. A reward for finishing S-C-E-N-I-C (a new car).
7. More stunt fun: loops of ramps, a jump over water, hay bales and signs to knock over, a drift zone.
8. Test the Android APK on the Retroid and a phone. Tune touch layout and speed from the results.

## Next: Things to find

1. Cassette tapes hidden around the map. Each one unlocks a new song (art of rally free roam).
2. Letter hunt per biome, so each new biome opens after its own set (art of rally uses R-A-L-L-Y).
3. Viewpoints: park at a marked spot for a wide camera shot and a stamp (art of rally free roam views).
4. A hidden car to find in each biome. Finding it unlocks it (art of rally hides a van).
5. Journal by biome, with names and a hint for each missing find.
7. Weather: clear, rain, fog and snow. Changes on its own and can be picked in the menu (art of rally has rain, fog, snow and night. over the hill has dynamic weather).
8. Photo mode: free camera, hide the HUD and save a picture (art of rally, most relaxed driving games).

## Later

Cars
1. More original cars inspired by the 1960s to 1980s: hatchback, coupe, estate, small van and a 4x4.
2. Paint booth: body colour, stripe and number (art of rally has liveries and a paint booth).
3. Unlock cars by exploring, never by winning (over the hill unlocks vehicles through exploration).

World
4. More biomes, one per release, in this order: desert, autumn forest, coast road, cherry blossom hills, tropical island and savanna. See the biome release plan.
5. Seasons for each biome and a time-of-day picker (Slow Roads lets players set season, weather and lighting).
6. Landmarks worth a detour: lighthouse, windmill, waterfall, castle ruin and a mountain tunnel.
7. Wildlife beside the road: deer, sheep and birds that move off as you pass.
8. Rougher ground: mud, shallow fords and rock tracks for the 4x4 (over the hill).
9. Spectators and banners at village corners (art of rally).

Relaxing features
10. Radio: stations, skip track and found cassettes as a playlist (round-ups name chill radio as a key feature).
11. Full autodrive that also steers, so you can sit back and watch (Slow Roads and round-ups). Auto drive for the pedals shipped in v0.1.3.
12. Rest stops: campfire or bench where time passes and the camera drifts.
13. Gentle errands with no timer: deliver a parcel, give a villager a lift (Easy Delivery Co.).
14. Odometer and trip log: distance driven, biomes visited and roads completed.
15. Stamp card for small feats: drive at night, in fog, in snow, hold a long slide (art of rally achievements, with the timed ones left out).
16. Replay: watch your last two minutes from a film camera (art of rally).

Comfort and platform
17. Settings: camera distance, steering sensitivity, touch layout, controller remap and picture quality.
18. Vibration on controller and phone for gravel and landings.
19. Skid marks and better dust, snow spray and rain splash.
20. Google Play listing and a free demo.
21. Meshy or Patch.gg models for cars and buildings once the look is settled.

## Not planned (they break the pillars)

1. Career mode with stages and rankings against others (art of rally). Personal lap times on circuits shipped in v0.3 at BC's request.
2. Car damage (art of rally).
3. Daily and weekly leaderboards (art of rally).
4. Opponent cars.
5. Online co-op (over the hill has 1 to 4 players). Large build. Revisit only if BC asks.

Possible gentle versions if BC wants them later: a personal stopwatch on a loop with no ranking, or cosmetic mud on the car that washes off in water.

## Decisions from BC (2026-11-16)

- Fix the browser crash. Upgrade to Godot 4.6.3. Release the two games with the Sfx gap: Lo-Fi League and The Scenic Route.

## Decisions from BC (2026-11-14)

1. Finds: the goal is 300 in total. Today there are 100.
2. Music: tracks from the Patch.gg library only. No code-made music.
3. Biomes: add them in the order listed under World, one new biome per release.
4. The Scenic Route and Keeper of the Hollow stay separate worlds. Item pictures are shared. Nothing else is.
5. Find pictures beyond the Hollow set come from the Patch.gg library.

## Biome release plan (one per release)

Each new biome brings its own road, look, one Patch.gg song and about 33 new finds. Six biomes take the count from 100 to 300.

| Release | Biome | Finds after release |
|---|---|---|
| v0.3 (done) | Red Desert | 133 |
| v0.4 (done) | Autumn Woods | 166 |
| v0.5 (done) | Coast Road | 198 |
| v0.6 (done in 0.11.0) | Cherry blossom hills | 232 |
| v0.7 | Tropical island | 266 |
| v0.8 | Savanna | 300 |

Open points on this plan:
- Pictures: every Keeper of the Hollow item picture is now used. The next 134 come from Patch.gg sprites (BC, 2026-11-14). The first 12 shipped in v0.4. Their styles vary, so each batch needs a look from BC. Each one is listed in CREDITS.md with its licence.
- Map size: the world must grow with each biome. The far camera and the phone need a speed check as it grows.

## Standards open items (from STANDARDS_OVERRIDES.md, every open item as of 2026-11-15)

60. Measure triangles, draw calls and memory on a phone against the budgets.
61. Tune a prop cull distance for the far camera on a phone.
62. Pool collected finds and floating messages instead of freeing them.
63. Build the Christmas hat material at startup.
64. Name element types on the remaining dictionaries and arrays.
65. Check music bitrates and sound effect sample rates against the standard.
66. Browser saves: time how long a save takes to reach the browser store on a real phone. It took about 10 seconds in the test browser.
67. Done in v0.5.3 for the new standards test (`tests/std_test.py`). `web_m1.py`, `web_std.py` and `web_dress.py` still use wait times.
68. G6.6: check collision on every small prop. Trees, rocks, bushes, railings, cones and boards have it today.
69. E1.3: the world, the car and the HUD each run an always-on loop. Change them only if a phone shows lag.
70. E1.5: world-building code that runs once at startup still uses `distance_to`.
71. E2.4: measure the overdraw of the see-through glow under each find.
72. G10.1: the car moves with Jolt and the game has its own driver bots. Pull any new shared piece the kit gains.
73. Real device check: a phone, the Retroid, an Xbox controller and sound. Nothing has been tried on a real device yet (G7.10 is not in use, BC tries each build).

## Judgment calls made in v0.5.5 (BC to confirm or change)

1. Godot 4.6.3, the newest 4.6 patch, instead of 4.7. The engineering standard says Godot 4.6, so no override is needed. 4.6.3 alone does not fix the crash.
2. A patch number (v0.5.5) for the send fix and the engine change only. No other change rides along.
3. The crash was seen in Lo-Fi League, not in this game. This game had the same gap, so it got the same fix. The cause comes from reading Godot's source.

## Judgment calls made in v0.5.4 (BC to confirm or change)

1. A patch number (v0.5.4) for a sound fix only. No other change rides along.
2. The engineering rule Home by Dusk proposed (E6.8: buses come from `default_bus_layout.tres`, never `AudioServer.add_bus()` at runtime, and every release measures real page sound) stays Proposed. Not in force until BC approves it.
3. The sound test lives in this game's `tests/` for now, not in the shared kit. Moving it to the kit is a kit change for BC to approve.
4. The sound test checks one moment: the first click and Enter on the title card. It does not walk every area.


## v0.6.0 (2026-11-17, Release 6)

- Shipped: the shared start screen (G5.21, kit 1.10.0) with this game's own painted scene (`scripts/title_art.gd`). Continue only when there is something to continue, Play opens the slot list, Settings, Quit off the web. Long key lists, tips and credits left the start screen.

### Judgment calls in v0.6.0 (confirmed by BC 2026-11-19)

1. The controls line on the start screen is cut to the main keys and buttons. How to play keeps the full list.
2. The Game Shelf card shows gameplay (BC, 2026-11-17: picked from three options).
3. Play, then a slot, starts driving at once after the world is rebuilt for that slot.

## v0.7.0 (2026-11-18, Release 7)

- Shipped: Records page (15 achievements, 7 stats), Change controls with Gas Hold or Toggle, Picture and Battery saver, backup codes, old-save checks, an error log and music at one loudness level (G5.28). Kit 1.12.0.

### Judgment calls in v0.7.0 (confirmed by BC 2026-11-19)

1. Kit 1.12.0, not the newest 1.13.0. Kit 1.13.0 brings Back at the top (G5.30) and the portrait layout (G6.18). Both come with this game's Release 8 work, so the panels change once.
2. The standards browser test failed last night on an old web export made before the kit talk box fix. A fresh export passed all 42 steps. No game code changed for it.
3. The Game Shelf card keeps the gameplay picture BC picked on 2026-11-17. Only the version and the time changed.

### Open items from v0.7.0

1. Start screen motion (rain shower and rainbow) and the title track Summer Day (G5.21). Next release.
2. Release 8: Back at the top and both orientations (kit 1.13.0, G5.30, G6.18).
3. The start screen's keyboard line wraps with a dot at the start of its second line in a wide window.

