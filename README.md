# Button & Broom — Curling

A complete, original curling game in **one offline HTML file**. No build step, no
external assets, no network: open `index.html` in any modern browser and play.

## How to play

- You are **red**; the computer opponent is **yellow**.
- **Drag back** from your stone (mouse or touch) like a slingshot. A dotted line
  previews the delivery path and the power meter fills as you pull. Release to throw.
- Choose **left / straight / right curl** before delivering to bend the stone
  around guards. Curl strengthens as the stone slows, like real ice.
- While your stone slides, **hold SWEEP** (button, rubbing the ice, or Space) to
  polish the ice ahead of it: it travels farther and curls less.
- Six stones per team per end. Only the team with the stone closest to the button
  scores — one point per stone closer than the opponent's best. The hammer
  (last stone) passes to the team that was scored upon; a blank end keeps it.
  Tied after the final end? An extra end decides it.
- Hog-line and out-of-bounds stones are removed, just like the real sheet.

Match length (2 / 4 / 6 ends) and opponent strength (Club / League /
Championship) are selectable. A first-time player can deliver a stone within
seconds of opening the page thanks to the on-screen guide and path preview.

## Technical highlights

- **Physics** — fixed-substep simulation with friction decay, speed-dependent
  lateral curl, sweeping-modified friction/curl, and equal-mass near-elastic
  stone collisions with positional de-overlap, tangential transfer, impact
  particles and screen shake.
- **AI opponent** — reads the house each throw and picks a tactic: takeout of
  the shot stone, guarding its own shot stone, drawing around, or drawing to
  the button (protecting a late lead). It compensates aim for curl and scales
  its errors with the chosen difficulty.
- **Artwork** — 100% code-drawn Canvas: pre-rendered pebbled/scuffed ice with
  sheen bands, regulation-style house rings and lines, granite-speckled stones
  with rotating handles, soft shadows, a pulsing shot-stone halo, animated
  broom, and ice-spray particles.
- **Sound** — 100% WebAudio synthesis: filtered-noise sliding that tracks stone
  speed (brighter while sweeping), granite "clack" on collisions scaled by
  impact, and UI/score chimes. No audio files.
- **Input** — Pointer Events unify mouse and touch; responsive layout stacks
  the scoreboard under the rink on phones; keyboard shortcuts for curl,
  sweeping and restart.

## Files

- `index.html` — the entire game (markup, styles, artwork, physics, AI, sound).
- `README.md` — this file.
