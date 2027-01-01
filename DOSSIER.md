# DOSSIER — LANTERNWICK

**LANTERNWICK — sweep by lantern light.**
A complete, original, top-down curling game in one static HTML file
(`game/index.html`, canvas 2D, no libraries, no network). Open it in a
desktop browser and play; `main.ts` (Node 22) hands `game/` and
`screenshots/` to the judge with the vendored kit library. The match is a
longest-night bonspiel on a frozen mountain lake: paper lanterns, string
lights, pine shore, snow banks and a log clubhouse behind the house — one
lantern-lit world across the cover, the sheet, and every banner.

## The one rule

Every stone is thrown a touch light on purpose. Sweeping the ice in front
of a running stone cuts its friction and straightens its curl — it carries
further, exactly where you brush — but the sweepers tire: broom energy is
finite per stone. So each delivery is two decisions: the throw, and when to
spend the brooms. Sweep early and the last metres are unguarded; save them
and a light stone dies at the hog line. The glossy brush trail on the ice,
the two sweepers working in front of the stone, and the BROOM ENERGY meter
make that decision visible in every frame.

## What is in the game

- **A full match**: six ends, six stones per side, alternating deliveries.
  You are CRIMSON; GOLD is Skip Morag, an AI skip at three difficulties
  (Club / County / National) who draws to the button, guards her counting
  stone, freezes to yours, and takes out your shot stone. Local two-player
  mode shares the sheet.
- **Real curling rules, in miniature**: hammer to the side that did not
  score (blank end keeps it), hog-line removal for a stone that never
  crosses and touches nothing, out-of-play removal, the free-guard zone
  (first five stones: a guard in the zone may not be removed — violation
  restores the guard and removes the thrown stone), only the side lying
  closest to the button scores, extra end if the match is tied.
- **Physics**: friction, curl that grows as the stone slows (aim wide of
  the broom, like real ice), near-elastic stone collisions with roll-out,
  spin transfer. The dotted line previews where an unswept stone finishes,
  so the sweep decision is informed, not guessed.
- **Shot language**: weight is called in named bands — GUARD, DRAW, HIT,
  TAKEOUT — and the called shot is written under the meter, changing as
  you aim. The skip stands at the house holding the broom target.
- **The sheet, always readable**: top-down pebbled ice, the house (12 / 8 /
  4-foot rings and button), hog lines, tee and back lines, free-guard zone,
  hack, both teams' granite stones with coloured handles, brush trail, and
  a persistent HUD showing end, hammer 🔨, score, and stones remaining.
- **Controls**: mouse aims the broom, drags the weight, scrubs to sweep;
  keyboard ←/→ aim, ↑/↓ weight, Q/E turn, Space delivers and then sweeps,
  R restart, M mute. Buttons mirror every action.
- **Sound, synthesized**: slide rumble that tracks stone speed, granite
  clack scaled by impact, broom swish while sweeping, referee whistle for
  hogged/free-guard calls, scoring chime, win/lose fanfare. No audio files.
- **Persistence**: career wins/losses, best margin and mute choice in
  `localStorage` (versioned key, defensive load).
- **Presentation**: one cohesive night world drawn in code — indigo sky,
  moon, snow-capped ridge and pine shore behind the cover frame; teal lake
  ice with frost cracks, trapped bubbles and lantern reflections on the
  sheet; adult sweepers in festival kit (scarves, beanies, shaded jackets)
  with ice spray while sweeping, impact bursts, floating calls, confetti
  on a scored end, timber signboards for score and stakes. Screenshots are
  staged with `?shot=1..4` through the game's own renderer and physics
  constants: the ground-level steal under the lanterns, aiming with the
  curl preview, a takeout impact, and the end-scored banner with the
  hammer passing.

## Originality

Lanternwick, Skip Morag, the art, the sound and the code were made for this
entry. Curling's rules and shot names are the sport's own; nothing is copied
from any commercial game. MIT licensed.
