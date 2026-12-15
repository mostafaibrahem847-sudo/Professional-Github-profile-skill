# SVG constraints (what GitHub actually allows)

SVGs in a README are loaded with `<img src="…svg">` (through GitHub's camo
proxy). That means the document is an **isolated image**: no scripting, no
network, no outside fonts, no interaction. The constraints below are the
contract that keeps every card rendering.

## Allowed

- Inline `<style>` with CSS **keyframes**, `@media` queries, `@font-face` data
  URIs.
- `<svg>`, `<g>`, `<rect>`, `<line>`, `<path>`, `<text>`, `<defs>`, gradients —
  all plain presentation markup.
- `role="img"` and `aria-label` on the root `<svg>` (some renderers read them).
- CSS transforms with `transform-box: fill-box; transform-origin: center` on
  shapes and groups.

## Forbidden / pointless

- `<script>`, event handlers (`onclick=`), `<a>` **inside** the SVG (the whole
  SVG is an image; nothing inside it is clickable — each project and link is
  its own card wrapped in `<a href>` in the README).
- External `href`/`xlink:href`, `<image href="http…">`, `@import`, remote fonts.
- `:hover`, `:focus`, transitions tied to pointer events.
- `SMIL` (`<animate>`) — CSS keyframes are the supported path here and easier to
  verify with `document.getAnimations()`.
- Relying on the font if the glyph is missing — see subsetting below.

## Font subsetting

JetBrains Mono lives at `profile/fonts/JetBrainsMono-Regular.ttf` (committed so
CI is hermetic). Per card:

```js
const text = body.replace(/<[^>]*>/g, '');   // every character drawn on the card
const face = await fontFace(text);
```

- `fontFace` subsets the TTF to the unique sorted characters of `text` with
  `subset-font` (`targetFormat: 'woff2'`), base64-encodes it, and caches by the
  sorted character key (many cards share a character set).
- Emits `@font-face{font-family:JBM;src:url(data:font/woff2;base64,…) format('woff2');font-style:normal;font-weight:400}`.
- Only `<text>` content counts. If you draw a character via `aria-label` or an
  attribute it is not in the subset — keep all visible strings in `txt()`.
- `text{font-family:JBM,ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;white-space:pre}`.
- On GitHub, camo can reject base64 fonts via CSP in some configurations; the
  layout then falls back to system monospace. Keep generous margins and avoid
  pixel-perfect alignment on glyph widths (the text-width estimator uses
  `0.6 × size`, which matches JetBrains Mono but roughly matches most system
  monos).
- Subset size is dominated by the base64 overhead + fixed hints; a 40-char
  subset is a few KB.

## Structure of a generated card

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="W" height="H" viewBox="0 0 W H" role="img" aria-label="…">
  <style>@font-face{…} text{…} .pop,…{…} @keyframes … @media (prefers-reduced-motion:reduce){…} …card css…</style>
  <rect x="0.5" y="0.5" width="W-1" height="H-1" rx="18" fill="bg" stroke="border" stroke-width="1"/>
  …body…
</svg>
```

- Root carries explicit `width`/`height` (not only viewBox) so `<img width="49%">`
  has an intrinsic ratio.
- The background rect is the only full-card fill; everything else is drawn on
  top with absolute coordinates (no nested coordinate systems except icon
  `transform="translate(x y) scale(s)"`).
- Elements with per-instance delays carry `style="animation-delay:Xms"` (or a
  comma list for multiple animations on the same element, e.g. the header name
  runs `pop` and `glint`).
- No `id`s — nothing references them; keeps the file smaller and avoids
  collisions.

## `<picture>` theming

GitHub renders README markdown; `prefers-color-scheme` in `<source media>`
works in modern browsers and follows the viewer's OS/browser preference (not
the GitHub site theme toggle).

```html
<picture>
  <source media="(prefers-color-scheme: light)" srcset="profile/cards/card-light.svg">
  <img src="profile/cards/card-dark.svg" alt="…" width="49%">
</picture>
```

- **Dark is the default `<img>`** (the deliberate choice for this system); light
  is the matched source.
- `width` is the HTML attribute (`100%`, `49%`, `23%`), not a pixel width.
- Use **relative** paths (`profile/cards/…`) so the same README works in the
  repo and on the profile page.

## Validation built into `render.mjs`

For every generated SVG:

```js
const image = sharp(Buffer.from(svg));
const meta = await image.metadata();          // throws if the SVG doesn't parse
if (meta.width !== spec.w || meta.height !== spec.h)
  throw new Error("… is WxH, expected WxH");
```

- `PREVIEW_PNG=<dir>` also writes `<name>-<theme>.png` via `image.png().toFile()`
  for the visual review step.
- So `npm run render` failing means a card is malformed or its size drifted —
  never ignore it.

## Size budget

Reference stack: 17 cards × 2 themes = 34 files, ~907 KB total; header 194 KB
per theme (2000 cell rects), streak 50 KB, most others 10–30 KB. Roughly 450 KB
per README view (one theme of each card). Keep new cards under ~100 KB; avoid
one `<rect>` per pixel unless it is the portrait (it is).

## Things that bite

- **Missing `transform-box: fill-box`** → `scale` on a `<g>` scales around the
  SVG origin (0,0), sliding the group off the card. It is set globally in
  `baseCss()`.
- **`opacity:0` in base CSS** → with reduced motion the card would be blank.
  Only keyframes set 0.
- **Forgetting to add a class to the reduced-motion selector list** → it keeps
  animating under reduced motion. Add every new animated class there.
- **Using `fill` on name squares** (header) → the glint keyframe animates the
  group's `fill`; an explicit `fill` on children wins and the sweep stops.
- **`&`, `<`, `>` in text** → always through `txt()`/`esc()`.
- **Emoji or non-ASCII in card text** → the subset font may lack the glyph and
  the cell math assumes monospace width; keep card text ASCII where possible.
