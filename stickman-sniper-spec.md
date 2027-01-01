# Stickman Sniper — Contractor

Ten rooftop contracts: snipe the red-bandana marks, never touch a civilian, stay out of the police patrol's way, get paid, and spend the money on a better rifle.

## Concept
You are a rooftop contractor on a dusk skyline. Each contract puts walking stickmen on three lanes: **marks** (red bandana) to eliminate, **civilians** (no bandana) to spare, and from contract 3 on a **police officer** (blue cap and chest stripe) on patrol. Bullets travel, the wind pushes them sideways and your hands sway, so a kill is aim + lead + wind. Bodies stay on the roof for 4.5 s: if the officer walks within 100 px of one, the alarm goes and the contract is blown. Cleared contracts pay cash; the armory turns cash into zoom, steadier hands, faster rounds, a bigger magazine, a quicker bolt and a police scanner.

## Controls
| Action | Keyboard / Mouse | Touch |
|---|---|---|
| Aim | Move mouse, or **WASD / Arrow keys** (420 px/s ÷ zoom) | Drag on the play area |
| Fire | Left click, Space or Enter | Tap **FIRE** |
| Scope in | Hold Shift or hold right mouse button | Hold **SCOPE** |
| Menus | Arrow keys move focus, Enter activates | Tap |
| Pause | P or Esc | **II** button |
| Sound on/off | M | ♪ button |

The whole game is playable with the keyboard alone: on every menu the primary action is focused, Arrow Up/Down move between buttons, Enter activates. While playing, WASD or the arrows move the crosshair at 420 px/s (divided by the scope zoom), Space/Enter fires, Shift scopes in.

## Core loop
- 10 seconds: spot a red bandana, check where the officer is, scope in, read the wind, lead the walker, fire, watch the ragdoll drop.
- 2 minutes: clear one contract (3–8 marks) with no civilian hit and no body found, collect base pay plus bonuses.
- Session: clear all 10 contracts, earn ranks, buy armory upgrades, replay contracts to afford the rest.

## Win / lose
- Win a contract: every mark down (kills = contract `marks`).
- Lose a contract: a civilian is hit, an **officer is shot**, an **officer spots a body**, the clock hits 0, or the rounds run out with marks still standing.
- Police rule: an officer spawns every `police` seconds (contracts 3–10) and walks the roof at 34 px/s. If a body is still on the roof (ragdoll life > 1 s) within `sightRange` = 100 px of the officer, the alarm sounds for 1.3 s and the contract fails. A body is a risk only for the 4.5 s it lies there, so the danger zone is about 250 px ahead of an officer.
- Pay: base pay + 25% if every kill was a headshot + 25% if at least 40% of the clock is left.
- Rank: SILENT ASSASSIN (both bonuses), PROFESSIONAL (one), MERCENARY (neither). Best rank per contract is kept.
- A bullet stops at the first body in its path — a walker or officer in the way eats the shot.
- Progress, cash, ranks and upgrades are saved in `localStorage` under `stickman-sniper-rpg.v1`.

## Difficulty
| # | Contract | Marks | Civilians | Police every | Time | Rounds | Wind (px) | Speed × | Size × | Pay |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | First Blood | 3 | 2 | — | 45 s | 8 | 0.8 | 1.00 | 1.05 | ₹400 |
| 2 | Rooftop Runner | 3 | 3 | — | 42 s | 8 | 1.4 | 1.30 | 1.00 | ₹550 |
| 3 | Market Day | 4 | 3 | 22 s | 45 s | 10 | 1.8 | 1.50 | 0.98 | ₹700 |
| 4 | The Courier | 4 | 4 | 20 s | 45 s | 10 | 2.2 | 1.70 | 0.95 | ₹850 |
| 5 | Night Shift | 5 | 4 | 19 s | 48 s | 12 | 2.6 | 1.90 | 0.92 | ₹1,000 |
| 6 | Bridge Toll | 5 | 5 | 18 s | 48 s | 12 | 3.0 | 2.10 | 0.90 | ₹1,200 |
| 7 | The Handover | 6 | 5 | 17 s | 50 s | 14 | 3.4 | 2.30 | 0.88 | ₹1,400 |
| 8 | Old Town | 6 | 6 | 16 s | 50 s | 14 | 3.8 | 2.50 | 0.86 | ₹1,600 |
| 9 | High Rooftops | 7 | 6 | 15 s | 52 s | 16 | 4.2 | 2.70 | 0.84 | ₹1,900 |
| 10 | The Last Contract | 8 | 7 | 14 s | 55 s | 18 | 4.6 | 3.00 | 0.82 | ₹2,500 |

### Maps
Each contract is fought on one of six maps. A map changes the wind, the sway, the zoom and adds **cover** — solid props that stop a bullet and hide a body from a police officer.

| Map | Contract | Advantage | Cover |
|---|---|---|---|
| Dusk Rooftop | 1, 2, 9 | Open roof — clean lines | none |
| The Bridge | 5, 6 | Railing rest — sway ×0.7, wind ×1.25 | 2 pillars |
| Night Market | 3 | Stalls break the wind — wind ×0.6 | 2 stalls |
| Back Alley | 4 | Sheltered — wind ×0.5 | 1 wall, 1 dumpster |
| Old Town | 7, 8 | High perch — +0.3× zoom | 2 chimneys |
| Harbour Docks | 10 | Open water — wind ×1.5, but +2 rounds, +5 s | 2 containers |

Cover is drawn in front of the walkers: a bullet that enters a prop's rectangle stops there (dust puff, no kill, no penalty), and a body behind cover cannot be seen by the patrol. Props are small and high on the roof so they block roughly 15–30% of the back lane and little of the front lanes — a mark walks in and out of cover.

Walk speed is `(20 + rand·16) × speed` px/s. Wind direction flips per contract (the HUD arrow shows the real side). At most 2 marks on screen at once, one walker per lane; walkers cross the roof and leave, and replacements spawn 0.45 s later. An officer only spawns when a lane is free. Contracts unlock in order.

## Armory (cash upgrades)
| Upgrade | Tiers | Effect | Costs (₹) |
|---|---|---|---|
| Scope Lens | 0–2 | zoom 1.9 → 2.2 → 2.5 | 350, 800 |
| Steady Hands | 0–3 | sway 4.2 → 3.4 → 2.6 → 1.8 px | 300, 650, 1,200 |
| Match Ammo | 0–3 | bullet speed 900 → 1,150 → 1,400 → 1,650 px/s | 400, 850, 1,600 |
| Extended Mag | 0–2 | +2 / +4 rounds in every contract | 500, 1,100 |
| Quick Bolt | 0–2 | wait between shots 0.55 → 0.40 → 0.25 s | 350, 750 |
| Police Scanner | 0–2 | tier 1: HUD countdown to the next patrol; tier 2: adds the officer's sight ring | 700, 1,400 |

XP: `round(pay × 0.08) + 10`, plus 25 (Silent Assassin) or 12 (Professional). Level = `floor(xp / 400) + 1` — display only.

## Tuning block
All in the `TUNE` object at the top of the script:

- `CONTRACTS[i]` — `marks`, `civs` (civilians kept on the lane), `police` (seconds between patrols, 0 = none), `time` (s), `bullets`, `wind` (px drift), `speed` (walk multiplier), `scale` (target size), `pay` (₹).
- `POLICE` — `sightRange` 100 px (how close an officer must be to a body), `speed` 34 px/s, `alarmDelay` 1.3 s (the beat between spotting and failing).
- `MAPS` — per map: `windMul`, `swayMul`, `zoomAdd`, `ammo`, `time` (bonus rounds/seconds) and `obstacles` (rectangles in world px: `x`, `y`, `w`, `h`, `kind`). Add a rectangle to add cover; `kind` picks the drawing (pillar, stall, crate, wall, dumpster, chimney, container).
- `KEY_AIM_SPEED` 420 — crosshair speed with WASD / arrows, in world px per second (divided by zoom while scoped).
- `LANES` — three lane y positions and depth scales (0.80 / 0.94 / 1.10).
- `WALK_BASE` 20, `WALK_VAR` 16 — walking speed range before the multiplier.
- `MUZZLE` — where the bullet leaves the rifle (world px).
- `UPG` — per-upgrade `base`, `step`, `max`, `costs`; change a cost or a step to rebalance the shop.
- `HEAD_Y` 56, `HEAD_R` 10.5, `BODY_TOP` 46, `BODY_HW` 9.5 — hitboxes per unit scale.
- `HEADS_BONUS` 0.25, `TIME_BONUS` 0.25, `TIME_BONUS_FRAC` 0.4 — pay bonuses and the clock threshold.
- `HITSTOP` 0.055 s, `SHAKE_HIT` 7, `SHAKE_MISS` 2 — impact feel.
- `SPAWN_DELAY` 0.45 s — gap between walkers.
- `RAG_GRAVITY` 1500, `RAG_LIFE` 4.5 — ragdoll gravity and how long a body stays (this is also the police window).
- `MAX_PARTICLES` 220 — particle cap.

## Not in this build
- Police do not chase, do not shoot back and never leave the roof; the alarm is an instant contract fail, not a chase.
- No disguise, no cover, no hiding of bodies — a body is simply removed after 6 s.
- Officers do not react to gunshots or to other bodies' direction; only to distance.
- No second weapon and no moving the shooter (the rifle is fixed bottom-right).
- Maps change scenery, cover and the four modifiers only — lanes, walker behaviour and police logic are the same everywhere.
- No destructible cover: a prop never breaks, and bullets never pass through it.
- No mouse-free menu typing: no search, no text input anywhere.
- No mid-contract save; progress is saved between contracts only.
- No sound settings beyond on/off.

## Next addition
An officer who hears a shot fired close to them (say within 300 px) and walks over to look — it would make the "wait for the patrol to pass" decision matter on every shot, not only on the body.
