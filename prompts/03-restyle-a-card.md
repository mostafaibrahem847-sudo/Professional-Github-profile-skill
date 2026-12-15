# Prompt 03 — restyle or redesign an existing card

Use when the user says "I don't like the stats card", "make the about card
different", "change how the streak looks", etc.

---

Redesign one card of the Professional GitHub profile skill following the
`professional-github-profile-skill` skill (read `SKILL.md`,
`references/card-specs.md`, `references/design-tokens.md`,
`references/motion-system.md`).

**Card**: {{card name, e.g. stats / languages / streak / about / header / footer / project / link}}
**What the user wants**: {{the requested look or behaviour, verbatim if possible}}
**What must not change**: {{e.g. dimensions, data shown, palette, loop duration}}
**Themes affected**: {{both | light only | dark only}}

Procedure:

1. Read the current builder in `profile/render.mjs` and its spec in
   `references/card-specs.md`. Note its `w`, `h`, `D`, layout constants, and
   animated classes.
2. Decide whether the request is a **restyle** (same data, same size, new
   layout/motion) or a **behaviour change** (different data or dimensions). If
   dimensions change, tell the user what it does to the README row (paired 49%
   cards share a row; validate legibility at 496 px).
3. Implement inside the same builder. Keep: all colours from `theme.*`, all
   text via `txt()` (subset font auto-covers it), squares via `sq()` (rounded
   rects), geometry exact integers/decimals, resting state = finished card.
4. Motion: if you change keyframes or add a class, follow
   `references/motion-system.md` (eased segments, reduced-motion selector list,
   transform-box rule, total stagger under ~2 s, hold window ≥ 75%).
5. **Render and look.** `PREVIEW_PNG=<dir> npm run render`, then open
   `{{card}}-light.png` and `{{card}}-dark.png`. Iterate at least once if the
   first pass is not clearly better than the old card. Do not report a visual
   change you have not seen.
6. Verify motion in Chromium (duration, hold opacity, reduced motion, easing
   list), and re-check README alt text if the card's `label` changed.
7. Report what changed, before/after PNG paths, any trade-offs (file size,
   smaller text, dropped detail), and the preview link.

Guardrails:

- Do not remove honest information the user did not ask to remove (e.g. don't
  drop the `Sample data` badge, the streak dates, or the language percentages).
- Do not introduce a dependency or a new font for one card.
- Do not change other cards to match a one-card request; keep the diff scoped.
- If the request conflicts with a system rule (e.g. "make it clickable"), say
  so and offer the compliant alternative (wrap the card in `<a href>`).
