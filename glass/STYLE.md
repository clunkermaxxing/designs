# Glass — frosted panels

**Use when:** media, AI products, immersive or visual demos where the hero is an
image, a video frame or a canvas and the UI should float above it.

**Palette:** deep slate tint `--bg: #0a1118`; translucent white panels
(`--surface` at 6–10% alpha); near-white ink; one mint accent
`--accent: #a8e6d0`.

**Type:** display = Sora (500–600); body = Inter; mono = JetBrains Mono for
timestamps and metadata. Display sizes are generous but letter-spacing stays
near zero.

**Shape:** `--radius: 18px` (26px for large panels), hairline white borders at
`--line`, `backdrop-filter: blur(var(--blur))` on panels, `--shadow` for lift.
Panels must sit on something worth blurring — a tinted block, image or canvas.

**Signature move:** two or three stacked frosted cards overlapping a full-bleed
visual, each with a tiny mono metadata line, and one panel raised above the
others.

**Don't:** glass on a plain background (it reads as grey boxes), more than two
stacked layers, or accent text under 500 weight. No gradient washes.
