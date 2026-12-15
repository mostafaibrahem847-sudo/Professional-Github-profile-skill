---
name: professional-github-profile-skill
description: Build, restyle, extend, or debug a GitHub profile README made of animated SVG cards where every graphic is drawn from rounded squares on a contribution-graph grid — a header portrait built from a photo, a git-log about card, stack tiles, stats towers, a language grid, a streak calendar, project cards, link buttons and a footer. Use when someone wants an animated or hand-built profile README, a square/contribution-graph visual identity, self-hosted SVG cards with light and dark variants, a daily GitHub Action that refreshes stats, or asks to add a card, change the palette, swap the portrait, or fix a card in an existing stack built with this system.
license: MIT
---

# Professional GitHub profile skill

A no-framework Node.js system that renders a GitHub profile README as a stack of
animated SVG cards. Every number, logo and photo is drawn with rounded squares.
Each card ships twice (light + dark), carries its own subset font and its own CSS
keyframes, and loops build → hold → clear → build. The resting state is the
finished card, so `prefers-reduced-motion` gets a static, readable card.

The reference implementation lives in `profile/` of the repo this skill came
from. Everything is driven by one editable file: `profile/config.json`.

## When to use

- The user wants a profile README that is more than badges and stat widgets.
- The user wants everything in one visual system (squares, one palette, one font).
- The user wants cards that animate on GitHub (looping build, not one-shot GIFs).
- The user asks to add/remove/re-theme a card, swap the portrait, change the
  palette, change the loop timing, or wire the daily refresh Action.

Do **not** reach for this when the user just wants a static banner image, a
single SVG badge, or a hosted third-party stats card.

## What the system produces

```
repo/
├── README.md                     generated — <picture> blocks for 17 cards
├── package.json                  pinned deps + fetch/render/build/preview scripts
├── package-lock.json             committed (CI runs npm ci)
├── .github/workflows/profile-cards.yml   daily refresh + commit-if-changed
└── profile/
    ├── config.json               the ONLY file content lives in
    ├── fetch.mjs                 GitHub GraphQL → profile/data/github.json
    ├── render.mjs                every card builder + README/preview writer
    ├── preview.mjs               static server for preview.html
    ├── assets/photo.jpg          portrait source for the header grid
    ├── fonts/JetBrainsMono-Regular.ttf   committed for hermetic CI
    ├── data/github.json          fetched data (gitignored)
    └── cards/<name>-<theme>.svg  34 generated files (17 × light/dark)
```

| # | Card | Size | Readable behaviour |
|---|------|------|--------------------|
| 1 | `header` | 1280×420 | 40×50 square portrait builds column by column; name is a 5×7 pixel font that starts as random contribution noise and lights up left to right, then a light glint sweeps across it; role and location fade in below |
| 2 | `about` | 1280×320 | `git log --graph --oneline`; branch line draws downward; each row pops in with a 7-char hash derived from the message; first row is `(HEAD -> main)` |
| 3 | `stack` | 1280×(h) | 8 tiles per row, each flips in (`scaleX .04→1`), logo from simple-icons or a line icon |
| 4 | `stats` | 630×320 | log-scale block towers (commits, PRs, issues, stars, repos) drop in bottom-up, the number fades in on top |
| 5 | `languages` | 630×320 | 10×10 grid, 1% per square, squares fill in rank order, legend with percentages |
| 6 | `streak` | 1280×300 | full-year contribution graph; longest-streak days light up one at a time with a glow; totals / current / longest with date ranges |
| 7 | `projects` + `project-N` | 1280×120 + 630×200 | heading card + one card per project, wrapped in `<a>` in the README |
| 8 | `link-<key>` | 300×130 | one card per link (23% row), icon + label, wrapped in `<a>` |
| 9 | `footer` | 1280×150 | `$ git push origin main`; 46 squares fill in sequence; then `Everything up-to-date` |

Card names, dimensions, colours and keyframe numbers are specified exactly in
`references/card-specs.md` and `references/motion-system.md`.

## Non-negotiables

These are what make the SVGs survive GitHub. Break one and the card stops
working on the profile.

1. **SVG sandbox.** No `<script>`, no external files/fonts/images, no hover
   states. CSS keyframes inside `<style>` only. Each SVG is self-contained.
2. **Subset font.** JetBrains Mono is embedded as a base64 `woff2` data URI,
   subset to **only** the characters that card draws (`subset-font`, cached by a
   sorted character key). `text{white-space:pre}` so spaces are preserved.
3. **Nothing clickable inside an SVG.** Each project and each link is its own
   card wrapped in an `<a href>` in the README.
4. **Resting state = finished card.** All base styles show the complete card;
   animations only build to it and clear. The
   `@media (prefers-reduced-motion:reduce)` block sets `animation:none!important`
   on every animated class.
5. **Two themes from one builder.** Every card builder is called twice with
   `THEMES.light` and `THEMES.dark` and writes `<name>-light.svg` and
   `<name>-dark.svg`.
6. **Never invent numbers.** No fetched data → deterministic sample data and a
   small `Sample data` badge on every card that shows numbers. Real data removes
   the badge automatically.
7. **README layout.** `<picture>` per card: **dark is the default `<img>`**,
   light is a `<source media="(prefers-color-scheme: light)">`. Full-width cards
   `width="100%"`, paired cards `49%`, link buttons `23%`. Alt text on every
   image (taken from the card's `label`).
8. **Sizes are validated.** `render.mjs` parses every SVG with `sharp` and
   throws if its rendered size differs from the spec. Never ship a render that
   skipped this check.
9. **Pin dependencies exactly** (`sharp`, `simple-icons`, `subset-font`) and
   commit `package-lock.json`.
10. **Do not push** until the user explicitly says so.

## Pipeline

```
GITHUB_TOKEN ──► profile/fetch.mjs ──► profile/data/github.json
                                            │
profile/config.json ────────────────────────┤
profile/assets/photo.jpg ───────────────────┤
                                            ▼
                                   profile/render.mjs
                                     ├── profile/cards/*.svg   (34 files)
                                     ├── README.md
                                     └── preview.html
                                            │
                              node profile/preview.mjs → http://localhost:4173/
```

Scripts (in `package.json`):

| Command | Does |
|---|---|
| `npm run fetch` | GraphQL fetch → `profile/data/github.json`. No token → prints a notice, exits 0. |
| `npm run render` | Draws all cards for both themes, validates them, writes README + preview. |
| `npm run build` | `fetch` then `render`. |
| `npm run preview` | Serves the repo root on port 4173 (`/` = `preview.html`, `PORT` env overrides). |

On PowerShell set the token with `$env:GITHUB_TOKEN = "..."`; on bash
`export GITHUB_TOKEN=...`. On Windows, `PREVIEW_PNG=<dir>` additionally dumps a
PNG per SVG for visual inspection.

## Agent workflow

Follow this order. Skip a step only when the user's request makes it irrelevant.

1. **Read `profile/config.json` first.** It is the single source of truth for
   identity, about rows, stack list, projects, and links. Check `profile/assets/photo.jpg`
   exists.
2. **Fetch if real data is wanted.** `npm run fetch` with `GITHUB_TOKEN`. If the
   token is read-only that is fine (GraphQL only reads). Falling back to sample
   data is valid and expected when there is no token.
3. **Render.** `npm run render`. It throws on malformed SVG or wrong dimensions.
4. **Inspect, do not guess.** Use `PREVIEW_PNG` and open the PNGs of the cards
   you touched, in both light and dark. Never judge a visual change from the code
   alone — palette and photo ramps in particular have been wrong while looking
   "obviously right" on paper.
5. **Verify the motion contract in a real browser.** Open the SVG (or
   `preview.html`) in Chromium with Playwright:
   - `document.getAnimations()[0].effect.getTiming().duration` matches the card's
     `D` seconds × 1000.
   - At the hold point every animated element has opacity 1.
   - Emulate `reducedMotion: "reduce"` → `document.getAnimations().length === 0`
     and opacity 1 on animated groups.
   - `effect.getKeyframes()` shows the cubic-bezier easings, not all `linear`.
6. **Check the README**, not just the cards: count `<picture>` blocks, `<img>`
   tags, `alt="` attributes (they must be equal), and confirm the dark default
   `img src` plus the light `<source>`.
7. **Report** the preview link, what changed, and the file sizes. Ask before
   pushing; ask before deleting the user's original photo.
8. **Push only when told.** Then verify on the real page
   (`https://github.com/<username>`): images load, 0 broken, the default is dark
   and `prefers-color-scheme: light` resolves to `*-light.svg`.

## Working with the user's content

- **Identity comes from the repo, not from imagination.** Read the user's
  existing README and public repos before writing `config.json`. Every claim on a
  card must be evidenced: a repo, a README line, a public API response.
- **Stack list = tools you can evidence.** No aspirational logos. The one real
  stack in the reference repo has 13 items (Next.js, TypeScript, React, React
  Native, Expo, Supabase, Figma, Vercel, GitHub, Git, Cursor, opencode, Codex).
- **Project languages**: `fetch.mjs` stores `primaryLanguage` and `loadData`
  overrides `project.language` when the API reports one. Static sites with no
  detected language keep the language written in config (e.g. `Markdown`).
- **Email**: if the user has not given a real address, use
  `<username>@users.noreply.github.com` and flag it for them to replace.
- **About rows**: a message + ISO date, newest first. Rendered as `date` only.
- **`when` fields or other unused config keys**: do not leave dead fields around.

## Reference index

Read the one that matches what you're doing.

| File | Read it when |
|---|---|
| `references/architecture.md` | You need the repo layout, config schema, the CI workflow in full, or how to add a card end to end. |
| `references/design-tokens.md` | You are changing colours, typography, radii, or README widths. Exact hex tables for both themes. |
| `references/card-specs.md` | You are building, restyling or debugging a specific card. Geometry, delays and exact behaviours per card. |
| `references/motion-system.md` | You are touching keyframes, easing, loop durations, stagger, or `prefers-reduced-motion`. |
| `references/portrait-grid.md` | You are swapping the photo, changing the crop, or fighting the background. Includes the failed matte experiments and why. |
| `references/data-contract.md` | You are changing the GraphQL fetch, the JSON shape, sample data, streaks, stats scaling, language folding. |
| `references/svg-constraints.md` | You need to know what GitHub's `<img>` sandbox allows and how the font subset works. |
| `references/troubleshooting.md` | Something broke: broken glyphs, 403 push, spurious diffs, missing badges, wrong theme swap. |
| `references/example-config.json` | You want a complete, working config to copy. |

## Prompt index

Copy-paste prompts for a coding agent, in `prompts/`:

| File | Purpose |
|---|---|
| `prompts/01-build-from-scratch.md` | Full build for a new user/profile, from repo inspection to preview. |
| `prompts/02-create-a-card.md` | Add a new card type to the stack. |
| `prompts/03-restyle-a-card.md` | Redesign one existing card without breaking the contract. |
| `prompts/04-swap-portrait.md` | Replace the header photo, pick the crop and ramp, verify both themes. |
| `prompts/05-customize-palette.md` | Re-theme the whole system from a new brand palette. |
| `prompts/06-verify-and-ship.md` | Pre-push audit: browser checks, README audit, sizes, CI, push. |

## Definition of done

- [ ] `npm run render` exits 0 and reports the expected number of SVGs.
- [ ] Every SVG's PNG was eyeballed in light **and** dark.
- [ ] Loop duration, hold opacity and reduced-motion verified in a browser.
- [ ] README: `<picture>` count = card count; `alt` on every image; dark first.
- [ ] `preview.html` regenerated; 0 broken images at 1012 px.
- [ ] Sample-data badges present iff the data is sample data.
- [ ] Nothing pushed unless the user said push; original photo kept until told.
- [ ] Report includes: preview link, what changed, file sizes, what to replace.
