# Prompt 01 — build the card stack from scratch

Use when there is no card system yet and the user wants their profile README
rebuilt in this style.

---

You are building a GitHub profile README as a stack of animated SVG cards made
of squares, following the `professional-github-profile-skill` skill (read `SKILL.md`
and every file in `references/` before writing code).

**Profile**: {{github_username}}
**Name to display**: {{display_name}}
**Role line**: {{role}}
**Location**: {{location}}
**Photo**: {{path_or_attach}} — if none, say so and use a neutral placeholder,
  never generate a face.
**Palette**: {{keep_reference_palette | hex list or brand name}}
**Links**: {{instagram, github, linkedin, email}}

Do this in order:

1. **Inspect before inventing.** Read the user's existing `README.md` and query
   the public GitHub API for their repos (`/users/<username>/repos?per_page=100`).
   Every project, language and tool you put on a card must be evidenced there.
   If something is not evidenced, leave it out and tell the user.
2. Write `profile/config.json` with this exact schema: `username`, `name`,
   `role`, `location`, `photo`, `about[]` (`{message, date}` newest first, ≤ 5),
   `stack[]` (≤ 16 evidenced tools), `projects[]` (`{name, url, description,
   language, tags}` — all entries rendered), `links` (≤ 4 known keys:
   instagram, github, linkedin, email). No extra fields.
3. Create the pipeline exactly as described in `references/architecture.md`:
   `profile/fetch.mjs`, `profile/render.mjs`, `profile/preview.mjs`,
   `profile/fonts/JetBrainsMono-Regular.ttf`, `package.json` with exact pinned
   versions (sharp, simple-icons, subset-font) and scripts fetch/render/build/
   preview, `.gitignore` (node_modules, profile/data, preview.html, .preview*.log),
   and `.github/workflows/profile-cards.yml`.
4. Build all cards per `references/card-specs.md` with the palette and tokens
   from `references/design-tokens.md`: header (photo grid + 5×7 pixel name),
   about, stack, stats, languages, streak, projects heading + project cards,
   link cards, footer. Each builder runs for both themes; each SVG carries its
   own subset font and keyframes.
5. Motion must follow `references/motion-system.md` exactly: eased entrances,
   eased exits, resting state = finished card, `prefers-reduced-motion:reduce`
   disables every animation, loops 10–14 s.
6. README: `<picture>` per card with dark as the default `<img>`, light as
   `<source media="(prefers-color-scheme: light)">`; 100% / 49% / 23% widths;
   alt text on every image; projects and links wrapped in `<a href>`.
7. Prepare the photo per `references/portrait-grid.md`: whole frame, 720 px
   wide JPEG (~50–150 KB) at `profile/assets/photo.jpg`, grid 40 columns,
   height from aspect, full-frame duotone with the plate. Do not matte.
8. `npm run render` (no token → sample data + `Sample data` badges on
   stats/languages/streak, which is correct for a first look). Fix everything
   the sharp validation complains about.
9. Inspect with `PREVIEW_PNG`: open every card's light and dark PNG. Fix what
   looks wrong; do not guess from code.
10. Verify in Chromium: loop duration, hold opacity, `prefers-reduced-motion`
    (0 animations, opacity 1), `<picture>` resolution under dark and light
    emulation, 0 broken images in `preview.html`.
11. Start `npm run preview` and report: preview link, card count, total size,
    what is sample data, what the user must replace (real email, photo, links),
    and anything you omitted for lack of evidence. **Do not commit or push
    unless the user explicitly asks.**

Never invent numbers or projects. Never crop the user's face out of the frame
without asking. If the photo's background is flat or busy, still render the
full frame — the plate handles it.
