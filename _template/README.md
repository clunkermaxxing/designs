# _template — copy this to start a style

Not a style: it is the starting point for one. `platform/styles/<name>/` is a
directory with three small files. Copy, rename, fill in, register, done.

```sh
cp -r platform/styles/_template platform/styles/<name>
```

## 1. tokens.css

Every value the deliverable is allowed to use. Fill the TODOs; keep the names —
`platform/bin/style-check` fails a package that drops or renames a token in the
contract (`platform/styles/STYLE-CONTRACT.md`).

Cheap way to fill it: pick the background, the ink and one accent first, then
let `--surface`, `--line` and `--muted` derive from them. Fonts: name a display,
a body and a mono face — three names, then stop.

## 2. STYLE.md

The brief an agent reads before writing any markup. Keep it under 30 lines and
answer, in this order:

- **Use when** — the projects this style is right for.
- **Palette** — which token is what, and what the accent is for.
- **Type** — families, weights, how big display gets, what mono is used for.
- **Shape** — radius, border weight, how depth is made (rule, shadow or glow).
- **Signature move** — the one structural thing that makes a page look designed.
- **Don't** — three specific failure modes for this style.

## 3. starter.html (optional)

A skeleton page: nav, hero with claim + evidence, one content section, footer.
Copy it into a project and replace the copy. Delete it if the style does not
need one — `preview.html` is also optional and only used by the gallery.

## Register

```sh
python3 - <<'PY'
# add the name to registry.json "styles" and a summary under "packages"
PY
```

Or run `platform/bin/style-check`, which prints what is missing.
