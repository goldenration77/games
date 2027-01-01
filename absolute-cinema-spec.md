# Absolute Cinema — Stickman Edition

Catch falling film frames by raising a stickman's arms into the pose, and drop the arms before a spoiler lands in the frame.

## Concept

You are a stickman in a dark cinema. Scenes drop from the top as golden film frames. Hold the pose to open a viewfinder above your head; anything that falls into it is caught. Red spiked SPOILERs fall too — if one enters an open viewfinder it costs a reel. The run is four named acts; clear the last one to reach ABSOLUTE CINEMA. Core verb: **frame** (pose / unpose at the right moment).

## Meme emotes

Eleven emotes, drawn in canvas (no images, no network): Absolute Cinema pose, Troll, Doge, Pepe, GigaChad, Pog, Stonks, Sus, Skull, Moai, Clown.

| When | What fires |
|---|---|
| Every 4th catch (each multiplier step) | a random emote pops at the catch point, 20 px, 0.9 s |
| Combo 8, 16, 24 … | a 46 px emote above the banner word (PEAK!, BRAVO!, …) |
| Spoiler caught | the Clown emote, 18 px |
| Act cleared | 5 random emotes across the top when play resumes |
| Win | the 8-emote row along the bottom of the result screen |
| Loss | one Clown emote at the bottom |

## Random meme animations

29 canvas-drawn animations fire at random while you play, behind the action (alpha 0.72, so they never hide a falling frame). First one 2.5 s into a run, then one every 4–9 s, at most 2 on screen, each lasting 1.2–1.7 s.

Each one now draws inside a **GIF card**: a dark plate with a white border, a corner GIF badge, and the animation clipped inside and looping twice (one-shot for the moving ones — troll, sus, moai, skull, stonks, nyan, bf).

**Sounds.** Every animation has its own synthesised WebAudio cue (no audio files): boing for Pepe/Pog/Sike, vine-boom for Bruh/Oof/Based/Ratio/Cope, sheesh sweep, clown honk, cash ping for Stonks, bass for GigaChad, thud for Moai/Coffin, nyan arpeggio, rick arpeggio, sizzle for This Is Fine, whoosh for Distracted, bonk click, chime for W/No Cap. Spoilers add splat, burp and junk-clatter. The BURP spoiler plays a continuous 1.15 s burp — a sawtooth whose pitch and gain are set-curve wobbled through 5 pulses (burrrppp burrrrrpppppp) under a closing low-pass filter.

- **Meme faces (11):** Absolute Cinema pose, Troll ("U MAD?"), Doge ("SUCH CINEMA"), Pepe ("FEELS GOOD MAN"), GigaChad, Pog, Stonks, Sus (walks across), Skull (drops and bounces), Moai, Clown (spins in).
- **Scenes (5):** Nyan Cat with rainbow trail, Rickroll ("NEVER GONNA GIVE YOU UP"), Coffin Dance, This Is Fine, Distracted Boyfriend.
- **Stamps (13):** SHEESH, BRUH, OOF, BASED, L + RATIO, SIKE, W, EMOTIONAL DAMAGE, BONK, IT'S FREE REAL ESTATE, NO CAP, COPE, SKILL ISSUE.

Each one is placed at a random spot inside the playfield, clamped so a wide stamp cannot run off the screen edge.

## The slap

Two things freeze the game for 0.95 s and slap the stickman:

- **Any spoiler caught** (red SPOILER or green BURP) — an orange stickman sprints in from the right, swings a raised arm down at 0.22 s, and the player stickman is launched off screen: 1650 px/s to the left, spinning at 9 rad/s, arcing up then down under 1500 px/s². He is gone in about 0.35 s. A yellow starburst reads SLAP!, screen shakes 24 px. When the freeze ends he pops back at the centre with a 0.3 s scale-in and a dust puff. If that spoiler took the last reel, the lose screen opens after the slap instead.
- **The Distraction scene** — fires on its own timer every 20–34 s (first at 12 s), and also whenever the Distracted Boyfriend meme is drawn. Two stickmen walk in and surround the player: the girlfriend (red, skirt, angry brow) from the left and the other girl (pink, skirt) from the right, with the player between them as the distracted boyfriend. The girlfriend swings right and slaps the player, who is launched off the left edge at the same 1650 px/s; the other girl watches and two hearts float until the hit. No reel lost. **The game then freezes for 8 s** (`TUNE.distract.duration`) while a laugh track plays, the player pops back on his feet at 1.2 s, and the trio walks off in the last 0.45 s before play resumes.

**Cinematic frame.** The distraction scene is letterboxed: 52 px black bars slide in top and bottom with gold hairlines, a slate reads ABSOLUTE CINEMA (left) and SCENE 2 · TAKE 1 (right), the HUD is hidden, and the caption DISTRACTED! sits centred in the bottom bar under the trio. The SLAP! starburst sits above the figures at y = floorY − 252 so it never covers them.

**Laugh track** (distraction only): three voices of falling sawtooth "ha" syllables through a 900 → 600 Hz band-pass with a noise breath under each, 6–10 syllables per voice, re-triggered every 2.2 s (`TUNE.distract.laughEvery`) across the 8 s. It runs on its own bus — a DynamicsCompressor (threshold −22 dB, ratio 8, attack 3 ms, release 220 ms) — so the voices stack at `TUNE.distract.laughGain` 3.6× the base volume without clipping.

State `slap` freezes objects, spawning and input; the storm, junk and emote pops keep animating on top. `TUNE.slap.duration`, `TUNE.slap.hitAt` and `TUNE.slap.returnTime` set the timing.

**The slapper** for a spoiler is a second stickman drawn in orange (#ff8a3d) with angry brows: he runs in from x = W+90 to the player's x+86 in 0.22 s, raises his arm over the last 30% of the run, swings it across on the hit, holds the follow-through for 0.3 s, then runs back out to the right before the freeze ends. For the distraction scene the same rig draws the two flanking stickmen instead — girlfriend on the left (swinging right, `dir: -1`), the other girl on the right — with the player between them taking the hit. `slap.cause` is 'spoiler' or 'bf'.

**Slap sound** is its own cue, louder than the rest: a 4.2 kHz → 1.4 kHz noise crack stacked on a 1.9 kHz → 320 Hz snap, a 210 → 42 Hz sine thump, a square sub, then two ring-out noise taps at 85 ms and 200 ms. A 0.16 s rising whoosh is scheduled 140 ms before the hit as the slapper comes in.

## Spoiler junk storm

Catch a spoiler in an open viewfinder and 44 pieces of junk rain down over the whole screen: they spawn above the top edge (staggered over about 1.5 s), fall under gravity 1100 px/s², bounce on the carpet at 0.45 restitution, slide, settle, then fade out after 3.6–4.8 s.

- **Junk roster (16):** smiley, poop, toilet, worm, cockroach, eyeball, sock, rubber duck, teddy bear, frog, bunny, robot, rotten egg, old boot, stink cloud, banana peel.
- **Slime splat:** every spoiler hit also drops a green splat at the hit point — an irregular blob with 3 drips, 70–110 px across, fading over 3 s. Up to 12 live.
- **BURP spoiler:** 28% of spoilers are the green BURP variant. It costs the same reel, but instead of rain it fires a geyser — 24 junk pieces launched upward from the carpet (vy −520 to −1080 px/s) that arc back down.
- The hit caption is randomised too: SPOILER! / EWWW! / GROSS! / YUCK! / NOT THIS! / AAAH!
- Capped at 160 live pieces so repeated spoilers cannot pile up forever.

## Controls

| Action | Keyboard | Touch / mouse |
|---|---|---|
| Move | Arrow keys / A D | Hold the ◀ ▶ pads (bottom-left), or drag anywhere |
| Pose (hold) | Space, ↑ or W (hold) | Hold the POSE button (bottom-right), or drag in the bottom-right corner |
| Start / restart | Space, Enter, R | Tap |
| Skip the act card | Space, Enter | Tap |
| Pause / resume | P, Esc — any game key resumes | Tap while paused |
| Sound / screen shake | M / button top-right | Tap the top-right buttons |

Keyboard needs the page to have focus: the canvas is focusable (`tabindex=0`), grabs focus on load and on any click, and the screen prints "Click the game once to enable the keyboard" while `document.hasFocus()` is false. Keys are read from `e.code` with an `e.key` fallback, so layouts and older browsers still work. A blur pauses the game and the next game key resumes it.

All three drivers (keys, drag, pads) write into one intent object, so they can be mixed. Pointers are tracked per id: a left thumb on a pad and a right thumb on POSE work at the same time, and lifting one does not cancel the other. A mouse drag behaves exactly like a finger. A dim hint line under the carpet names both schemes while you play.

## Core loop

- **10 s:** a frame drops → move under it → hold the pose → catch → +100 × multiplier. A spoiler drops → release the pose → let it pass.
- **1 act:** catch the act's quota of frames to fill the bar; the act card names the next act and restores 1 reel.
- **Session:** four acts, about 50 s for a clean run; best score is saved.

## Win / lose

- **Win:** clear Act IV, Absolute Cinema — 8 + 10 + 12 + 14 = 44 caught frames.
- **Lose:** reels reach 0. Start with 3 reels; each spoiler caught in the pose costs 1. Popcorn restores 1 reel (or +150 if full). Clearing an act restores 1 reel.
- **Score:** 100 × multiplier per frame. Multiplier = 1 + floor(combo / 4), capped at ×5. Combo resets on a spoiler catch or on a frame that hits the floor.
- Spoiler also costs 8% of the act bar. Combo carries across acts.

## The four acts

| Act | Name | Frames to clear | Fall speed | Spawn interval | Spoiler chance | Popcorn |
|---|---|---|---|---|---|---|
| I | The Opening Shot | 8 | 150 px/s | 0.80 s | 14% | 6% |
| II | The Rising Action | 10 | 200 px/s | 0.62 s | 24% | 6% |
| III | The Twist | 12 | 250 px/s | 0.50 s | 34% | 5% |
| IV | Absolute Cinema | 14 | 300 px/s | 0.40 s | 42% | 5% |

Each act holds its numbers; difficulty steps up only at the act boundary. Spawn interval gets a ×0.72–1.28 jitter per spawn.

## Tuning block (`TUNE` in the HTML)

| Key | Value | Effect |
|---|---|---|
| `player.speed` | 430 | horizontal move speed, px/s |
| `player.minX` / `maxX` | 84 / 876 | player travel limits |
| `frame.w` / `frame.h` | 136 / 88 | catch rectangle above the head |
| `frame.y` | 236 | top of the catch rectangle |
| `poseRise` | 0.09 s | time for arms to go up; pose is live past 50% |
| `acts[].catches` | 8 / 10 / 12 / 14 | frames needed to clear each act |
| `acts[].fallSpeed` | 150 / 200 / 250 / 300 | object fall speed, px/s |
| `acts[].interval` | 0.80 / 0.62 / 0.50 / 0.40 | seconds between spawns |
| `acts[].spoiler` | 0.14 / 0.24 / 0.34 / 0.42 | spoiler share of spawns |
| `acts[].popcorn` | 0.06 / 0.06 / 0.05 / 0.05 | popcorn share of spawns |
| `acts[].name` | — | the name shown on the act card and HUD |
| `slap.duration` | 0.95 s | how long the slap freeze lasts |
| `slap.hitAt` | 0.22 s | when the hand connects inside that freeze |
| `slap.returnTime` | 0.3 s | how long the stickman takes to pop back in at the centre |
| `distract.first` | 12 s | first distraction scene of a run |
| `distract.min` / `max` | 20 / 34 s | gap between distraction scenes |
| `distract.duration` | 8 s | how long the distraction scene freezes the game |
| `distract.laughEvery` | 2.2 s | gap between laugh-track bursts during that freeze |
| `distract.laughGain` | 3.6 | laugh-track loudness multiplier over `audio.volume` |
| `actCardSeconds` | 1.9 s | how long the act card holds before play resumes |
| `actReelReward` | 1 | reels restored when an act is cleared |
| `firstDelay` | 0.9 s | delay before the first spawn of a run |
| `meter.lossOnSpoiler` | 8 | percent of the act bar lost on a spoiler |
| `score.base` | 100 | points per frame at ×1 |
| `score.comboPerStep` | 4 | catches per multiplier step |
| `score.maxMultiplier` | 5 | multiplier cap |
| `score.popcorn` | 150 | points if reels are already full |
| `reels` | 3 | starting reels (lives) |
| `fx.shakeHit` / `shakeCatch` | 14 / 3 | screen shake px |
| `fx.hitstopHit` / `hitstopCatch` | 0.07 / 0.03 | freeze seconds on impact |
| `audio.volume` | 0.14 | WebAudio gain |
| `EMOTES` | 11 entries | the score emote roster; each has `id`, `label` and a `draw()` in a 32-unit radius |
| `MEME_ANIMS` | 29 entries | the random animation roster; each has `id`, `dur`, `half` (half-width, 32-unit space), `loop` and `draw(t)` |
| `memes.firstDelay` | 2.5 s | wait before the first random meme of a run |
| `memes.gapMin` / `gapMax` | 4 / 9 s | random gap between meme animations |
| `memes.maxOnScreen` | 2 | how many can play at once |
| `memes.alpha` | 0.72 | opacity of the background meme layer |
| `spoilerStorm.count` | 44 | junk pieces dropped per spoiler |
| `spoilerStorm.gravity` | 1100 | junk fall acceleration, px/s² |
| `spoilerStorm.bounce` | 0.45 | restitution off the carpet |
| `spoilerStorm.life` | 3.6 s | junk lifetime before it fades (plus 0–1.2 s random) |
| `spoilerStorm.maxOnScreen` | 160 | hard cap on live junk pieces |
| `spoilerStorm.geyserCount` | 24 | junk pieces launched upward by a BURP spoiler |
| `erupterShare` | 0.28 | share of spoilers that are the BURP variant |
| `JUNK` | 16 entries | the junk art; each is a `draw()` in a 32-unit radius |
| `WIN_ROW` | 8 ids | which emotes make up the win-screen row |

## Not in this build

No real GIF files and no recorded audio clips: the file must stay one self-contained HTML with no network, so the GIFs are canvas cards and the sounds are synthesised (TUNE.audio.volume, M to mute). No per-act hazards (act III adds difficulty by numbers only, not a new object type), no boss or final scene, no leaderboard beyond the local best, no touch-screen rotation lock (portrait phones show a small landscape canvas), no gamepad support, no remappable keys.

## Next addition

Let the player pick which emote fires on a milestone (a small selector on the start card), so the celebration matches the joke they like best.
