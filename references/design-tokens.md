# Design tokens

Every value lives in `THEMES` at the top of `profile/render.mjs`. Cards never
hard-code a hex value; they read `theme.bg`, `theme.border`, `theme.text`,
`theme.muted`, `theme.panel`, `theme.shades[n]`, `theme.portrait[n]`,
`theme.glint`.

## Palette

### Light

| Token | Hex | Use |
|---|---|---|
| `bg` | `#FBF3EC` | card background |
| `border` | `#EAD3CC` | 1 px card outline, rules, tile and pill strokes |
| `text` | `#1E0B0C` | primary text, icons |
| `muted` | `#7A5E5A` | secondary text, labels, dates, axes |
| `panel` | `#F7ECE5` | tile / pill / link-plate / photo-plate fill |
| `glint` | `#F08A80` | light sweep across the name |
| `shades[0..4]` | `#F1E2DD` `#F7C6BF` `#F08A80` `#E1141A` `#9A0B10` | contribution levels 0–4, stats towers, language grid, streak heatmap |
| `portrait[0..6]` | `#F1E2DD` `#F7C6BF` `#F3A79F` `#F08A80` `#E1141A` `#B70E14` `#9A0B10` | header grid, 7 tones (index 0 = palest wall, 6 = darkest) |

### Dark

| Token | Hex | Use |
|---|---|---|
| `bg` | `#140A0B` | card background |
| `border` | `#2E1A1C` | outline, rules, strokes |
| `text` | `#FBF3EC` | primary text, icons |
| `muted` | `#A98F8B` | secondary text, labels |
| `panel` | `#1C0F10` | tile / pill / plate fill |
| `glint` | `#FF5A5E` | name light sweep |
| `shades[0..4]` | `#24100F` `#5A0D12` `#9A1218` `#E1141A` `#FF5A5E` | contribution levels 0–4, towers, languages, streak |
| `portrait[0..6]` | `#24100F` `#5A0D12` `#7A1015` `#9A1218` `#C41419` `#E1141A` `#FF5A5E` | header grid, 7 tones (index 0 = darkest wall, 6 = brightest skin) |

Notes

- The accent is one red family. `E1141A` is the shared anchor in both themes.
- `shades` is 5 steps (contribution levels 0–4). `portrait` is 7 steps — it
  needs finer gradation for a face. `shades[4]` is the "ink" colour (name,
  hashes, tower blocks, streak values, dots, footer squares, project titles).
- The light and dark ramps are not simple inversions: light goes pale→dark red,
  dark goes near-black→bright red. Both end at a saturated red at the high end
  of "ink".

## Typography

- **Family**: JetBrains Mono Regular, embedded per card as base64 woff2 subset
  (see `svg-constraints.md`). CSS: `font-family:JBM,ui-monospace,SFMono-Regular,Menlo,Consolas,monospace`.
- **One weight** (400) in the font file; `font-weight="700"` is requested on a
  few headings/numbers and is synthesised by the renderer. Do not add a bold
  font file — it would break the subset budget.
- **Character width** is `0.6 × size` (`MONO = 0.6`). `textW(s, size)` uses it
  for pills and truncation; `cut(s, maxW, size)` appends `…`; `wrap(s, size,
  maxW, maxLines)` word-wraps.
- `text{white-space:pre}` — spacing is significant.
- **Pixel font** (header only): `PIXEL` map, 5×7 glyphs per character, 6 columns
  per glyph (5 pixels + 1 gap), 7 rows. Supported: A–Z, 0–9, space, `. - @ / :
  # > < ! ? + %`. Unknown characters render as `?`. Glyph cell is square.

Type scale used across cards:

| Size | Where |
|---|---|
| 26 | `Projects` heading |
| 24 | stats value on top of the towers |
| 27 | streak stat values |
| 22 | role in header |
| 19 | footer command, project name |
| 17 | about commit message, location |
| 15 | git-log command, hash, footer note |
| 14 | `(HEAD -> main)`, about dates, link labels |
| 13.5 | project description |
| 13 | card titles ("GitHub stats · last 12 months", "Languages · by code size", "Contributions · last 12 months", stack tile labels, `N repositories`) |
| 12.5 | project language |
| 12 | stats axis labels, language percentages |
| 10.5 | month/weekday labels, streak stat labels, `less`/`more`, tag pills |
| 10 | `Sample data` badge |

## Geometry

| Token | Value |
|---|---|
| Full-width card | `FULL = 1280` |
| Half-width card | `HALF = 630` |
| Link card | 300 × 130 |
| Card corner radius | 18 (background rect inset 0.5 with 1 px stroke) |
| Small square radius | 1.7 (portrait) → 2.5–3 (grids), 2–2.2 (name/noise), 6 (pills/badges), 14 (tiles, link panel) |
| Default `sq()` radius | 2 when omitted |
| `r2()` | rounds geometry to 2 decimals in the SVG output |

## README layout widths (1012 px GitHub content width)

| Row | Width |
|---|---|
| header, about, stack, streak, projects heading, footer | `100%` |
| stats + languages | `49%` each |
| each project card | `49%` (2 per row) |
| each link card | `23%` (4 in one row) |

Images are vertically centered by the preview CSS (`img{vertical-align:middle}`
+ `<p align="center">`).

## Re-theming checklist

If you change the palette:

1. Put every hex in `THEMES` only. Never inline a colour in a builder.
2. Keep `shades` at 5 entries and `portrait` at 7 — the code indexes them
   directly (`shades[level]`, `portrait[level]`).
3. Check contrast for `text` on `bg`, `muted` on `bg`, `shades[4]` on `bg`, and
   the `glint` against `shades[4]`.
4. Check the portrait ramp in both themes with the real photo — the middle
   entries decide whether a face reads. See `portrait-grid.md` for the ramp test
   recipe.
5. Check `sampleBadge` and pill text (`muted` on `panel`).
