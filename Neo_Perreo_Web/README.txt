NEO_PERREO_SUB_TEST_V6 - the website with the 3D runner, made lighter and faster for phones
===========================================================================================
(same game as v5 - nightclub from 100, crowd, bars, tacos, palms - tuned for phone browsers)

WHAT V6 CHANGED FOR PHONES (measured with a simulated mid-range phone)
- Page: index.html 459 KB -> 86 KB (the background pattern mask was stored twice; now once, as a much
  smaller PNG with the exact same mask). Page images 345 KB -> 168 KB, pixel for pixel identical.
- Dog: game/neo_dog.glb 458 KB -> 287 KB, looks and moves the same (texture 512 instead of 1024, animation
  data for bones that never move removed). Script: _dev/dog/scripts/optimize_glb.mjs.
- First visit download: about 2.0 MB -> 1.3 MB.
- Opening the game: the page now builds the game quietly in the background after it has preloaded it
  (textures, models, all shaders compiled, one hidden frame drawn). Tap on the bone -> game on screen:
  about 1.2 s -> 0.12 s on the simulated phone. (Skipped on phones with very little memory and on data saver.)
- Fewer shader programs (22 -> 17), so building is quicker too.
- Phones render at 1.5x pixel density (was up to 2x): about 45% fewer pixels per frame, still sharp.
  Slow phones still step down further automatically.
- 120/144 Hz screens: the game draws 60/72 frames per second instead of 120/144 (saves battery).
- Lighter 3D: up to ~44,000 triangles per frame in a busy club (was ~77,000): simpler bar islands
  (box bottles, fewer of them), lighter ceiling trusses, shot glasses with fewer faces.
- Only the parts of the object lists that are in use are sent to the graphics chip each frame.


UPLOAD
Everything in this folder except _dev/ : index.html, the PNGs, El_Hueso.mp3,
favicon.png, favicon.ico and the game/ folder.

THE GAME
- Opens full screen when someone taps "El hueso" (the El Hueso sound still plays first).
- Phone: swipe left/right = change track, swipe up = jump, swipe down = roll.
  Computer: arrow keys or WASD, space = jump, Esc = close, P = pause.
- 3 tracks, coins, trains (some with ramps you can run up and along the roof),
  barriers to jump over (orange stripes) or roll under (pink sign with green arrows),
  trains that drive toward you later on, speed goes up over time.
- Running into the side of a train only bounces you back; running into the front ends the run.
- Game over shows score, coins, best score, "Play again" and a ticket button
  (same link and price as Buy Tickets, from the NP settings at the top of index.html).
- Best score and mute are saved on the phone. The game pauses when the app goes to the background.
  The phone's back button closes the game instead of leaving the page.
- game/np-runner.js is the whole game (three.js included): 780 KB, about 207 KB with gzip
  (three.js itself is ~620 KB of that; it doesn't get smaller). Let the web host send it gzip/brotli
  compressed (most hosts do this automatically).
  The page loads it 2.5 s after it is ready (not with data saver), or right away on the first tap.
- game/neo_dog.glb is the real dog (460 KB): your Tripo-rigged model with 5 new moves (run, jump, roll,
  intro face shot, crash). The run is a real dog gallop: the back bends and stretches with every stride,
  long reach, head stays level, ears and tail follow. Tripo had glued the tail to the root, so it got its
  own bones. It starts downloading together with the game; until it is there, the old box dog runs instead.
  Sunglasses frames are green and the teeth ivory (no white), the pink fur is a bit brighter.
- Rig, Blender file and build scripts: _dev/dog/ (your Tripo file is _dev/dog/Neo_Dog_Rig_tripo.glb).
- What changed from v4 (in v5): club from 100, coins at the start, dancing crowd, pole dancers, lounge tables,
  360 bars + long tables with people instead of containers, blue glass vodka shots, shots kept away from
  obstacles. game/np-runner.js, GAME_SRC v=16, _dev/src. Then tacos, tilted floating items, potted palms.
- Bug fixed: the very first coins of a run were never drawn (they were collected, but invisible).

THE NIGHTCLUB (from score 100)
- At 100 the dog runs through the club door: a dark building front with the Neo Perreo logo, neon door
  frames (pink, orange, green) and two angular bones. The stretch through the door is always free.
  Before the door it is the subway with gold coins only (now also right from the start).
- Inside it stays the club for the rest of the run. The room is wider than the tracks: on both sides a
  dancing crowd (3 rows of people, placeholder figures until the real sprites come), LED dance floor tiles
  under the tracks, LED triangle walls, the logo and bones high on the walls, trusses with moving light beams,
  plants along the walls. Lights change on a 124 bpm beat (about 2 per second, under the 3-flashes-per-second
  limit for flashing light) and never flash the whole screen. No white.
- Obstacles:
    jump over:   lounge table with two stools (bright pink top, pink glow on the floor, no warning stripes),
                 stacked beer crates, a subwoofer (these two keep the orange warning pattern)
    roll under:  a banner hanging from a truss (green arrow)
    go round:    pole-dance podium with a dancer, potted palm (orange outline on the floor)
                 (both never on the free path),
                 360 bars (counter all round, lit back bar with bottles, people on stools) and
                 long tables (shots and bottles on the table, people on benches taking shots, someone
                 cheering at the head). Both have an orange outline on the floor so you see them coming.
  Nothing drives toward you in the club, there are no containers, trains or ramps in there, and you don't
  run on top of the bars/tables.
- Coins are shot glasses in the club: blue-tinted glass with clear vodka (glass clink sound, shot icon in the
  score bar). They still count as coins. No shot sits right in front of, behind or under an obstacle in its lane
  (shots on top of a bar are fine).
- Bonus items (no effect yet): cocktails (pink angular glass with lime and umbrella), beer, joints and tacos
  (angular shell with meat, lettuce, salsa and onion; crunch sound). In the club: 50% cocktail, 15% beer,
  15% joint, 20% taco; they come a bit more often there. All items float, lean over and spin.
- The crowd: crowd sprite sheet in src/club.js (crowdAtlas): 16 figures x 2 poses (10 crowd, 2 pole
  dancers, 4 sitting with a shot glass), 64x128 px each. All people are ONE instanced mesh; pose switching and bouncing happen on the
  graphics chip (shader), so the crowd costs no work per frame. Real sprites: replace that sheet (same layout:
  bottom row pose A, top row pose B) and keep the rest.
- Everything angular (no curves), in brand colours. Level rules unchanged, so there is always a way through;
  autopilot past 1800 points without dying.

CHANGING THE GAME  (_dev/)
- src/logic.js  rules: speeds, jump height, lanes, level generator
- src/view.js   3D: subway, dog model, trains, barriers, coins, colours, camera
- src/club.js   the nightclub: door, room, lights, plants, crowd, club obstacles, shot glasses, cocktails
                (CLUB_AT in logic.js = the score where the club starts)
- src/util3d.js small shared helpers (colours, pools, warning stripes, the bone shape)
- src/main.js   screen, controls, score, sounds
Build (needs Node.js), inside _dev/:
    npm install
    npm run build        -> writes ../game/np-runner.js
After a new build, raise the ?v= number in index.html (GAME_SRC, now v=17), so phones load the new file.
A new dog file: also raise neo_dog.glb?v=8 in src/main.js and rebuild.
    npm test             -> an autopilot plays 10 runs of 5 minutes to check there is always a way through
    test/browser/        -> scripts for screenshots / a video of the game (see the README there)

Duck signs (high barriers, roll under): neon frame + big green down arrow that bobs, on the side he runs into.
(Before, the frame sat on the back of the sign, so from the front it was a blank dark block.)

Bonus items: now and then the last coin of a coin line is a beer bottle or a joint (about one every 10-15 s,
always on the safe path). Collected like coins, with their own sound; counted in G.items, no effect yet.
They use their own random numbers, so the levels themselves stay exactly the same.

Side walls: built in 8-unit bays with a shallow neon pilaster on every bay edge. Bays alternate the Neo Perreo
logo (straight on the wall, no frame, real proportions) and your angular El Hueso bone outline, placed so no
pilaster can ever cover them (also after long runs). Colours alternate on both walls: each bay's neon band and
bone cycle pink, green, orange, and each pilaster strip takes the colour neither neighbouring bay uses.
No curves in the wall design.
