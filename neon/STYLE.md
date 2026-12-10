# Neon — two-tone cyber

**Use when:** games, creative tools, real-time/multiplayer, music, anything
demoed at night with a live cursor on screen.

**Palette:** near-black `--bg`; cyan `--accent: #22e8ff` and magenta
`--accent-2: #ff2fa8`. **This style is a declared two-tone exception to the
one-accent rule** — keep cyan for the primary path and magenta for the second
voice (highlight, second data series), never both in one button.

**Type:** display = Chakra Petch, uppercase, tight tracking; body = Inter;
mono = JetBrains Mono. Headlines can be large (`clamp(40px, 7vw, 96px)`).

**Shape:** `--radius: 4px`; borders are hairlines; depth is a *glow*, from
`--shadow`, used sparingly (one glow per screen, on the focal element).

**Signature move:** a live-surface mockup — cursors with name tags, a chat
column, a score or level readout — over the scanline `--texture`, with one
magenta element cutting through the cyan.

**Don't:** glow soup (every element glowing), rainbow gradients, or legible-on-
nothing thin type. Never put magenta text on cyan.
