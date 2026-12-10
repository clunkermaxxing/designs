# Queue — links to turn into styles and skills

Dumped from a design-resources thread. **Nothing here is processed unless it is
ticked.** One entry, one outcome:

| tag | outcome |
|---|---|
| **style** | becomes a style package here — `STYLE.md` brief + `tokens.css`, following `_template/` |
| **skill** | becomes a Hermes skill (procedural: how to do the thing), not a style |
| **ref** | reference only — read it, lift the thinking, ship nothing |
| **tool** | evaluate/install as a tool (MCP server, CLI, engine) |
| **skip** | not useful here, with the reason in the note |

Status: `[ ]` queued · `[~]` in progress · `[x]` done · `[-]` skipped.

## How to process one entry

1. Fetch it (`gh api repos/<owner>/<repo>/...`, `git clone --depth 1`, or the
   browser for a site) and read what it actually specifies — palettes, type
   pairings, spacing, gates, code.
2. Check the licence **before** copying values; record it in `LICENSES.md`.
3. Decide: does it define a *material* (→ style) or a *procedure* (→ skill)?
   A style never carries a component, a page outline or a section order.
4. Write the package: `cp -r _template <name>`, fill `tokens.css` with real
   values (keep the token names), write the ≤30-line brief, add a `preview.html`
   if the style needs to be seen, register it in `registry.json`.
5. `bin/style-check <name>` must pass, then look at it in `bin/style-gallery`.
6. Commit with the style's source noted in the message.

Batch rule: process in small groups (5–8 a day); a style that arrives without a
licence note or a passing `style-check` is not done.

---

## Agent skills & prompt packs

- [x] https://github.com/Nutlope/hallmark — anti-AI-slop design skill, 50 themes, floor/reflex/finish gates → **style** (`atelier` built; gates lifted into `STYLE-CONTRACT.md`). Remaining themes are a style backlog below.
- [ ] https://github.com/Leonxlnx/taste-skill — art direction, reference images, browser check → **skill**
- [ ] https://github.com/emilkowalski/skills — motion, mobile-native, review, animation craft → **skill**
- [ ] https://github.com/jakubkrehel/skills — collection of interface-building skills → **skill**
- [ ] https://github.com/jakubkrehel/make-interfaces-feel-better — the detail pass (spacing, states, polish) → **skill**
- [ ] https://github.com/benjitaylor/skills — Stageshow / skills for coding agents → **ref**
- [ ] https://github.com/nextlevelbuilder/ui-ux-pro-max-skill — cross-platform UI/UX intelligence → **ref**
- [ ] https://github.com/vercel-labs/agent-skills — Vercel's official agent skills, incl. web design guidelines → **skill**
- [ ] https://github.com/anthropics/skills — Anthropic public skills (frontend-design etc.) → **skill**
- [ ] https://github.com/remotion-dev/skills — Remotion motion/video skills → **skill**
- [ ] https://github.com/oso95/scroll-world — brand → scrollable 3D world landing page → **ref**
- [ ] https://github.com/google-labs-code/stitch-skills — skills for the Stitch MCP server → **tool**
- [ ] https://github.com/JCodesMore/ai-website-cloner-template — clone a site with one command → **tool**
- [ ] https://github.com/tt-a1i/archify — idea/plan/codebase → diagrams → **skill**
- [ ] https://github.com/cathrynlavery/diagram-design — editorial diagram design, 54 diagram types → **skill**
- [ ] https://github.com/zarazhangrui/frontend-slides — web slides with a coding agent → **skill**
- [ ] https://github.com/voltagent/awesome-design-md — DESIGN.md files from popular brand systems → **ref** (mine for style briefs)
- [ ] https://impeccable.style — the bar for what ships with agents → **ref**
- [ ] https://uizze.com — real app UI references, fonts, icons → **ref**
- [ ] https://thinkui.xyz — MCP server with real interface screens + source → **tool**
- [ ] https://details.so/mcp — design MCP server → **tool**
- [ ] https://marked.dev — save design taste refs, agent sees them → **tool**
- [ ] https://ui-skills.com — accessibility, motion, craft, design-review, shadcn, adapt → **skill**
- [ ] https://usedeft.dev — searchable UI skills directory over MCP → **tool**
- [ ] https://copybook.page — copy-paste prompts & skills → **ref**
- [ ] https://vibedesign.tips — small details that make software feel made → **ref**

### Hallmark theme backlog (same repo, `skills/hallmark/references/themes/`)

Each is already a validated material with palette, type and a picture — the
cheapest styles to add. Read one file at a time; map to `_template`.

- [ ] `almanac` — local history / archive register · [ ] `arcade` — dark games room · [ ] `bloom` — soft consumer
- [ ] `blueprint` — drafting (compare with our `blueprint`; either replace ours or keep both) · [ ] `broadside` — newsprint poster
- [ ] `brutal` — compare with our `brutalist` · [ ] `carnival` — fairground · [ ] `cobalt` — dark API/dev
- [ ] `console` — terminal (compare with our `terminal`) · [ ] `coral` — warm SaaS · [ ] `darkroom` — photographic mono
- [ ] `dose` — family health · [ ] `dusk` — fintech dark · [ ] `editorial` · [ ] `formwork` — construction
- [ ] `furrow` — farm records · [ ] `garden` · [ ] `grid` · [ ] `halftone` — print · [ ] `hedgerow` — distillery
- [ ] `hum` — audio · [ ] `ink` · [ ] `kiln` — ceramics · [ ] `loom` — textiles · [ ] `lumen` — light
- [ ] `manifesto` — type-led · [ ] `midnight` · [ ] `newsprint` · [ ] `overprint` — riso · [ ] `pasteup`
- [ ] `piste` — ski/travel · [ ] `refract` — pool/outdoor · [ ] `ribbon` — sleep app · [ ] `rim` · [ ] `riso`
- [ ] `solstice` · [ ] `specimen` — type specimen · [ ] `spore` — bio · [ ] `sport` · [ ] `squeeze`
- [ ] `sticker` · [ ] `studio` — identity studio · [ ] `terrazzo` — material · [ ] `ultraviolet`
- [ ] `vantage` — site scans · [ ] `vellum` · [ ] `wayfind` — signage · [ ] `werkstatt` — workshop

## React component libraries & registries

Only worth a **ref** pass unless one covers a pattern the styles lack (forms,
data tables, chat surfaces). Never vendor a component wholesale — take the
pattern, rebuild it from tokens.

- [ ] https://ui.shadcn.com — shadcn/ui, the base system → **ref**
- [ ] https://21st.dev — 12,000+ components/templates/themes → **ref**
- [ ] https://prestigeui.com — animated React UI, 76 components → **ref**
- [ ] https://evilbuttons.com — animated shadcn button registry → **ref**
- [ ] https://fabrickit.org — components that move like material → **ref**
- [ ] https://opensourceui.in — 200+ MIT copy-paste components → **ref**
- [ ] https://aicss.dev — UI for agent chats (thinking, tool calls, streaming) → **ref**
- [ ] https://beautifului.dev — primitives for AI-native interfaces → **ref**
- [ ] https://efferd.com — shadcn blocks an agent can place → **ref**
- [ ] https://affectui.com — 287 agent-ready components → **ref**
- [ ] https://uistacks.dev — 465 animated components → **ref**
- [ ] https://uiarc.dev — 260 components / 136 blocks → **ref**
- [ ] https://beui.dev — React + React Native animated components, charts → **ref**
- [ ] https://amicro.dev — 170+ micro-interactions → **ref**
- [ ] https://reactbits.dev — free animated components & backgrounds → **ref**
- [ ] https://magicui.design — animated component library → **ref**
- [ ] https://easyui.site — open-source animated React UI → **ref**
- [ ] https://uselayouts.com — free animated components → **ref**
- [ ] https://paneloui.com — dashboard components for shadcn → **ref**
- [ ] https://paceui.com — production UI/blocks for Next.js & TanStack → **ref**
- [ ] https://craftui.space — shadcn sections, blocks, illustrations → **ref**
- [ ] https://snapcn.dev — Remotion components via shadcn → **ref**
- [ ] https://snapblocks.site — scroll-driven components → **ref**
- [ ] https://pinui.xyz — "components that are unique" → **ref**
- [ ] https://uimaxx.ing — component library & templates → **ref**
- [ ] https://bluma.design — animated SwiftUI + React → **ref**
- [ ] https://bencho.dev — interactive components to press/drag → **ref**
- [ ] https://breezeui.com — components, shader backgrounds, templates → **ref**
- [ ] https://oxyn.space — AI thinking loaders → **ref**
- [ ] https://ramka.dev — headless React lightbox → **ref**

## Motion, shaders & 3D

- [ ] https://scrolltide.co — cinematic website prompts & templates → **ref**
- [ ] https://scrolltide.co/components — animated component prompts → **ref**
- [ ] https://scrolltide.co/shaders — animated shader backgrounds → **ref**
- [ ] https://motionsites.ai — AI website prompts & 3D templates → **ref**
- [ ] https://getlayers.ai — cinematic AI sites → **ref**
- [ ] https://shadercn.run — shaders made simple → **ref**
- [ ] https://glimm.dev — shader-driven page transitions → **ref**
- [ ] https://libraries.dev/waves — distortion-wave screen transition → **ref**
- [ ] https://transitions.dev — essential UI transitions, agent skill → **skill**
- [ ] https://horizonx.so — UI kits, textures, shaders, mockups → **ref**
- [ ] https://glisse.kelvinzhang.com — Apple Liquid Glass for the web → **ref**
- [ ] https://vasooo.vercel.app — Vaso liquid-glass touch/ripple → **ref**
- [ ] https://motionimo.xyz — curated motion design inspiration → **ref**
- [ ] https://motionvideo.xyz — motion video inspiration → **ref**
- [ ] https://60fps.design — UI animations from the best iOS apps → **ref**
- [ ] https://animos.app — motion templates, export MP4/WebM → **ref**

## Icons

Take one family per style, nothing else. Check each licence before bundling.

- [ ] https://tabler.io/icons — 6,800+ SVG icons, every framework → **ref** (default candidate)
- [ ] https://phosphoricons.com — multi-weight family → **ref**
- [ ] https://hugeicons.com — 60,000+ free & pro → **ref**
- [ ] https://nucleoapp.com — 45,000+ SVG bundle + app → **ref**
- [ ] https://icons.kubai.design — animated open-source icons → **ref**
- [ ] https://jiggicons.com — animated icons with spatial audio → **ref**
- [ ] https://useanimations.com — 300 animated icons → **ref**
- [ ] https://reicon.dev — open-source icon library → **ref**
- [ ] https://www.runeicons.com — 5 icon styles → **ref**
- [ ] https://chatcn.dev/docs/icons — icons for the chatcn set → **ref**

## Fonts / type

A style names three faces at most. Check the licence, then add to `LICENSES.md`.

- [ ] https://allo.joshpuckett.me — Allo, free variable font, roundness axis → **ref**
- [ ] https://fonts.google.com/specimen/Valley+Sans — Valley Sans → **ref**
- [ ] https://katagami.kevinliu.studio — Katagami, free variable family → **ref**
- [ ] https://paper.design/mono — Paper Mono, 8 weights + ligatures → **ref**
- [ ] https://typographic.systems/obel-mono — Obel Mono, hides API keys on screen → **ref**
- [ ] https://helixdb.github.io/helix-mono — Helix Mono, 6 weights + italics, OFL → **ref**

## Illustrations, shapes, backgrounds & assets

The pipeline rule stands: no illustration where evidence belongs. These are for
posters, decks and one-off framing.

- [ ] https://illos.dev — animated isometric technical illustrations → **ref**
- [ ] https://openpeeps.com — hand-drawn illustration library (CC0) → **ref**
- [ ] https://shaape.co — 550+ SVG abstract shapes → **ref**
- [ ] https://trazo.akoder.xyz — hand-drawn crayon stickers (npm) → **ref**
- [ ] https://backgrounds.supply — backgrounds → **ref**
- [ ] https://palletism.art — image "taste packs" with prompts, colours, fonts → **ref** (style mining)
- [ ] https://og.computer — OG image & video library → **ref**
- [ ] https://emojigram.org — emoji-only social experiment → **ref**

## Design inspiration & galleries

Mining source: pull two or three pages a week, name the *material* being copied,
never the site.

- [ ] https://recent.design — daily design inspiration → **ref**
- [ ] https://godly.design — curated web/app/UI gallery → **ref**
- [ ] https://seesaw.website — browseable web design directory → **ref**
- [ ] https://shelf.design — turn bookmarks into a curated shelf → **tool**
- [ ] https://designs.here — design system a coding agent builds with → **tool**
- [ ] https://landdding.com — new website designs by category → **ref**
- [ ] https://uiland.design/explore — app screenshots, flows, Figma → **ref**
- [ ] https://designeer.xyz — inspiration, resources, portfolios → **ref**
- [ ] https://inspora.design — design/website/logo inspiration → **ref**
- [ ] https://trendlist.org — visual trends since 2011 → **ref**
- [ ] https://collectui.com — UI inspiration by pattern → **ref**
- [ ] https://bestdesignsonx.com — best designs found on X → **ref**
- [ ] https://deck.gallery — 240+ decks, 14k slides → **ref** (deck style, not site)

## Portfolios & designers

- [ ] https://bruno-simon.com — creative 3D portfolio → **ref**
- [ ] https://shedsgns.me/sites — curated list of well-designed sites → **ref**
- [ ] https://portfolios.here — people who built their own sites → **ref**
- [ ] https://directoryyy.com — 350+ personal sites → **ref**
- [ ] https://juliaalvarenga.com → **ref**
- [ ] https://danilodemarco.com — visual & type designer → **ref**
- [ ] https://arthurchen.net — product designer → **ref**
- [ ] https://baothiento.com — design engineer → **ref**
- [ ] https://urjasrivastava.com — virtual studio → **ref**
- [ ] https://ashishgogula.in — AI & design engineer → **ref**
- [ ] https://lio.studio — product/app design studio → **ref**

## Design systems, patterns & references

- [ ] https://interfacelineage.com — UI patterns & principles you can prompt → **skill** (pattern library)
- [ ] https://designeng.tools — curated design-engineering tools → **ref**
- [ ] https://designsystemchecklist.com — checklist for building a design system → **ref**
- [ ] https://good-css.com — 47 opinionated modern CSS techniques as an agent skill → **skill**
- [ ] https://developer.dynatrace.com/design/data-visualizations/ — real data-viz patterns → **skill** (charts from tokens)
- [ ] https://detentui.com — interactive React pieces for AI products → **ref**

## Tools & utilities

- [ ] https://gridplayground.com — dot-grid pattern generator, export HTML/React/PNG → **tool**
- [ ] https://misakistudio.io — DOM-canvas design tool, exports typed React → **tool**
- [ ] https://outclass.design — AI mobile-app designer, exports Figma layers → **tool**
- [ ] https://p-mirror.com — Paper frame as real HTML/CSS → **tool**
- [ ] https://visualriffs.dev — navigate versions of a coded prototype → **tool**
- [ ] https://ascii-magic.com — image/video → ASCII art → **tool** (posters, video frames)
- [ ] https://chatcn.dev — AI chat & agent UI components for shadcn → **ref**
- [ ] https://chatcn.dev/docs/microinteractions — microinteractions for AI products → **ref**

## Open-source animation & graphics engines

- [ ] https://github.com/motiondivision/motion — Motion (ex-Framer Motion) → **tool**
- [ ] https://github.com/juliangarnier/anime — anime.js → **tool**
- [ ] https://github.com/airbnb/lottie-web — After Effects in the browser → **tool**
- [ ] https://github.com/konvajs/konva — canvas for editors/whiteboards → **tool**
- [ ] https://github.com/mrdoob/three.js — 3D → **tool**
- [ ] https://github.com/BabylonJS/Babylon.js — 3D engine → **tool**
- [ ] https://github.com/ManimCommunity/manim — math animation (already used for explainers) → **tool**
- [ ] https://github.com/motion-canvas/motion-canvas — visualize ideas with code → **tool**
- [ ] https://github.com/jeremyckahn/shifty — tweening engine → **tool**
- [ ] https://github.com/CreateJS/TweenJS — classic tweening → **skip** (unmaintained)
- [ ] https://github.com/jonobr1/two.js — 2D drawing API → **tool**
- [ ] https://github.com/franciscop/ola — number interpolation → **skip** (one-liner's worth of maths)
- [ ] https://github.com/drawcall/Proton — particle animation → **tool**
- [ ] https://github.com/lume/lume — GPU 3D HTML elements → **tool**
- [ ] https://github.com/mattdesl/gifenc — fast GIF encoding → **tool** (deck/video pipeline)
- [ ] https://github.com/godotengine/godot — 2D/3D engine → **skip** (out of scope)
- [ ] https://github.com/blender/blender — 3D suite → **tool** (headless renders only)
