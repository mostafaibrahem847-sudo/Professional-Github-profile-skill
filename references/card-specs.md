# Card specs

All coordinates are SVG user units on the card's own canvas. `W` is card width,
`H` card height, `D` loop duration in seconds. Colours refer to `theme.*` from
`design-tokens.md`. Every card returns
`{ name, w, h, theme, body, css, label }`; `card()` adds the `<svg>` shell, the
subset `@font-face`, `baseCss()` and the rounded background rect
(`x=.5 y=.5 w-1 h-1 rx=18 fill=bg stroke=border`).

Animation classes come from `animCss(D)` (`pop`, `drop`, `flip`, `fade`, `row`)
or a card-local keyframe; see `motion-system.md`. `delays(ms)` emits
`style="animation-delay:...ms"`; pass an array for comma-separated delays when
an element runs two animations.

---

## 1. Header — `header`, 1280 × 420, D = 12

Two halves: square portrait on the left (x 40–352), pixel name and text on the
right (from x 440).

### Portrait grid

- `levels = await portraitLevels(photo, 40)` → `cols = 40`, `rows = round(40 ×
  photoHeight / photoWidth)` (50 for a 4:5 photo), each value a 0..1 luminance
  norm.
- Geometry: `cell = 7.8`, `pad = 1.4` (square size `cell - pad = 6.4`), `px = 40`,
  `py = 15`, `rx = 1.7`. Grid spans 312 × 390 → 40..352 × 15..405.
- **Plate behind the grid**:
  `<rect x="${px-8}" y="${py-8}" width="${pcols*cell+16}" height="${prows*cell+16}" rx="12" fill="${theme.panel}" stroke="${theme.border}" stroke-width="1.5"/>`
  → 32..360 × 7..413. Drawn **before** the portrait so it sits behind.
  It makes the studio backdrop read as a framed print instead of a hole.
- Tone mapping (norm 0 = darkest pixel, 1 = brightest):
  - dark theme: `level = round(norm^0.85 × 6)`
  - light theme: `level = round((1 - norm) × 6)`
  - colour `theme.portrait[level]`.
- Animation: one `<g class="pop" style="animation-delay:{x×20}ms">` per
  **column** x; 40 columns → last starts at 780 ms. This is the left-to-right
  build.
- Do **not** merge runs vertically into tall rects — it turns the grid into
  stripes and loses the square aesthetic (tried; reverted). 2000 rects per
  theme; the header is ~194 KB per theme at this grid size.
- Do **not** matte the background out. See `portrait-grid.md` for the tone
  measurements that prove why for dark clothing against a dark wall.

### Name (5×7 pixel font)

```
name   = String(cfg.name).slice(0, 8).toUpperCase()
cols   = name.length * 6 - 1          // 5 px glyph + 1 px gap, no trailing gap
avail  = W - 440 - 40 = 800
ncell  = min(18, floor(avail / cols)) // 18 for a 7-letter name
nx     = 440, ny = 100
```

- One column of 7 squares per font column. Square = `ncell - 2.2`, `rx = 2.2`,
  `fill = theme.shades[4]` unless noted.
- **Noise layer** (`graph:${cfg.username}` RNG): for each column, 7 squares with
  random shade 0–4, wrapped in `<g class="noise" opacity="0" style="animation-delay:{c×14}ms">`.
  `@keyframes noise`: 0% opacity 0 → 4% .95 → 24% .95 → 32% 0. It's the random
  contribution graph the name resolves out of.
- **Letters layer**: for each font column build the glyph rows; a square only
  where the glyph bit is 1 (and only for glyph columns 0–4, never the gap
  column). Wrap in `<g class="name" fill="${theme.shades[4]}" style="animation-delay:{700 + c×26}ms,{2500 + c×26}ms">`.
  - **Squares inside `.name` must omit `fill`** (`sq(..., null, ...)`) so they
    inherit the group's `fill`, which the `glint` keyframe animates.
  - `.name{animation:pop ${D}s linear infinite,glint ${D}s linear infinite}` —
    the two comma-separated delays target `pop` and `glint` respectively.
  - `@keyframes glint`: 0%,24% → `shades[4]`; 29% → `glint`; 34%,100% →
    `shades[4]` (the light sweep, with a per-column delay creating the movement
    from 2500 ms).

### Text

- role: `txt(440, 288, cut(cfg.role, 780, 22), { size: 22, fill: theme.text, cls: 'fade', delay: 1500 })`
- location: `txt(440, 322, cfg.location, { size: 17, fill: theme.muted, cls: 'fade', delay: 1650 })`

`label`: `${cfg.name} — ${cfg.role}, ${cfg.location}`.

---

## 2. About — `about`, 1280 × 320, D = 11

A fake `git log --graph --oneline` of the `about` entries (max 5).

- Command line: `txt(40, 52, 'git log --graph --oneline', { size: 15, fill: muted })`.
- Rule: `<line x1=40 y1=70 x2=W-40 y2=70 stroke=border stroke-width=1>`.
- Rows: `top = 100`, `step = 56`, `y = top + i*56`, `lineX = 52`.
- Vertical branch line: from `firstY = top - 6 = 94` to
  `lastY = top + (rows.length - 1)*step - 6`; class `line`, stroke `shades[1]`,
  width 2, round caps. `len = lastY - firstY`. CSS:
  `.line{stroke-dasharray:${len};stroke-dashoffset:0;animation:draw ${D}s linear infinite}`
  with `@keyframes draw` 0% dashoffset `len` → 14% `0` → 88% `0` → 94–100%
  `len` (eased; see motion-system).
- Each row is `<g class="row" style="animation-delay:${320 + i*140}ms">` with:
  - dot: `sq(lineX - 4.5, y - 6 - 4.5, 9, shades[4], { rx: 2 })` (the `-6` puts
    the dot on the text's optical centre)
  - hash: `hash7(message)` at x 76, size 15, `shades[4]`. `hash7` is FNV-1a over
    the string → 8 hex chars, first 7 used. Deterministic, changes if the
    message changes.
  - `(HEAD -> main)` at x 160, size 14, muted — **first row only**.
  - message: `cut(commit.message, 780, 17)` at x 310, size 17, `theme.text`.
  - date: right aligned at `W - 40`, size 14, muted.
- Row width budget: message must end before the date; `cut(..., 780, 17)` keeps
  it left of ~1090 while the date is right-anchored at 1240.

`label`: `About — recent work as a git log graph`.

---

## 3. Stack — `stack`, 1280 × H, D = 12

Dynamic height: `pad = 36`, `gap = 12`, `cols = 8`, `tileW = (1280 - 72 - 84) / 8 = 140.5`,
`tileH = 112`, `items = cfg.stack.slice(0, 16)`, `rows = ceil(n / 8)`,
`H = pad*2 + rows*tileH + (rows-1)*gap`.
(13 items → 2 rows → H = 308. 8 items → H = 184.)

- Tile position: `col = i % 8`, `row = floor(i / 8)`,
  `x = pad + col*(tileW+gap)`, `y = pad + row*(tileH+gap)`.
- Tile: `<g class="flip" style="animation-delay:${120 + i*70}ms">` containing
  - `sq(x, y, tileW, panel, { rx: 14, h: tileH, stroke: border, sw: 1 })`
  - `icon(item, x + (tileW-26)/2, y + 24, 26, theme.text)` — 26 px logo
  - `txt(x + tileW/2, y + 86, cut(item, tileW-16, 13), { size: 13, fill: muted, anchor: 'middle' })`

### Icon lookup (`icon(name, x, y, size, color)`)

1. `ICONS` map: every `simple-icons` export starting with `si` that has a
   `path`, keyed by `slug(value.title ?? key)` where `slug` lowercases and strips
   non-alphanumerics. Rendered as
   `<g transform="translate(x y) scale(size/24)"><path d="…" fill="color"/></g>`.
2. `LINE_ICONS` — hand-drawn 24 px stroke icons for marks simple-icons lacks:
   - `mail` — envelope (`M3.5 6.5h17v11h-17V6.5zM3.5 6.8l8.5 6 8.5-6`)
   - `reactnative` — phone outline with home bar
   - `codex` — terminal `>_` (`M4.4 7.2 9.2 12l-4.8 4.8M12.6 17h7`)
   Stroke `color`, width 1.8, round caps/joins, no fill.
3. Fallback: rounded square outline `rect(3,3,18,18,rx 4.5)` + centre dot
   `rect(9.5,9.5,5,5,rx 1)` filled.
   **Never let two different items fall back to the same generic icon** — add a
   `LINE_ICONS` entry instead (React Native, Codex and Email were all generic
   boxes until each got its own line icon).

`label`: `Stack — ${items.length} tools`.

---

## 4. Stats — `stats`, 630 × 320, D = 11

Header `txt(28, 40, 'GitHub stats · last 12 months', { size: 13, fill: muted })`,
plus `sampleBadge(theme, W-28, 40)` when `data.sample`.

Items, in order: `commits` (data.commits), `PRs` (pullRequests), `issues`,
`stars`, `repos` (repoCount).

- **Log scale** so one huge number doesn't flatten the rest:
  `blocks(v) = max<=0 ? 1 : max(1, round(log10(v+1) / log10(max+1) * 9))`,
  where `max = max(values)`. Result 1..9 blocks.
- Layout: `colW = (630 - 56) / 5 = 114.8`, column centre `cx = 28 + i*colW + colW/2`,
  block `x = cx - 23`, `blockW = 46`, `blockH = 13`, `pitch = 17`, `bottom = 268`.
- Blocks stack bottom-up: `y = bottom - (b+1)*pitch`, fill `shades[4]`,
  `rx = 3`, class `drop`, delay `200 + i*80 + b*45`.
- Value: `txt(cx, bottom - n*pitch - 12, String(value), { size: 24, fill: text, weight: 700, anchor: 'middle', cls: 'fade', delay: 200 + i*80 + n*45 + 120 })`.
- Label: `txt(cx, bottom + 26, label, { size: 12, fill: muted, anchor: 'middle', cls: 'fade', delay: same })`.

`label`: `Stats — ${values joined "N label"}`.

---

## 5. Languages — `languages`, 630 × 320, D = 11

Header `txt(28, 38, 'Languages · by code size', { size: 13, fill: muted })` +
sample badge when `data.sample`.

- Shares: `pct = size / total * 100` over `data.languages`.
- **Top 4 only** + fold: `top = ranked.slice(0, 4)`, `restPct = sum(ranked.slice(4))`;
  if `restPct > 0.5` add `{ name: 'other', pct: restPct }` coloured `theme.muted`
  (otherwise the share is dropped silently — under half a percent).
  Reason: only the 4 non-empty `shades` read as distinct keys next to `bg`; a
  5th shade does not exist.
- **Grid**: `x0 = 28`, `y0 = 64`, `pitch = 24`, `size = 19.5`, `rx = 3`, 10×10.
  Cell index 0..99 in row-major order (r = floor(i/10), c = i%10) = 1 % each,
  filled in rank order. Shade: cumulative bounds from the legend; cell i takes
  the first legend entry whose cumulative percent (rounded) exceeds i. Each
  square is class `pop`, delay `260 + i*12` (100 squares → last at 1448 ms).
- **Legend**: at `x = pad + 272` (300), `y = 80 + i*27`; swatch
  `sq(pad+272, y-11, 12, legendShade(i), { rx: 2.5 })`; name at `pad + 292`,
  size 13, `text`, cut to 190 px; percent right-aligned at `W - pad`, size 12,
  muted, one decimal (`57.4%`).

`label`: `Languages — ${legend.map(name pct)}`.

---

## 6. Streak — `streak`, 1280 × 300, D = 14

Header `txt(44, 40, 'Contributions · last 12 months', { size: 13, fill: muted })`
+ sample badge at `W - 44` when `data.sample`.

- Graph: `x0 = 64`, `y0 = 96`, `pitch = 16`, `size = 13.5`, columns = weeks
  (Sun..Sat top to bottom), 53-ish columns. Square `rx = 2.5`.
- Levels: `level(c) = c === 0 ? 0 : min(4, 1 + floor(c/max * 3.999))`, `max` =
  busiest day in the calendar. Empty days use `shades[0]`.
- Month labels: drawn at `y = 84` at the x of the week column where the month
  changes (weekday-agnostic; first day of the week drives it), size 10.5, muted.
  Months: Jan..Dec.
- Weekday labels: `Mon`, `Wed`, `Fri` at `x0 - 10`, rows 1, 3, 5:
  `y = y0 + (1 + i*2)*pitch + size/2 - 2`, size 10.5, muted, `anchor: 'end'`.
- Each week is one `<g class="pop" style="animation-delay:${w*18}ms">`.
- **Longest-streak highlight**: every day whose date is between
  `streaks.longest.start` and `.end` inclusive gets class `glint`, fill
  `shades[max(base, 2)]` (never darker than level 2 so it's visible),
  delay `1800 + index*40` where `index` counts through the streak days from 0.
  `.glint{animation:glow ${D}s linear infinite}` with
  `@keyframes glow` 0–20% stroke transparent width 0 → 27% stroke `shades[4]`
  width 2.4 → 35–100% transparent (eased). The days light up one at a time in
  date order.
- **Scale legend** (bottom left, fills the dead space): `<g class="fade"
  delay 1100>` at `y = 236`: `less` label (10.5 muted) at `x0`, five squares
  `shades[0..4]` at `x0 + 34 + i*pitch`, `more` at `x0 + 34 + 5*pitch + 8`.
- **Stat column** at `x = 980`, `y = 84 + i*72`, delays `900 + i*180`:
  - label 10.5, `muted`, `letter-spacing 0.6`, `cls: fade`, delay base
  - value 27, `shades[4]`, weight 700, delay base + 60
  - sub 10.5, muted, delay base + 120
  - Rows: `TOTAL CONTRIBUTIONS` / total / `in the last year`;
    `CURRENT STREAK` / `${days} day|days` / `${start} → ${end}` or
    `no active streak`; `LONGEST STREAK` / `${days} day|days` /
    `${start} → ${end}` or `no streak yet`.

`label`: `Contributions — ${total} total, current streak ${n} days, longest ${n} days`.

---

## 7. Projects — `projects` heading 1280 × 120 + `project-N` 630 × 200, D = 10

### Heading

`txt(40, 74, 'Projects', { size: 26, fill: text, weight: 700, cls: 'fade' })` and
right-aligned `txt(W-40, 72, '${cfg.projects.length} repositories', { size: 13,
fill: muted, anchor: 'end', cls: 'fade', delay: 200 })`. One card per user, no
stagger. `label`: `Projects — N repositories`.

### Project card (`projectCard(theme, project, index)`)

- `pad = 28`.
- Title: `txt(28, 48, cut(project.name, 574, 19), { size: 19, fill: shades[4], weight: 700, cls: 'fade', delay: 60 })`.
- Description: `wrap(project.description, 13.5, W-56, 2)` → up to 2 lines at
  `y = 80 + i*21`, size 13.5, muted, delay `140 + i*60`.
- Language line: `<g class="fade" delay 320>`: dot `sq(28, 130, 9, shades[4], {rx: 2})`
  + text at `(44, 138)`, size 12.5, muted.
- Tags: `project.tags.slice(0, 3)`, pill width `textW(label, 10.5) + 18`,
  `label = cut(tag, 120, 10.5)`, pill `sq(x, 156, w, panel, { rx: 6, h: 22, stroke: border, sw: 1 })`,
  text centred at `(x + w/2, 171)`, size 10.5, muted; gap 8; delay `380 + i*60`.
- `label`: `${name} — ${description}`.

In the README every project card is wrapped in
`<a href="${esc(project.url)}">…</a>`. `data.repos` overrides `project.language`
when GitHub reports a primary language for the repo (case-insensitive name
match).

---

## 8. Links — `link-<key>`, 300 × 130, D = 10

`LINK_META`:

| key | label | icon |
|---|---|---|
| `instagram` | Instagram | Instagram |
| `github` | GitHub | GitHub |
| `linkedin` | LinkedIn | LinkedIn |
| `email` | Email | Mail |

Unknown key → `{ label: key, icon: key }` (generic icon unless simple-icons has
it).

- Whole thing in one `<g class="pop">` (no delay):
  - inner panel: `sq(16, 16, 268, panel, { rx: 14, h: 98, stroke: border, sw: 1 })`
  - icon 32 px centred: `icon(meta.icon, W/2 - 16, 32, 32, theme.text)`
  - label: `txt(W/2, 96, meta.label, { size: 14, fill: text, anchor: 'middle' })`
- README: wrapped in `<a href="${esc(url)}">`, width 23%, four per row.

`label`: `${meta.label} — ${url}`.

---

## 9. Footer — `footer`, 1280 × 150, D = 12

- Left: `txt(45, 58, '$ git push origin main', { size: 19, fill: text, cls: 'fade' })`
- Right: `txt(W-45, 58, 'Everything up-to-date', { size: 15, fill: shades[4], anchor: 'end', cls: 'note', delay: 0 })`
  `@keyframes note`: 0–30% opacity 0 → 36% 1 → 88% 1 → 94–100% 0 (eased). It
  appears only after the bar has filled.
- Bar: 46 squares, `size = 20`, `gap = 6`, `rx = 3`, `width = 46*26 - 6 = 1190`,
  `x0 = (1280-1190)/2 = 45`, `y = 86`. Each `sq(..., shades[4], { rx: 3, cls: 'bar', delay: 200 + i*18 })`.
  `@keyframes bar`: 0% fill `shades[0]` → 22% `shades[4]` → 88% → 94–100%
  `shades[0]`. Last square starts at 1010 ms.

`label`: `Footer — git push origin main, everything up-to-date`.

---

## Cross-card notes

- **`sampleBadge(theme, x, y)`**: pill of width `textW('Sample data', 10) + 18`
  right-anchored at `x`, `y - 13`, height 20, rx 6, fill `panel`, stroke
  `border`; text centred at `(x - w/2, y + 1)`, size 10, muted. Used **only**
  on `stats`, `languages`, `streak` when `data.sample === true`.
- **`label` is the alt text** for the picture in the README. Keep it
  descriptive, include the real numbers it shows.
- Every card must remain legible at 50% scale in the README (`1012 px` column
  → `~496 px` for half cards).
