# Prompt 06 — verify and ship (pre-push audit)

Use after the cards look right locally and before pushing to GitHub, or when
the user says "push to github" / "verify and push".

---

Audit and ship the Professional GitHub profile skill following the
`professional-github-profile-skill` skill (read `SKILL.md`,
`references/svg-constraints.md`, `references/troubleshooting.md`,
`references/architecture.md`).

**User has said**: {{push now | verify only | push after review}}

### A. Local audit (always)

1. `npm run render` (or `npm run build` with a token) exits 0; the console
   reports the expected SVG count (cards × 2) and whether sample data was used.
2. **README audit** (script it, don't eyeball):
   - `<picture>` count = number of cards;
   - `<img` count = card count; `alt="` count = card count;
   - every card has the **dark default** `<img src="…-dark.svg">` and a
     `<source media="(prefers-color-scheme: light)" …-light.svg>`;
   - widths: 100% full cards, 49% pairs/projects, 23% links;
   - projects and links wrapped in `<a href>`.
3. `preview.html` regenerated; start `node profile/preview.mjs`; open at 1012 px:
   0 broken images, **Dark panel first**, then Light.
4. **Chromium checks**:
   - `colorScheme: dark` → first image resolves to `*-dark.svg`; `light` →
     `*-light.svg` (test a real `<picture>` element, not only the preview
     panels).
   - one sample card: loop duration `D × 1000`, easing list contains the
     cubic-beziers, hold opacity 1.
   - `reducedMotion: "reduce"` → `document.getAnimations().length === 0` and
     opacity 1 on previously animated groups.
5. `git status` — list exactly what is staged/untracked. Confirm the user's
   original uncropped photo is either intentionally untracked or intentionally
   included (ask if unsure). `profile/data/`, `preview.html`, `node_modules` must
   be ignored.
6. Total card weight (`profile/cards/*.svg`) and the biggest file — report them.

### B. Pushing (only when the user said push)

1. `git add` the intended files; commit with a message that says what changed
   (e.g. `Profile README as animated square cards`). Show `git log --oneline -1`.
2. `git push origin main`. On failure:
   - `403 Permission … denied` → token lacks **Contents: Read and write**
     (fine-grained PAT). Report exact error; do not loop retries.
   - `refusing to allow a Personal Access Token to create or update workflow …
     without workflow scope` → remove `.github/workflows/profile-cards.yml` from
     the commit (keep it on disk), amend, push the rest so the README goes live,
     then tell the user to grant **Workflows: Read and write** or paste the file
     via the web UI. See `references/troubleshooting.md`.
3. **Verify on GitHub**, not just locally: open `https://github.com/<username>`
   in Chromium, dark and light schemes; count README images, assert 0 broken,
   the default resolves to the dark card and light resolves to light. The
   profile README repo must be `<username>/<username>`.
4. If real data was fetched with a token, the pushed cards must have no
   `Sample data` badge — check `stats-dark.svg` for the string.
5. Report: pushed commits (hashes), live URL, what was verified on the live
   page, anything left untracked (workflow file, original photo), and what the
   user still needs to replace (email, links, sample badges until first token
   build).

Never force-push. Never delete the user's photo. Never push when the user only
asked for a preview.
