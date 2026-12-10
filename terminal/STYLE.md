# Terminal — operator console

**Use when:** devtools, CLI/agent products, infra, security, anything where the
audience is engineers and "it runs" is the pitch.

**Palette:** `--bg` near-black with a green cast; `--surface` one step up;
`--ink` pale mint; exactly one accent, phosphor green `#35e08a`. Warning amber
only for genuine warnings.

**Type:** display + mono = JetBrains Mono (700 for headlines), body = IBM Plex
Sans. Labels are mono, uppercase, `letter-spacing: 0.1em`. No display sizes
above ~62px — a console is compact.

**Shape:** `--radius: 0`; every block is a hairline-bordered panel; no soft
shadow. Depth comes from the panel border and the scanline `--texture`.

**Signature move:** a real *log/terminal panel* in the hero as the evidence —
timestamped lines, one `warn` line naming the cause, one `ok` line naming the
fix. Style the `<pre>` with quiet muted timestamps and a single accent token
for the resolved line.

**Don't:** gradient text, glassy blur, rounded cards, a centered hero, or a
hero image. No "supercharge" copy — write like a man page.
