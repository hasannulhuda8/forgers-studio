# The Forger's Studio

[![make.fun](https://img.shields.io/badge/make.fun-entry-ff2e63)](https://make.fun)

A spot-the-difference game with a live twist: the painting on the right is
being forged **in front of you**. A giant brush keeps repainting details —
the sun changes colour, the dock cat vanishes, the clock hands move — and
you accuse each wet detail by clicking it on either canvas.

## The one mechanic

Every decision is the same trade-off. A freshly forged detail is worth
100 points, but the longer you let it sit unaccused, the riper it gets:
×2, ×3, ×4, up to ×5. Waiting pays — while the paint-dry timer runs down
and the forger keeps painting. Accuse early and safe, or wait and risk
the canvas drying, which sells the fake as genuine.

## Content

- 5 paintings (cases): Harbor Dawn, Night Market, Observatory,
  Rice Terraces, and the Neon Port climax where he paints twice as fast
- 35 forged details total, 7 per canvas, drawn from a pool of 12
  (sun, birds, flag, lighthouse lamp, clock, window, awning, sail,
  cat, dock sign, lantern, barrel)
- Permanent number strip: case, forged count, details left, paint-dry
  timer, current wait bonus, score — plus a forecast line for the
  next forgery
- Tool choice after every solved case: UV lamp reveals, magnifier
  hints, or turpentine that slows the forger permanently
- Integrity paint pots: false accusations splatter the canvas
- Win, lose, pause and restart; best score saved locally
- Keyboard (arrows + Enter, U, H, P, R) and mouse; synthesized sound;
  fully offline, no network requests

## Run

Open `game/index.html` in a desktop browser, or serve it:

```sh
node serve.ts   # http://localhost:8123/
```

Screenshot states: `?shot=hero`, `?shot=decision`, `?shot=signature`,
`?shot=progression`, `?shot=title`.

MIT licensed. The studio backdrop plate in `game/art/` was generated for
this entry; both paintings are drawn by the game's own canvas code.
