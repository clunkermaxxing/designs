# Style library — package contract (v2)

The style library is the design repository for every judge-facing deliverable the
pipeline produces: submission sites, PPTX decks, READMEs, demo-video frames.

A **package** is a short brief plus a token file: what the style is, where it
applies, and every value a deliverable may use. It is deliberately small — an
agent reads `STYLE.md` (under 30 lines) and builds against `tokens.css`. Each
lives at `platform/styles/<name>/` and is picked at the style gate (stage 05).
`registry.json` lists them; `active` is the default for a run.

Start one from `_template/` (see its README) — that is the empty skeleton.

## Package layout

```
platform/styles/<name>/
  STYLE.md       # required — the brief: use when, palette, type, shape,
                 #            signature move, don't
  tokens.css     # required — every colour, font, radius, border, shadow, size
  starter.html   # optional — skeleton page to copy into a project
  preview.html   # optional — a filled-in page used only by the gallery
  assets/        # optional — reference images, logo marks
```

`preview.html` and `starter.html`, when present, must link `tokens.css` and
contain no literal colour or font — that is what makes them reusable.
`platform/bin/style-check` enforces the required pair and the no-literal-colour
rule; the gallery shows a spec card for every style and a live frame only where
a preview exists.

## Token contract

`tokens.css` must define all of these on `:root`. Values differ per style; the
names may not.

| Group | Tokens |
|---|---|
| Surface | `--bg` `--surface` `--ink` `--ink-soft` `--muted` `--line` |
| Accent | `--accent` `--accent-ink` `--on-accent` `--ok` `--warn` |
| Type families | `--font-display` `--font-body` `--font-mono` |
| Shape | `--radius` `--border` `--shadow` |
| Space scale | `--s1` `--s2` `--s3` `--s4` `--s5` `--s6` `--s7` `--s8` |
| Type scale | `--t-display` `--t-h1` `--t-h2` `--t-h3` `--t-body` `--t-small` `--t-mono` |

Optional, when the style needs them: `--surface-2`, `--accent-2`,
`--accent-2-ink`, `--radius-lg`, `--shadow-hard`, `--blur`, `--rule-thick`,
`--texture`, `--t-label`.

Rules for the values:

- `--accent-ink` is the pressed/darker accent; `--on-accent` is text placed on
  an accent fill. Both must clear 4.5:1 against `--accent`.
- One accent per style, except styles whose concept is explicitly two-tone
  (`neon`) — declare that in `STYLE.md`.
- Space and type values are the only sizes a deliverable may use.
- No gradients as artwork. Hairline grid or dot textures via
  `repeating-linear-gradient` / `radial-gradient` at low opacity are allowed as
  `--texture`, the same way `observer` uses its dot grid.

## Hard rules (platform-wide, all styles)

1. No colour, font, radius, border or shadow outside `tokens.css`.
2. No gradients as artwork. No emoji bullets. No lorem ipsum or placeholder
   copy — previews and deliverables carry real, specific copy.
3. Real fonts only — the pairing named in `STYLE.md`, loaded from the font CDN
   or installed locally.
4. Screenshot the deliverable in grayscale: the hierarchy must still read.
5. Every hero states a specific outcome and shows evidence in the first
   viewport (a number, a screenshot, a before/after).

## Anti-slop gates

The tells that read as machine-made. Adapted from Hallmark's floor/reflex gates
(Nutlope/hallmark, MIT) — they are the cheapest quality win in this repo.

Never ship:

- an eyebrow or kicker above every heading (a small label over every `h2`);
- labels, tags, nav links or controls in tracked capitals or small caps, unless
  the style's declared material is a mono/technical one;
- one coloured or bold word dropped inside a headline for emphasis;
- middle-dot meta strings (`A · B · C`) and arrow suffixes (`Read more →`) as
  decoration rather than content;
- a page of empty image frames, or a page that is nothing but photographs;
- a hero whose claim and evidence do not fit on the first screen;
- an email sign-up at the end of every page, or a "thank you" that sends
  nothing;
- invented numbers, logos, testimonials or brand names — every figure on a page
  must come from the project's own evidence;
- glow shadows and radial halos used as depth on dark styles;
- italic or outline display type as a flourish rather than a structural choice.

Finish-level craft (does not block a ship, but separates good from generic):
consistent optical alignment of hairlines and rules, one radius language,
hover/focus states on every control, real focus rings that clear contrast, and
`prefers-reduced-motion` respected for anything that moves.

## Adding a package

```sh
cp -r platform/styles/_template platform/styles/<name>
```

Then fill `tokens.css` (keep the token names), write the six-line `STYLE.md`
brief, add the name to `registry.json` (`styles` list + a `summary` in
`packages`), and check it:

```sh
platform/bin/style-check            # every package
platform/bin/style-select --set <name>   # make it the default
platform/bin/style-gallery          # browse on 0.0.0.0:8100
```

From reference images instead: `platform/bin/new-style-from-images <name>
<imgs...>`, then the `style-from-images` skill fills the same two files.
