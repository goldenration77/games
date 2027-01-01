# Napoleon's Life Simulator — SJR's Stickman Edition

Live one life from a Corsican beach in 1769 to a rock in the Atlantic in 1821: thirty chapters, each with its own music, a quote from Napoleon read aloud, and three or four choices that move four numbers.

## Concept

You are a stickman in a bicorne hat with a life to spend. Every chapter is one moment — Brienne, Toulon, the pyramids, the crown, Moscow — and every choice moves **Military**, **Politics**, **Reputation** and **Health**. Choose → see the consequence and the stat deltas → carry the numbers into the next moment. The chapter's music changes with the act of the life; the quote is read by the browser's speech engine.

## The character

The stickman is dressed from the two portraits the owner supplied: the red coat of the First Consul (Gros) and the dark coat with the white waistcoat of the Emperor (Delaroche). He is drawn on the canvas by `drawNapoleon()` from `OUTFIT`, and `outfitFor(year)` picks the costume from the chapter year:

| Outfit | Years | Look |
|---|---|---|
| `cadet` | 1769–1792 | blue coat, gold trim, cream breeches and stockings, black shoes, sword |
| `consul` | 1793–1803 | red coat and red breeches, white waistcoat, gold lapels and buttons, white stockings, black shoes, sword |
| `emperor` | 1804–1821 | dark navy coat, gold epaulettes, white waistcoat with a red sash, the star of the Legion of Honour, white breeches and stockings, sword |

Every outfit shares the black bicorne with a gold edge and a blue-white-red cockade, a skin-toned head with dark hair, and the same stick limbs.

**The horse.** Seven chapters are flagged `mount: true` — 1796 Italy, 1798 Egypt, 1800 Marengo, 1805 Austerlitz, 1809 Wagram, 1813 Leipzig, 1815 Waterloo. On those `drawHorse()` puts a bay horse under the rider: body, neck, head, ears, mane, tail, four legs (they swing on `march`), a saddle cloth in the coat colour with a gold edge, and a bridle. The rider's hip, shoulders and head move up 0.22 h and his near leg hangs over the saddle. `scene.mount` is set from the chapter in `showChapter()` and cleared on life cards, the title and the ending. **Dismount:** the moment a choice is made, `scene.dismount()` runs — the rider steps down over 0.45 s (`mountAmt` 1 → 0) and the horse walks off to the right and fades out over 1.15 s (`horseOut` 0 → 1), with a three-beat hoof sound.

**The ending portrait.** `showEnding()` puts a 300 × 340 canvas (`#portrait`, drawn by `drawPortrait()`) at the top of the ending card: a bust in the Emperor's outfit — bicorne with cockade, face, gold epaulettes with fringe, white waistcoat, red sash, the star of the Legion of Honour, and a gold frame. Poses: `stand` (idle bob), `march` (legs swing), `cheer` (right arm up, used for 0.9 s after a choice) and `sit` (legs out in front, used at Elba and St Helena). Limbs get a dark edge under the colour so the white breeches still read on the snow scene.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Pick a choice | Click it, or press `1`–`4` | Tap it |
| Continue after a result | `Enter` or `Space`, or the button | Tap the button |
| Start / live again | `Enter`, or the button | Tap the button |
| Sound (music + effects) on/off | `M` or the SOUND button | SOUND button |
| Voice (TTS) on/off | `V` or the VOICE button | VOICE button |

## Core loop

- **10 seconds:** read the moment and its quote, weigh two or three options, pick one, watch the numbers move.
- **2 minutes:** four or five chapters — a life card may drop in between ("A doctor wants to bleed you").
- **Session:** 30 chapters + up to 9 random life cards, then the ending and a legacy score. Best legacy is saved in `localStorage`.

## Win / lose

- **Win:** reach 1821 (chapter 30, St Helena) with **legacy ≥ 65**. Legacy = `0.35 × MIL + 0.25 × POL + 0.40 × REP`, rounded, out of 100.
- **Lose immediately:** Health reaches 0 (you die at that place and age) or Reputation reaches 0 (you fall in disgrace).
- **Lose at the end:** reach 1821 with legacy below 65.
- **Ranks:** ≥75 Emperor of Europe · 60–74 a name in every history book · 45–59 a famous name · 30–44 a footnote · <30 forgotten.
- **One locked choice:** crowning yourself at Notre-Dame (1804) needs Reputation ≥ 55.

## Difficulty

- No random rolls: every outcome is the choice's own effect, so a loss is always traceable to a pick.
- Health is the pressure: chapter choices cost 0 to −5 HP (worst: "Take poison", −10) and 22 options give health back. Starting Health 90.
- Balance from 1500 simulated lives at the 65 bar: random clicking wins 32%; always taking the first option never wins (median legacy 61); a player who weighs the effects wins 95% and dies 5%; a player who always takes the biggest stat gain dies every time (health runs out).
- Best possible life: legacy 91, ending on 17 health.
- Choice order is shuffled so option 1 is not reliably the best pick.

## Tuning block

Top of the script — `TUNE`, the two tables, and `MUSIC`.

```
TUNE.start          mil 20, pol 15, rep 25, hp 90     opening stats
TUNE.legacy         mil .35, pol .25, rep .40          weights of the final score
TUNE.winLegacy      65                                 legacy needed to win
TUNE.maxStat        100                                ceiling for every stat
TUNE.lifeCardEvery  3                                  a life card after every Nth chapter
TUNE.reactTime      0.9 s                              how long the stickman cheers after a pick
TUNE.birth          1769                               used to show AGE from the chapter year
TUNE.musicVol       0.55                               background music gain
TUNE.sfxVol         0.60                               sound effect gain
TUNE.ttsRate        1.02                               speech speed (a fast, peevish delivery)
TUNE.ttsPitch       1.85                               speech pitch — high and shrill
CHAPTERS            30 entries: year, place, scene, pose, music, quote{text,by}, title, text, mount?, choices[]
LIFE_CARDS          10 entries: title, text, choices[]
MUSIC               9 themes: bpm, root (MIDI), scale, prog (chord roots), pad/lead/bass wave, drums, melody
```

Each choice is `{ label, req?, eff:{mil,pol,rep,hp}, out }`. `req` is the minimum stat needed to unlock it; `eff` is the stat delta (stats clamp to 0–100); `out` is the line shown as the result. A chapter's `music` names one of the `MUSIC` themes (corsica, school, revolution, italy, egypt, empire, russia, elba, sthelena) and `scene` picks one of the 15 canvas backdrops.

## Audio

- **BGM:** fully synthesised — no files. Each theme is an 8th-note sequencer: a 3-note pad chord on the bar, a bass note every half bar, a 16-step melody, and a kick/snare for the march themes. Tempo 56–112 bpm, key changes per act. Loops until the next chapter changes the theme.
- **SFX:** `click`, `up`/`down` (stat rise or fall after a pick), `page` (chapter change), `hoof` (dismount), `cannon`, `cheer`, `win`, `lose`, `quote` (soft chime before the voice). All short WebAudio envelopes.
- **TTS — the Emperor's voice:** the browser's `speechSynthesis` reads the chapter aloud. `pickVoice()` takes a **French voice first** (fr-FR, so the English words come out with the accent), then an English (GB) male voice, then any English voice. Pitch is set high (1.85) and the rate slightly fast (1.02) — a shrill, peevish, French leader.
- **Long-winded by design:** `speechFor(chapter, i)` never reads the bare quote. It wraps it in a run-on proclamation — one of three opening clauses ("Citizens of France, soldiers of the Grand Army, and all who would hear the words of a man who was born to command: in the year {year}, at {place}, I spoke these very words…"), the quote with its attribution, then one of three closing clauses ("So it was spoken, so it shall be remembered, and so it shall echo through the centuries…"). The variants cycle with the chapter index, so no two consecutive chapters open the same way. The ending line and the voice-on confirmation are written in the same register.
- Both toggles live in the header; sound and voice start **on** (the audio context is created on the first click, as browsers require).

## Not in this build

- No audio files, no music notation editor — themes are hand-written note arrays in `MUSIC`.
- No volume sliders (only `TUNE.musicVol` / `TUNE.sfxVol`).
- The TTS voice depends entirely on the device: some systems have no English voice and stay silent.
- No save/resume mid-life, no branching chapters, no inventory or medals.
- No keyboard shortcut to restart from the ending other than the button / Enter.

## Next addition

**A quote replay button and a "read the chapter text too" option** — right now the voice reads only the quote and the ending; a small speaker icon beside the quote to hear it again (and an option to read the result line) would make the voice part of the game rather than a one-shot flourish.
