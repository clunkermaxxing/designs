# designs

The design library for everything built from this machine: clankathon submission
sites, decks, READMEs and demo frames — and any other page that has to look like
a person made it.

A **style** is a short brief plus a token file. It is not a finished template and
not a component library: it says what the material is (paper, ink, faces, rules,
depth, one signal) and every value a page may use. An agent reads the brief,
copies the skeleton, and the page comes out in that material.

```
registry.json         the catalogue: active default + one summary per style
STYLE-CONTRACT.md     what a style must define; the gates every page clears
LICENSES.md           provenance for every style that came from somewhere
QUEUE.md              the backlog of links to turn into styles and skills
_template/            the empty skeleton — copy it to start a style
<name>/               STYLE.md · tokens.css · starter.html (opt) · preview.html (opt)
bin/                  style-check · style-select · style-gallery · new-style-from-images
```

## Styles

Nine so far: `observer` (default), `terminal`, `swiss`, `brutalist`,
`blueprint`, `quiet`, `neon`, `glass`, `atelier`.

```sh
bin/style-gallery                     # browse every style on 0.0.0.0:8100
bin/style-select                      # list them with summaries, mark the default
bin/style-select --set atelier        # change the default
bin/style-check                       # validate every package (exit 1 on error)
```

The gallery shows each style's palette read straight from its `tokens.css`, the
brief, and a live scaled preview where the package has one, plus a working
*set as default* link.

## Using a style in a page

1. Read `<name>/STYLE.md` — that is the whole direction.
2. Link `<name>/tokens.css` (or copy it into the project). Every colour, font,
   radius, border, shadow, space and size comes from the tokens; nothing hardcoded.
3. Copy `<name>/starter.html` if it exists, otherwise `_template/starter.html`,
   and replace the copy. Structure stays: nav · hero with claim and evidence ·
   one content section · footer.
4. Clear the gates in `STYLE-CONTRACT.md` — including the anti-slop list.

## Adding a style

```sh
cp -r _template hood-river          # by hand
bin/new-style-from-images hood-river ref-1.png ref-2.jpg   # from reference images
```

Fill `tokens.css` (keep the token names), write the brief, give the registry
entry a real summary, `bin/style-check hood-river`. New material sources go in
`QUEUE.md` first, so the backlog stays visible.

## Wiring into the clankathon pipeline

`~/clankathon/platform/styles` is a symlink to this repo, so stage 05
(`stages/05-style.md`) and the `house-style` skill read the same files that live
here, and `platform/bin/style-*` are thin wrappers around `bin/style-*`. Changing
the registry's `active` changes what every deliverable defaults to.

## Licence

The tooling and the styles written here are MIT. Styles adapted from another
project keep that project's licence and say so in their `STYLE.md` and in
`LICENSES.md` — read it before shipping a style commercially.
