# Licences and provenance

This repo's own tooling (`bin/`), contract and the styles written here are MIT.

Every style that is adapted from another project is listed below with its source
and licence. A style directory never vendors another project's code, fonts,
photography or icons: values are re-expressed as tokens, and fonts are loaded from
their publisher's CDN. If a style is ever used commercially, check the source
licence for the fonts it names — font licences are separate from code licences.

| style | source | licence | what was taken | what changed |
|---|---|---|---|---|
| `atelier` | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) — theme `atelier` (Together AI) | MIT | palette values, type pairing and weights, card-stock treatment, wall-label and ruled-table patterns, do-nots | WebGL "air" field and sample strips dropped; token names mapped to `STYLE-CONTRACT.md`; spacing/type steps normalised; preview page written for this repo |
| `chirpy` | [cotes2020/jekyll-theme-chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) — dark scheme | MIT | dark palette values, sidebar/topbar layout, avatar-and-nav rail, pill tags, trending-tags panel | display and body sans faces (Source Sans Pro, Lato) replaced by one mono across the page; light scheme, sidebar drawer animation and syntax theme dropped; token names mapped to `STYLE-CONTRACT.md`; preview page written for this repo |
| `observer` | in-house (clankathon house style) | MIT | — | — |
| `terminal`, `swiss`, `brutalist`, `blueprint`, `quiet`, `neon`, `glass` | written for this repo | MIT | — | — |

Hallmark's anti-slop gate list in `STYLE-CONTRACT.md` is likewise adapted from
Hallmark (MIT), with credit in place.

Fonts named by styles, and where they come from:

| font | used by | source |
|---|---|---|
| Fraunces, IBM Plex Sans, IBM Plex Mono | observer | Google Fonts (OFL) |
| JetBrains Mono, IBM Plex Sans | terminal, quiet, blueprint, glass | Google Fonts (OFL) |
| Inter Tight, Roboto Mono | swiss | Google Fonts (OFL) |
| Archivo Black, Space Mono | brutalist | Google Fonts (OFL) |
| Space Grotesk | blueprint | Google Fonts (OFL) |
| Inter, Sora, Chakra Petch | quiet, glass, neon | Google Fonts (OFL) |
| Sentient | atelier | Fontshare (free for commercial use, see Fontshare licence) |
| Hanken Grotesk | atelier | Google Fonts (OFL) |
| Annotation Mono Nerd Font | chirpy | Nerd Fonts patch of the Annotation Mono typeface (see the Annotation Mono and Nerd Fonts licences); preview falls back to JetBrains Mono (OFL) when it is not installed |
