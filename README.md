# LANTERNWICK — sweep by lantern light

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/iqbalrebel27/curling-1229/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/iqbalrebel27/curling-1229/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

A complete top-down curling game in one static page — no network, no build
step. Open `game/index.html` in a desktop browser and play. The match is
Lanternwick's longest-night bonspiel: a sheet cut into a frozen mountain
lake, played under paper lanterns and string lights, pine shore and the
log clubhouse behind the house.

Every stone is thrown a touch light on purpose. Sweeping is what carries it
home: brush the ice and the stone runs further and straighter, but your
sweepers tire, so the broom energy you spend on the first metres is gone for
the last one. That one decision — sweep now, or save the brooms — is the game.

## The match

- Six ends, six stones per side, alternating deliveries, hammer to the side
  that did not score (a blank end keeps the hammer where it is).
- You are **CRIMSON**. **GOLD** is Skip Morag, an AI skip who draws to the
  button, guards her counting stone, freezes, and takes out yours when you
  lie shot — at three difficulties. A local two-player mode shares the sheet.
- Real curling rules in miniature: hog-line and out-of-play removal, the
  free-guard zone for the first five stones of an end, only the side lying
  closest to the button scores, extra end if the match is tied.
- Physics you can feel: a turning stone curls more as it slows, sweeping
  cuts friction and straightens the line, stones collide and roll, and the
  dotted line shows where an unswept stone would finish.
- **One lantern-lit world in every view:** indigo night, teal lake ice with
  frost cracks and lantern reflections, snow banks, pine silhouettes and
  string lights over both boards; the house glows amber at the far end.
  Two adult sweepers in festival kit — scarves streaming, beanies, broom
  heads biting the ice ahead of the stone, spray flying — run with every
  delivery, and the stone that counts is ringed gold, so the consequence
  of every sweep reads at a glance. The cover frame drops to ice level:
  the steal landing under the moon, clubhouse windows lit behind.

## Controls

| Action | Mouse | Keyboard |
|---|---|---|
| Aim the skip's broom | move / drag on the ice | ← → |
| Set the weight | drag the power meter | ↑ ↓ |
| Choose the turn (curl left/right) | SPIN buttons | Q / E |
| Deliver the stone | THROW button | Space |
| Sweep while it runs | hold on the ice / scrub | hold Space |
| Restart · mute | buttons | R · M |

Weight bands are named the way skips call them: **GUARD**, **DRAW**, **HIT**,
**TAKEOUT**. Career wins, best margin and your mute choice persist in
`localStorage`. All art is drawn in code and all sound is synthesized with
WebAudio — slide, clack, swish, chime — so the game works fully offline.

## Layout

- `game/index.html` — the whole game (canvas, physics, AI, sound).
- `main.ts` — Node 22 entry that hands `game/` + `screenshots/` to the judge
  with the vendored `vendor/makefun-game.ts` (copied from the kit, unchanged).
- `screenshots/` — four frames rendered by the game's own `?shot=` staging.
- `DOSSIER.md` — design and rules notes.

MIT licensed. An original game; Lanternwick, Skip Morag and every pixel and
sound in it were made for this entry.
