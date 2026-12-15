# Architecture

## Repo layout

```
repo/
├── README.md                        generated, do not edit by hand
├── preview.html                     generated + gitignored (local preview only)
├── package.json                     scripts + exact pinned deps
├── package-lock.json                committed — CI runs `npm ci`
├── .gitignore                       node_modules, profile/data, preview.html, .preview*.log
├── .github/workflows/profile-cards.yml
└── profile/
    ├── config.json                  the ONLY hand-edited file
    ├── fetch.mjs                    GitHub GraphQL → profile/data/github.json
    ├── render.mjs                   everything else: builders, README, preview, validation
    ├── preview.mjs                  static server on :4173
    ├── assets/photo.jpg             portrait source (720 px wide, 4:5)
    ├── fonts/JetBrainsMono-Regular.ttf  committed for hermetic CI (OFL)
    ├── data/github.json             fetched data, gitignored
    └── cards/                       34 SVGs: <name>-light.svg + <name>-dark.svg
```

One file per concern: fetch only fetches, render only renders (it reads
`profile/data/github.json` if present and falls back to sample data if not),
preview only serves.

## package.json

```json
{
  "name": "profile-cards",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "description": "GitHub profile README rendered as animated SVG cards made of squares.",
  "scripts": {
    "fetch": "node profile/fetch.mjs",
    "render": "node profile/render.mjs",
    "build": "node profile/fetch.mjs && node profile/render.mjs",
    "preview": "node profile/preview.mjs"
  },
  "dependencies": {
    "sharp": "0.35.6",
    "simple-icons": "16.41.0",
    "subset-font": "2.10.0"
  }
}
```

- **sharp** — reads the portrait, parses every generated SVG to validate it
  parses and has the exact dimensions, and (with `PREVIEW_PNG`) dumps PNGs for
  review.
- **simple-icons** — brand logo paths. Looked up by slugified title; see
  `card-specs.md` § stack for the fallback chain.
- **subset-font** — subsets JetBrains Mono to a `woff2` per card.
- ES modules only, no bundler, no runtime dependencies.

## config.json schema

```json
{
  "username": "octocat",
  "name": "MOSTAFA",
  "role": "Designer & vibe-coder, building with AI",
  "location": "EGYPT",
  "photo": "profile/assets/photo.jpg",

  "about": [
    { "message": "Building How-kol-yom-akl, a voice-first recipe app", "date": "2026-12-15" }
  ],

  "stack": ["Next.js", "TypeScript", "React"],

  "projects": [
    {
      "name": "motion-skill",
      "url": "https://github.com/user/motion-skill",
      "description": "Motion-graphics technique library: frame-accurate video breakdowns and build guides.",
      "language": "Markdown",
      "tags": ["Motion", "Docs", "Skills"]
    }
  ],

  "links": {
    "instagram": "https://instagram.com/...",
    "github": "https://github.com/...",
    "linkedin": "https://www.linkedin.com/in/...",
    "email": "mailto:user@users.noreply.github.com"
  }
}
```

| Field | Rules |
|---|---|
| `username` | GitHub login. Seeds the deterministic RNG and the sample-data RNG; used as the GraphQL login. |
| `name` | Uppercased and sliced to 8 chars for the pixel font (`String(cfg.name).slice(0, 8).toUpperCase()`). 5×7 glyphs, 6 columns per glyph (5 + 1 gap). |
| `role` | Cut to fit 780 px at 22 px (`cut(role, 780, 22)`). |
| `location` | Drawn as-is, 17 px, muted. |
| `photo` | Path relative to repo root. See `portrait-grid.md`. |
| `about` | Max 5 rows are rendered (`cfg.about.slice(0, 5)`). Each `{ message, date }`; `message` cut to 780 px at 17 px; `date` right-aligned. There is no `when` field — do not add unused keys. |
| `stack` | Up to 16 rendered (`slice(0, 16)`), 8 per row. Each string is looked up in simple-icons by slug (`lowercase, strip non-alphanumeric`). |
| `projects` | All entries rendered (no cap). Each gets its own card `project-1..N`, wrapped in `<a href>` in the README, two per row at 49%. Heading card shows `${projects.length} repositories`. |
| `links` | Max 4 rendered (`Object.entries(cfg.links).slice(0, 4)`), 23% each. Known keys: `instagram`, `github`, `linkedin`, `email`. Unknown keys fall back to label = key, icon = key (generic icon). |

There is no `about.when`, no theme override, no per-card on/off switch. Adding
config fields nobody reads is noise — the config is the contract.

## fetch.mjs

Reads `profile/config.json` for `username`, then queries GitHub GraphQL. If
`GITHUB_TOKEN` is unset it prints

```
No GITHUB_TOKEN set — skipping the fetch. Cards will use sample data.
```

and exits 0, so `npm run build` never breaks without a token. Full query and
JSON shape: `data-contract.md`.

## render.mjs structure

1. **constants** `HALF = 630`, `FULL = 1280`.
2. **palette** `THEMES = { light: {...}, dark: {...} }` (see `design-tokens.md`).
3. **helpers** `r2`, `esc`, `textW` (MONO = 0.6), `delays`, `hash7`, `rng`
   (xorshift seeded by FNV-1a), `sq`, `txt`, `cut`, `wrap`.
4. **font** `fontFace(text)` → base64 woff2 `@font-face`; caches per unique
   character set.
5. **keyframes** `KEYFRAMES`, `baseCss()`, `animCss(dur)`.
6. **`card({ w, h, theme, body, css, label })`** — wraps body in an `<svg>` with
   `width`, `height`, `viewBox`, `role="img"`, `aria-label`; injects the subset
   font from `body.replace(/<[^>]*>/g, '')` plus `baseCss()` and the card's `css`;
   draws the card background rect (`x=.5 y=.5 w-1 h-1 rx=18`, fill `bg`, stroke
   `border` 1px).
7. **icons** simple-icons map + `LINE_ICONS` + generic fallback.
8. **photo** `portraitLevels(file, cols = 40)`.
9. **card builders** one function per card type, each returns
   `{ name, w, h, theme, body, css, label }`.
10. **data** `sampleData(cfg)`, `loadData(cfg)`.
11. **README** `picture()`, `readmeBody()`, `previewPage()`.
12. **main** builds `builders` (one entry per card *instance*), loops
    `[light, dark]` for each, writes the files, validates each SVG with sharp,
    writes README + preview, prints:
    `Rendered N SVGs → profile/cards/` and
    `Wrote README.md and preview.html` (+ ` (sample data)` when applicable).

### Adding a card type (summary)

1. Write `function myCard(theme, cfg, data)` returning
   `{ name, w, h, theme, body, css, label }`. Use `sq`, `txt`, `delays`,
   `animCss(D)`; keep the resting state finished.
2. Add `(theme) => myCard(theme, cfg, data)` to `builders` in `main()`.
3. Add its geometry tests to your head (exact w/h) — sharp will enforce them.
4. Add a README row: `blocks.push(line([picture('my-card', alt('my-card'), '100%', scheme)]))`
   — or `49%` paired, `23%` for link buttons — and wrap in `<a>` if clickable.
5. `npm run render`, inspect PNGs (both themes), run the browser motion checks.
6. If it consumes data, decide whether it needs the `sampleBadge`.

## README generation

`readmeBody(cfg, cards, scheme)` emits `<p align="center">` rows:

1. header — 100%
2. about — 100%
3. stack — 100%
4. stats (49%) + languages (49%) in one row
5. streak — 100%
6. projects heading — 100%
7. project pairs — 49% each, two per row, each wrapped in `<a href="${url}">`
   (an odd last project sits alone centered)
8. links — four at 23% each, wrapped in `<a href>`
9. footer — 100%

`picture(name, alt, width, scheme)`:

```html
<picture>
  <source media="(prefers-color-scheme: light)" srcset="profile/cards/NAME-light.svg">
  <img src="profile/cards/NAME-dark.svg" alt="..." width="49%">
</picture>
```

**Dark is the default `<img>`; light is the media-matched `<source>`.** When
`scheme` is passed (preview page), a plain `<img>` is emitted instead.

`alt` comes from each card spec's `label` (stored in a `Map` by `name`).
`esc()` escapes `& < > "`.

## preview.mjs

`node:http` static server rooted at `process.cwd()`, port `PORT` or 4173. `/`
serves `preview.html`. Guards path traversal with `file.startsWith(ROOT)`.
MIME map: html, svg, png, jpg, json. `cache-control: no-store`.

`preview.html` renders a 1012 px GitHub-width column with two panels, **dark
first**, each generated with `readmeBody(cfg, cards, scheme)` so it carries the
same `<picture>` markup as the README with explicit scheme. Title:
`Profile cards — light and dark`.

## CI workflow (`.github/workflows/profile-cards.yml`)

```yaml
name: Profile cards

on:
  schedule:
    - cron: '17 4 * * *'
  workflow_dispatch:
  push:
    paths:
      - 'profile/**'
      - '!profile/cards/**'

permissions:
  contents: write

concurrency:
  group: profile-cards
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: npm

      - run: npm ci

      - name: Fetch GitHub data
        run: node profile/fetch.mjs
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      - name: Render cards and README
        run: node profile/render.mjs

      - name: Commit if anything changed
        run: |
          git config user.name 'github-actions[bot]'
          git config user.email '41898282+github-actions[bot]@users.noreply.github.com'
          git add README.md profile/cards
          if git diff --cached --quiet; then
            echo 'Nothing changed.'
            exit 0
          fi
          git commit -m 'chore: refresh profile cards'
          git push
```

Why it is shaped this way:

- **Daily at 04:17 UTC**, plus manual dispatch, plus pushes that touch
  `profile/**` except the generated `cards/`. Changing config or code re-renders
  immediately; generated output changes do not loop the Action.
- **Built-in `GITHUB_TOKEN`** (not a PAT). `permissions: contents: write` is
  required to commit back.
- **`concurrency`** cancels a run superseded by a newer push.
- **`git diff --cached --quiet`** means no commit on days when nothing changed
  (deterministic rendering + stable data → no churn).
- Node 22 on CI while local was Node 24 — keep code free of version-specific
  APIs.

### Pushing the workflow file

A fine-grained PAT needs **Workflows: Read and write** in addition to
**Contents: Read and write** to push a commit that adds or edits a file under
`.github/workflows/`. Without it GitHub rejects the whole push:

```
refusing to allow a Personal Access Token to create or update workflow
`.github/workflows/profile-cards.yml` without `workflow` scope
```

Recovery: commit everything else, push that, then either grant the permission
and push the workflow in a follow-up commit, or paste the file through the
GitHub web UI. See `troubleshooting.md`.
