# Portrait grid

How the header turns a photo into a grid of squares, and what was learned the
hard way.

## Source asset

- `profile/assets/photo.jpg` (path set by `cfg.photo`, relative to repo root).
- Prepare it at **720 px wide** (JPEG, quality ~86, mozjpeg): a 1122×1402
  original → 720×900, ~53 KB. The renderer downsamples to 40 columns anyway;
  the larger source keeps the resize filter honest and the repo small.
- Keep the **whole frame** by default. The aspect ratio is preserved: the grid
  height follows the photo (`rows = round(40 × h / w)`), so a 4:5 photo gives a
  40×50 grid.
- The original uncropped photo can stay next to `photo.jpg` (untracked) as the
  user's source; never delete a user's photo without asking.

## Algorithm (`portraitLevels(file, cols = 40)`)

```js
const meta = await sharp(file).metadata();
const rows = Math.max(1, Math.round((cols * meta.height) / meta.width));
const { data, info } = await sharp(file)
  .resize(cols, rows, { fit: 'cover' })
  .removeAlpha()
  .raw()
  .toBuffer({ resolveWithObject: true });
```

- Luminance: `0.2126 R + 0.7152 G + 0.0722 B` per cell.
- Normalise over the **whole frame**: `lo = 1st percentile`, `hi = 99th
  percentile` of all cell luminances; `norm = clamp((lum - lo) / (hi - lo), 0, 1)`.
  (Earlier versions used 2nd/98th of the foreground only — irrelevant now that
  there is no matte.)
- Returns a `rows × cols` array of numbers 0..1 (no `null`s).

### Tone mapping (in `headerCard`)

| Theme | Formula | Meaning |
|---|---|---|
| dark | `level = round(norm^0.85 × 6)` | dark → `portrait[0]` (near-black), bright skin → `portrait[6]` (bright red). The lit side glows. |
| light | `level = round((1 - norm) × 6)` | ink density: pale wall → `portrait[0]` (fades into the plate), bright skin → mid, dark sweater → `portrait[6]` (deep red). |

7 tones because a face needs more gradation than the 5-step contribution ramp.
Palette tables: `design-tokens.md`.

### Grid & animation

- `cell = 7.8`, `pad = 1.4`, `px = 40`, `py = 15`, `rx = 1.7`. 40×50 → 312×390 px.
- One `<g class="pop">` per **column** with `animation-delay: x*20ms` → builds
  left to right over 780 ms.
- Plate behind: rounded rect at `(px-8, py-8)` sized `(cols*cell+16,
  rows*cell+16)`, `rx 12`, fill `theme.panel`, stroke `theme.border` 1.5.
- **No run merging.** Merging equal consecutive cells vertically cuts file size
  but turns the wall into striped bars — the square grid is the whole aesthetic.
  Keep one rect per cell (2000 cells/theme; header ≈ 194 KB per theme).

## The matting story (why there is none)

The reference photo: high-contrast B&W portrait, man in a black waffle-knit
sweater, arms crossed, **split studio wall — white on the left, black on the
right**, the split at ~52% of the width.

What was tried, and why each failed:

| Attempt | Result |
|---|---|
| Flood fill from the **average of the 4 corners** (older approach) | Removed 3 cells out of 1600. The four corners average to mid-grey while the wall is white on one side and black on the other. |
| Flood fill with **two references** (p10/p90 of the border) | Left a strip of "subject" cells where the two wall tones meet (the seam is a flat mid-tone band), plus patches where the white wall's falloff was >10 units from the reference. |
| Add a **flatness / seam rule** (flat mid-tone = backdrop) | Ate the sweater: downsampled knit texture is smooth enough to pass, leaving fragments. |
| Matte at **5× resolution** then majority-downsample | Worse: 1598/2000 cells marked backdrop, subject shattered. |
| Threshold on **extremes** (`lum > 225` / `lum < 20`) | The white wall vanishes; the black wall and the sweater vanish together — the person becomes a floating head/hands. |
| **Full-frame duotone, no matte** | Works. The sweaters, the black wall, the watch and the face all read as in the original. Chosen. |

Measurements that close the case (on the 40×50 downsample):

| Region | p5 | p25 | p50 | p75 | p95 |
|---|---|---|---|---|---|
| white wall (left) | 16 | 228 | 243 | 245 | 246 |
| white wall (near split) | 38 | 119 | 198 | 235 | 240 |
| black wall | 7 | 7 | 8 | 8 | 9 |
| sweater mid | 2 | 4 | 7 | 13 | 172 |
| sweater right | 3 | 4 | 5 | 9 | 107 |
| face | 22 | 54 | 117 | 190 | 235 |
| watch band | 1 | 4 | 7 | 9 | 48 |

**The sweater and the dark wall have the same median luminance (7 vs 8).**
Tone-based matting cannot separate them. Any future photo with dark clothes
against a dark wall will hit the same wall; the honest answer is the full frame
on a plate.

## Testing ramps at real size (recipe)

Never judge a ramp from the code. Generate a contact sheet with 2–4 candidate
ramps on the actual photo, at the real grid size, on the card and panel colours,
in both themes — then look at the PNG.

```js
// minimal ramp test: light candidates, same photo, same geometry
const ramps = {
  P1: (n) => Math.round((1 - n) * 6),
  P2: (n) => Math.round(Math.pow(1 - n, 0.55) * 6), // too washed: skin blows out
  P3: (n) => Math.round(Math.pow(1 - n, 0.7) * 6),
  P4: (n) => 1 + Math.round(Math.pow(1 - n, 0.55) * 5), // pink wash on the wall
};
```

Observed on the reference photo: `P1` (current) gives a pale wall that fades
into the plate, a readable face and a deep-dark sweater; `P2`/`P4` turn the
white wall into a pink field and blow out the face; dark theme `norm^0.85 × 6`
keeps the skin bright and the wall near-black. Dark theme with
`1 + norm^0.85 × 5` (no index 0) turns the whole wall into dark red — using the
full 0..6 range is cleaner.

## When the user wants a crop

Ask what should be framed. Then crop the **source** before writing `photo.jpg`
(extract with sharp, then resize to 720 wide) — never change the grid math.
A quick way to find a crop: render a contact sheet of `sharp.extract({left, top,
width, height})` boxes at the target aspect (4:5) and pick one. Keep the JPEG
square-ish if you want the portrait block to stay 312 × 312; a 4:5 block is
312 × 390.

## Debugging checklist

- All cells one colour → check the `portrait` array has 7 entries.
- Background leaks → confirm no matte code path is active; the plate is drawn
  **before** the portrait.
- Portrait looks inverted in one theme → light uses `(1 - norm)`, dark uses
  `norm`.
- Portrait block clipped at the bottom → `py + rows*cell` must be ≤ `H - 7`
  (the plate adds 8 px). For H=420 and 50 rows: py 15 + 390 = 405. ✓
- Regenerate the PNG dump: `PREVIEW_PNG=<dir> npm run render` then open
  `header-light.png` and `header-dark.png`.
