# Observer — default house style

The house look for every Observer deliverable (site, deck, README, video
lower-thirds). The point is that it reads as *designed by someone with a point
of view*, not as the default LLM output (Inter, blue-purple gradient hero,
three-card grid, emoji bullets).

## Concept

**The Observer is an instrument for seeing clearly.** Analytical and editorial:
warm paper, a high-contrast serif for voice, monospace for measurement, one
confident accent, and a viewfinder motif. Calm and precise — not SaaS.

## The five non-negotiables

1. **One palette.** Warm paper background, warm near-black ink, hairline rules,
   and exactly **one** saturated accent (`--accent`, vermilion). No gradients,
   ever. Screenshot it in grayscale and the hierarchy must still read.
2. **Deliberate type pairing.** Display = **Fraunces** (600–900 weight, line-height
   0.98, letter-spacing −0.02em). Body = **IBM Plex Sans** (400). Labels,
   numbers and captions = **IBM Plex Mono**, uppercase, letter-spacing 0.08em.
3. **One shape language: technical.** 1px hairline borders, 2px radius, **no**
   soft drop shadows. Depth comes from rules and spacing, not blur.
4. **One signature move: viewfinder brackets.** Thin corner brackets in the
   accent framing a hero number or key image — used **once per screen**. Backed
   by a faint crosshair/dot-grid texture and monospace section indices (`01`,
   `02`, …).
5. **Claim + proof.** Every hero states a specific outcome and shows evidence in
   the first viewport (a real screenshot, a number, a before/after). No slogans.

## Hard rules for generators

1. No color, font, radius, border or shadow outside `tokens.css`.
2. No emoji bullets. Use typographic markers (`—`, `▪`, or numbered).
3. Exactly one accent-colored primary action per screen.
4. Section headings carry the **observation rule**: a full-width 1px line with a
   short bold accent tick at the left.
5. Real copy only — no "Supercharge your workflow", no lorem, no placeholder.

## Pluggable styles

Styles are packages: `platform/styles/<name>/{tokens.css, STYLE.md, assets/}`.
The active one is named in `platform/styles/registry.json`. To add a style
later, drop a new package and change `active` — every deliverable re-skins.
