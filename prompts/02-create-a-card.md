# Prompt 02 — add a new card to the stack

Use when the user wants another card type (e.g. "now playing", "currently
learning", "guestbook", "now page", "timeline").

---

Add a new card to the existing Professional GitHub profile skill following the
`professional-github-profile-skill` skill (read `SKILL.md`,
`references/card-specs.md`, `references/design-tokens.md`,
`references/motion-system.md`, `references/svg-constraints.md`).

**Card idea**: {{what the card should show}}
**Data source**: {{profile/config.json field | GitHub API | static list}}
**Width**: {{full 1280 | half 630}}
**Placement in README**: {{after which row}}

Rules you must follow:

1. **Design within the system.** Every graphic is rounded squares (`sq()`),
   colours come only from `theme.*` tokens, text only from `txt()` with the
   subsetted JetBrains Mono, card corner radius 18 with a 1 px inset border.
   Choose a loop duration in 10–14 s (`animCss(D)`).
2. **Resting state is the finished card.** Base CSS is the final look; only
   keyframes go to opacity 0. Any new animated class goes into the
   `prefers-reduced-motion` selector list in `baseCss()` and into the
   `transform-box: fill-box; transform-origin: center` rule if it transforms.
   Every moving keyframe segment needs a timing function (entrances
   `cubic-bezier(.16,1,.3,1)`, exits `cubic-bezier(.4,0,1,1)`); never leave a
   spatial move linear.
3. **Builder signature**: `function myCard(theme, cfg, data)` returning
   `{ name, w, h, theme, body, css, label }`. Register
   `(theme) => myCard(theme, cfg, data)` in `builders` in `main()` — the main
   loop renders both themes automatically and writes `my-card-light.svg` /
   `my-card-dark.svg`.
4. **Data**:
   - If the card shows numbers from GitHub, read them from `data` (see
     `references/data-contract.md`). If they come from the fetch, extend
     `fetch.mjs`'s query + JSON and add matching values to `sampleData(cfg)`.
   - If the card shows numbers and `data.sample === true`, call
     `sampleBadge(theme, W - pad, headerY)` on the card — never show invented
     numbers unbadged.
   - Content the user writes by hand goes in `profile/config.json`; document
     the new field in the report.
5. **README**: add a row in `readmeBody()` using
   `picture('my-card', alt('my-card'), '100%', scheme)` (or `49%` paired /
   `23%` for link buttons). Wrap in `<a href>` if it links somewhere — nothing
   inside the SVG is clickable. Keep alt descriptive.
6. **Validate**: `npm run render` must pass sharp's dimension check. Dump PNGs
   with `PREVIEW_PNG=<dir>` and open both themes. Check the card at 50% scale
   (it renders at 496 px or 1012 px in the README).
7. **Verify motion in Chromium**: duration, hold opacity 1, reduced-motion
   (0 animations, opacity 1), easing list not linear.
8. **Budget**: keep the new SVG under ~100 KB per theme; avoid one rect per
   pixel unless it is small (≤ 2000 cells like the portrait).
9. Report: files touched, the new card's size, loop duration, total card
   weight delta, preview link. Do not push unless asked.
