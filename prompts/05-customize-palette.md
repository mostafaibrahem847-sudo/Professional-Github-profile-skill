# Prompt 05 — re-theme the whole system from a new palette

Use when the user wants different colours ("make it blue", "match my brand
palette: …").

---

Re-theme the Professional GitHub profile skill following the
`professional-github-profile-skill` skill (read `SKILL.md`,
`references/design-tokens.md`, `references/portrait-grid.md`,
`references/motion-system.md`).

**New palette / brand**: {{hex list or description, plus light/dark intent}}
**Keep**: {{e.g. structure, type, motion, only colours change}}

What "re-theme" touches in `profile/render.mjs` — and nothing else:

1. `THEMES.light` and `THEMES.dark`:
   - `bg`, `border`, `text`, `muted`, `panel`, `glint`
   - `shades` — **exactly 5** entries, index 0 = empty/lowest, 4 = strongest
     ink/accent (used for names, hashes, towers, dots, streak highlights,
     footer squares, project titles, active pill accents)
   - `portrait` — **exactly 7** entries, 0..6 increasing in "ink" (light:
     palest → darkest; dark: darkest → brightest). The header indexes both ends.
   - `glint` — must stay distinguishable from `shades[4]` (it is the sweep
     colour on the name).
2. Card-local keyframes that interpolate colour are built from tokens
   (`glint`, `shades[0]`, `shades[4]`, `bar`, `glow`) — they follow
   automatically. If any builder still hard-codes a hex, move it to `THEMES`.
3. Nothing else: geometry, type, motion, README widths stay.

Before rendering, check contrast:

- `text` on `bg` and on `panel` (primary text ≥ 7:1 ideally).
- `muted` on `bg` and `panel` (≥ 4.5:1 for labels).
- `shades[4]` on `bg` (titles, hashes, large numbers, dots).
- `shades[0]` vs `bg` — contribution level 0 should be only slightly visible.
- `glint` vs `shades[4]` — the sweep must read.

Then:

4. **Render** with `PREVIEW_PNG=<dir> npm run render` and open at least
   `header-light`, `header-dark`, `stats-light`, `stats-dark`, `languages-light`,
   `streak-dark`, `footer-light`, `project-1-dark`.
5. **Portrait ramps**: the 7-tone ramp is the fragile part. Follow the ramp
   test recipe in `references/portrait-grid.md` (2–4 candidates, real grid, both
   themes, look at the PNG). A palette that works for UI tokens can still fail
   on the face.
6. **Component details to re-check visually**: the `Sample data` badge pill
   (muted on panel), tag pills, stack tile icons (icons use `theme.text`,
   tiles use `panel`), the streak scale legend (`less`/`more` + 5 shades), the
   language legend swatches and `other` (uses `muted`).
7. Verify motion unchanged in Chromium (duration, reduced motion), and the
   README/preview regenerate cleanly.
8. Report: the new hex table for both themes, contrast notes, PNG paths, total
   size, preview link.

Do not add a third theme, a theme toggle, or per-card colour overrides — the
system is two themes from one `THEMES` object.
