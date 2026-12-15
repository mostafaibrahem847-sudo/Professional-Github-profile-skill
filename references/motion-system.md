# Motion system

The motion is a **build → hold → clear → build** loop. The resting state (what
you see with animations off) is the finished card. The loop is authored as a
single CSS animation per element, running `D` seconds, `infinite`.

## Personality

Playful but restrained: small squares pop into a grid, they land with a slight
overshoot, they never bounce twice, they leave faster than they arrived. There
is no continuous idle wobble — the card is still and readable most of the time.

## Keyframes (exact)

From `KEYFRAMES` in `render.mjs`. Entrances use a decelerating curve; the pop's
landing overshoots on a spring-like curve; exits accelerate away.

```css
@keyframes pop{
  0%   {opacity:0; transform:scale(.2);  animation-timing-function:cubic-bezier(.16,1,.3,1)}
  7%   {opacity:1; transform:scale(1.12);animation-timing-function:cubic-bezier(.175,.885,.32,1.275)}
  13%  {opacity:1; transform:scale(1)}
  88%  {opacity:1; transform:scale(1);   animation-timing-function:cubic-bezier(.4,0,1,1)}
  94%  {opacity:0; transform:scale(.62)}
  100% {opacity:0; transform:scale(.2)}
}
@keyframes drop{
  0%   {opacity:0; transform:translateY(-26px); animation-timing-function:cubic-bezier(.16,1,.3,1)}
  8%   {opacity:1; transform:translateY(0)}
  88%  {opacity:1; transform:translateY(0);     animation-timing-function:cubic-bezier(.4,0,1,1)}
  95%,100% {opacity:0; transform:translateY(-26px)}
}
@keyframes flip{
  0%   {opacity:0; transform:scaleX(.04); animation-timing-function:cubic-bezier(.16,1,.3,1)}
  7%   {opacity:1; transform:scaleX(1)}
  88%  {opacity:1; transform:scaleX(1);   animation-timing-function:cubic-bezier(.4,0,1,1)}
  95%,100% {opacity:0; transform:scaleX(.04)}
}
@keyframes fade{
  0%   {opacity:0; animation-timing-function:cubic-bezier(.2,0,0,1)}
  8%   {opacity:1}
  88%  {opacity:1;  animation-timing-function:cubic-bezier(.4,0,1,1)}
  94%,100% {opacity:0}
}
@keyframes row{
  0%   {opacity:0; transform:translateY(14px); animation-timing-function:cubic-bezier(.16,1,.3,1)}
  8%   {opacity:1; transform:translateY(0)}
  88%  {opacity:1; transform:translateY(0);     animation-timing-function:cubic-bezier(.4,0,1,1)}
  95%,100% {opacity:0; transform:translateY(14px)}
}
```

Card-local keyframes (same easing discipline):

```css
/* about: branch line draws down */
@keyframes draw{0%{stroke-dashoffset:LEN;animation-timing-function:cubic-bezier(.16,1,.3,1)}14%{stroke-dashoffset:0}88%{stroke-dashoffset:0;animation-timing-function:cubic-bezier(.4,0,1,1)}94%,100%{stroke-dashoffset:LEN}}

/* streak: longest-streak day glow */
@keyframes glow{0%,20%{stroke:transparent;stroke-width:0;animation-timing-function:cubic-bezier(.2,0,0,1)}27%{stroke:SHADES4;stroke-width:2.4}35%,100%{stroke:transparent;stroke-width:0}}

/* links/header are pure pop; footer adds: */
@keyframes bar{0%{fill:SHADES0}22%{fill:SHADES4}88%{fill:SHADES4}94%,100%{fill:SHADES0}}
@keyframes note{0%,30%{opacity:0;animation-timing-function:cubic-bezier(.16,1,.3,1)}36%{opacity:1}88%{opacity:1;animation-timing-function:cubic-bezier(.4,0,1,1)}94%,100%{opacity:0}}

/* header: name glint */
@keyframes glint{0%,24%{fill:SHADES4}29%{fill:GLINT}34%,100%{fill:SHADES4}}
/* header: contribution noise behind the name */
@keyframes noise{0%{opacity:0}4%{opacity:.95}24%{opacity:.95}32%,100%{opacity:0}}
```

## Easing vocabulary

| Where | Curve | Name |
|---|---|---|
| Entrances (`pop` grow, `drop`/`row` settle, `flip` open, `draw` line) | `cubic-bezier(.16,1,.3,1)` | ease-out-expo-ish — starts fast, lands softly |
| `pop` landing after 7% | `cubic-bezier(.175,.885,.32,1.275)` | ease-out-back — overshoot to 1.12 then settle |
| Text opacity fade in | `cubic-bezier(.2,0,0,1)` | gentle ease-out |
| Exits (all clears) | `cubic-bezier(.4,0,1,1)` | ease-in — accelerates away |

Rules:

- **No `linear` on spatial movement.** The animation shorthand says `linear`
  because the per-keyframe `animation-timing-function` overrides it for each
  segment; every moving segment carries its own curve. Segments whose value
  doesn't change (hold frames, `88%` to `88%`) stay linear harmlessly.
- **Entrance is longer than exit**: build ~7–14% of the loop, clear ~6–7%.
- **Stagger** is the second layer: within a card, cells arrive 12–70 ms apart.
- **Hold** from ~13% to 88% of `D`: everything at full opacity, nothing moving.
- **Three motion layers** in the rich cards: (1) the structural build (cells pop
  / towers drop), (2) the per-element cascade delay, (3) a single attention beat
  (name glint, streak glow, footer note).
- `transform-box:fill-box; transform-origin:center` is set globally on
  `.pop,.drop,.flip,.fade,.row,.name` so `scale`/`scaleX`/`translateY` act
  around each shape's own box (required for `<g>` groups and `<rect>`s).

## Loop durations & timing

| Card | `D` | Build ends | Clear starts | Clear ends | Notes |
|---|---|---|---|---|---|
| header | 12 | ~7.8 s (name pop 700 ms + 41 cols × 26 ms = 1.77 s; glint at 2500–4080 ms; noise ends 3840 ms) | 10.56 s (88%) | 11.28 s (94%) | role fades 1500 ms, location 1650 ms |
| about | 11 | ~2.3 s (rows at 320 + i×140, row anim 0.88 s) | 9.68 s | 10.34 s | draw line 0→14% |
| stack | 12 | 120 + 15×70 = 1170 ms start, +0.96 s | 10.56 s | 11.4 s | tile flip 120 + i×70 ms |
| stats | 11 | 200 + 4×80 + 9×45 + 0.88 s ≈ 1.8 s | 9.68 s | 10.34 s | drop 200 + i×80 + b×45 |
| languages | 11 | 260 + 99×12 + 0.71 s ≈ 2.2 s | 9.68 s | 10.34 s | pop 260 + cell×12 |
| streak | 14 | ~3.4 s (grp pop w×18 → 53×18 = 954 ms; glint 1800 + idx×40; stats 900 + 2×180 + 120) | 12.32 s | 13.16 s | longest loop — the streak highlight needs time |
| projects heading | 10 | 200 ms | 8.8 s | 9.4 s | `fade` |
| project-N | 10 | ~0.38 s + 0.8 s | 8.8 s | 9.4 s | tags at 380/440/500 ms |
| link-* | 10 | `pop` no delay | 8.8 s | 9.4 s | |
| footer | 12 | bar 200 + 45×18 = 1010 ms + 1 s; note at 36% = 4.32 s | 10.56 s | 11.4 s | note appears after the bar fills |

Result: the finished card is on screen from ~13% to 88% of the loop — roughly
75% of the time, plus the hold before the clear. Measured on `stats-light.svg`:
at 5 s opacity 1, at 10.99 s opacity 0.108, at 12.94 s back to 1 for an 11 s
loop. Per-`<img>` clocks are independent: a full-page screenshot catches
different cards in different phases — that is expected, not a bug.

## Stagger budget (as implemented)

| Context | Step | Max start |
|---|---|---|
| header portrait columns | 20 ms | 780 ms (40 cols) |
| header name columns | 26 ms (pop), +2500 ms (glint) | 700..1770 ms |
| header noise columns | 14 ms | 546 ms |
| streak weeks | 18 ms | ~954 ms (53 wks) |
| streak glow days | 40 ms | 1800..~2900 ms |
| streak stat groups | 180 ms | 900/1080/1260 ms |
| languages cells | 12 ms | 1448 ms |
| stack tiles | 70 ms | 120..960 ms |
| stats columns / blocks | 80 ms / 45 ms | 200..~1100 ms |
| about rows | 140 ms | 320..740 ms |
| project desc lines / tags | 60 ms / 60 ms | 140..500 ms |
| footer squares | 18 ms | 200..1010 ms |

Total cascade per card is kept under ~2 s because the loop is 10–14 s; the
readable window is 75–88% of each loop.

## Reduced motion

In `baseCss()`:

```css
@media (prefers-reduced-motion:reduce){
  .pop,.drop,.flip,.fade,.row,.glint,.name,.noise,.sweep,.bar,.note,.line{animation:none!important}
}
```

- Every element's base CSS is its **finished** look: no `opacity:0` in base
  rules — only keyframes set 0. Opacity 0 is applied only where the animation
  then drives it (e.g. `.noise` gets inline `opacity="0"` because it is purely
  decorative; the name underneath is fully visible without it).
- With the media query on: `document.getAnimations().length === 0`, computed
  `animation-name: none`, opacity 1 on `.pop` and `.name`.

## Verifying the loop in Chromium (Playwright)

```js
await page.goto("http://localhost:4173/profile/cards/stack-dark.svg");
const frames = await page.evaluate(() => {
  const a = document.getAnimations()[0];
  return { dur: a.effect.getTiming().duration, easing: a.effect.getKeyframes().map(f => f.easing) };
});
// dur === 12000; easing contains cubic-bezier(.16,1,.3,1) and cubic-bezier(.4,0,1,1), not all linear
await page.emulateMedia({ reducedMotion: "reduce" });
await page.goto("http://localhost:4173/profile/cards/stack-dark.svg");
const rm = await page.evaluate(() => {
  const g = document.querySelector(".flip");
  return { anim: getComputedStyle(g).animationName, opacity: getComputedStyle(g).opacity };
});
// { anim: "none", opacity: "1" }
```

To sample the loop over time: open the SVG, `await page.waitForTimeout(5000)`
then read `getComputedStyle(el).opacity`; at `D*0.99` it should be dropping; at
`D*1.18` back at 1.

## Changing timing

- Change `D` per builder (there is no global constant). Keep the range 10–14 s
  and keep the readable window ≥ 75% of the loop.
- The keyframe percentages are authored for `D` 10–14 s. If you push `D` outside
  that, re-check that the stagger still finishes before 13% (the build end).
- Delays are plain milliseconds (`delays(ms)`); a delay longer than `D × 88%`
  means the element never appears in the hold window.
- If you add an animated element, add its class to the reduced-motion selector
  list and to `baseCss()`'s `transform-box` rule if it transforms.
