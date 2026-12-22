# Chirpy — a mono technical notebook

**Use when:** developer blogs, personal sites and project docs for engineers:
write-ups, changelogs, API notes, homelab logs, anything read like a notebook
rather than a landing page.

**Palette:** Chirpy's dark scheme. `--bg` near-black `#1b1b1e`, `--surface`
`#1e1e1e` for sidebar and cards, `--ink` `#cccccc` for headings, `--ink-soft`
`#afb0b1` for body, `--muted` `#868686` for labels. Exactly one accent, the
Chirpy blue `--accent` `#8ab4f8`, reserved for links and the focused nav row.
Good and warning colours are for syntax states only.

**Type:** one face for everything, a mono: Annotation Mono Nerd Font (fall back
to JetBrains Mono or a system mono). Headings take the heavier weights, body the
regular weight, labels the small size with normal letter-spacing. Display stops
at 56px; mono reads wider than a sans, so keep the scale tight.

**Shape:** `--radius` 6px on tags, cards and inputs, `--radius-lg` 10px on
larger panels; hairline `--line` borders; depth is only the surface step and a
faint 3px shadow, never a blur or glow.

**Signature move:** the *sidebar shell*: a fixed left rail with a round avatar,
the site name over its pronunciation in `--muted`, then icon-led nav rows whose
active row takes the accent and a soft `--surface-2` fill; the article column
carries a small breadcrumb line at its head and a "Trending Tags" panel of
pill tags on the right. Used once per screen.

**Don't:** no light mode as the default, no sans-serif body, no gradients or
coloured headlines, no drop shadows with blur, no centred hero, no more than
one accent colour on a page.

---

*Source: palette and layout patterns adapted from `chirpy`
([cotes2020/jekyll-theme-chirpy](https://github.com/cotes2020/jekyll-theme-chirpy),
MIT). Changed for this library: the display and body sans faces (Source Sans Pro,
Lato) are replaced by a single mono across the whole page, token names are mapped
to `STYLE-CONTRACT.md`, and the light scheme, sidebar drawer animation and syntax
theme were left out.*
