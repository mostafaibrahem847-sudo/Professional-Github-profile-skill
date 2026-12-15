# Troubleshooting — failures actually hit while building this

Every item here happened on the reference build. Each entry: symptom → cause →
fix.

## Push / GitHub

### `403 Permission to <user>/<repo>.git denied to <user>`

- **Cause**: the stored credential is a **fine-grained PAT without Contents:
  write** on this repo. `gh auth status` still says "Logged in", and the repo
  API reports `permissions: push/admin` (that's the *user's* permission, not the
  token's). A write probe gives the definitive answer:
  `gh api repos/<u>/<r>/git/refs -f ref=refs/heads/probe -f sha=<40-char sha>`
  → `Resource not accessible by personal access token` (HTTP 403).
- **Fix**: token settings → Repository access includes the repo → Repository
  permissions → **Contents: Read and write**. (Contents write is all fetch +
  render + push needs besides Workflows.)
- **Verify**: `git push origin main` before retrying commit gymnastics.

### `refusing to allow a Personal Access Token to create or update workflow … without workflow scope`

- **Cause**: the commit adds or edits a file under `.github/workflows/` and the
  fine-grained token lacks **Workflows: Read and write**.
- **Fix (fast, keeps the README live)**: take the workflow file out of the
  commit, push the rest, then add the workflow back in a follow-up:
  ```powershell
  Move-Item .github\workflows\profile-cards.yml $tmp\profile-cards.yml
  git rm --cached -q .github/workflows/profile-cards.yml
  git commit --amend --no-edit
  git push origin main
  Move-Item $tmp\profile-cards.yml .github\workflows\profile-cards.yml   # untracked, ready
  ```
  Then either grant **Workflows: Read and write** and commit it, or paste it
  through the GitHub web UI (Add file → Create new file). No new commit exists
  until the permission is fixed; the local file already matches the intended CI.
- **Note**: amending changes the commit hash; fine before the first successful
  push, avoid after.

### The push succeeded but the Action never ran

- No `.github/workflows/profile-cards.yml` in the repo (see above), or Actions
  disabled on the repo. The README is live regardless; the Action only refreshes
  numbers.

### CRLF warnings on every file

- Windows checkout with `core.autocrlf=true` prints `LF will be replaced by
  CRLF` for every added file. Harmless. If diffs get noisy in CI, add a
  `.gitattributes` with `* text=auto eol=lf` (not required for the workflow to
  work: `git diff --cached --quiet` still works, but the first CI commit may
  normalize line endings once).

## Rendering

### `Identifier 'cols' has already been declared` (or similar)

- `headerCard` already has a `cols` for the name. Use distinct names (`pcols`,
  `prows`) for portrait grid dimensions. Run `node profile/render.mjs` after
  edits — the syntax error surfaces immediately.

### Header portrait turns into vertical stripes

- A run-length merge was applied to the portrait cells. Revert to one `<rect>`
  per cell. The square grid is the design; the extra ~120 KB is the cost.

### Portrait shows a floating head / fragments

- A matte is still active, or an extreme threshold was added. The reference
  photo's black sweater and black wall share a tone (median 7 vs 8); only the
  full frame works. See `portrait-grid.md`.
- If using a new photo with a **plain** backdrop, the full-frame method still
  works — do not reintroduce a matte "just for this one".

### Light-mode portrait is too dark / too pink

- Test ramps at real size (`portrait-grid.md` recipe). Current light ramp
  `round((1-norm)*6)` keeps the wall at index 0. Dark theme should use
  `round(norm^0.85*6)` (full 0..6), not `1 + …*5`, or the wall turns dark red.
- Do not "fix" it by lowering the darkest index to a lighter shade without
  re-checking contrast of the sweater and the plate boundary.

### Light-mode header too heavy overall

- It is an honest duotone of a dark photo; the lever is the light ramp or the
  plate, not cropping. If the user insists, try the plate fill `theme.panel`
  vs a darker tint, but a matte will not recover the silhouette.

### Three stack tiles show the same generic box

- simple-icons has no mark for those names and they hit the fallback. Add
  `LINE_ICONS` entries (`mail`, `reactnative`, `codex` exist). Generic fallback
  remains the last resort only.

### `Sample data` badge still showing after a real fetch

- `profile/data/github.json` missing/unreadable/`calendar.weeks` empty, or
  render ran before fetch. Check the console line: `No usable profile/data/…`
  vs `Wrote README.md and preview.html` with no `(sample data)` suffix.
- `npm run build` = fetch then render. `npm run render` alone does not fetch.

### A card shows wrong/zero values after adding a project

- `loadData` overrides `project.language` with `repos[].language` when non-null.
  A markdown-only repo returns `null` so the config value (`Markdown`) stays.
  Check `data.repos` in `profile/data/github.json`.

### 5th project sits centered alone

- Odd project count → last row has one 49% card, `<p align="center">` centers
  it. Add a 6th project for clean pairs, or accept; do not change the width to
  100% (the SVG is 630 px and would upscale blurry).

## Motion

### Card is blank with reduced motion

- An element has `opacity:0` in base CSS or inline `opacity="0"` on something
  that isn't purely decorative. Base state must be the finished card. `.noise`
  is the only inline-`opacity:0` element and it is decorative (the name is a
  separate layer).

### A new animation keeps running under reduced motion

- The class is missing from the selector list in `baseCss()`:
  `.pop,.drop,.flip,.fade,.row,.glint,.name,.noise,.sweep,.bar,.note,.line`.
  Add it there.

### Elements jump to the corner instead of scaling in place

- Missing `transform-box:fill-box; transform-origin:center` on that class (set
  globally on `.pop,.drop,.flip,.fade,.row,.name`). Add a new transforming
  class to that rule.

### Name glint does nothing

- Letter squares have an explicit `fill`; they must be created with `sq(..., null, ...)`
  so the group's `fill` animates.

### Animation appears linear / robotic

- A keyframe segment is missing its `animation-timing-function`. Every moving
  segment needs a curve: entrances `cubic-bezier(.16,1,.3,1)`, pop landing
  `cubic-bezier(.175,.885,.32,1.275)`, exits `cubic-bezier(.4,0,1,1)`, text
  fades `cubic-bezier(.2,0,0,1)`. Verify with
  `document.getAnimations()[0].effect.getKeyframes().map(f => f.easing)`.

### Element never shows up in the hold window

- Its delay + animation build time is longer than `D × 88%`. Keep total stagger
  under ~2.4 s for 10–14 s loops.

### Two animations on one element fight over delays

- `animation-delay` accepts a comma list aligned with `animation-name` order:
  `.name{animation:pop Ds linear infinite,glint Ds linear infinite}` +
  `style="animation-delay:700ms,2500ms"`. `delays([a, b])` emits that form.

## README / preview

### Preview shows light first

- `previewPage` was edited or the file wasn't regenerated. Expected order:
  `panel('dark','Dark')` then `panel('light','Light')`. `render.mjs` writes
  `preview.html` on every run.

### GitHub shows the wrong theme for a viewer

- `prefers-color-scheme` follows the viewer's OS/browser preference, not
  GitHub's theme toggle. Dark is the default `<img>`; light is matched by
  `<source media="(prefers-color-scheme: light)">`. This is expected.

### `alt` missing or README count mismatch

- Every picture gets its `label` from the card map. `readmeBody(cfg, labels)`
  looks up by name — a new card not in `builders` gives `undefined`.
  Check: `grep -c '<picture>' README.md` equals the number of cards and equals
  the count of `alt="`.

### Broken image on GitHub but fine locally

- Path must be relative (`profile/cards/…`), committed, and the file must be
  valid SVG (sharp check passed). Case sensitivity matters on GitHub (Linux):
  `Header-light.svg` ≠ `header-light.svg`. Card names are lowercased by builder
  (`link-${key}` keeps the key's case as written in config — keep keys
  lowercase).

### Header card huge (~194 KB)

- Expected at 40×50 per theme; ~907 KB total for both themes. If the reviewer
  balks, reduce grid columns (readability suffers) — do not merge cells.

## Token / credential notes

- `gh auth token` gives the gh CLI token; it worked for read (`gh api user`,
  repo fetch) and for GraphQL fetching. Write depends on the token's
  fine-grained permissions.
- Git Credential Manager (`credential.helper=manager`) may hold a different
  credential than gh. Trying `-c credential.helper="!gh auth git-credential"`
  or a token-embedded URL tells you if the gh token itself is the one denied.
- Never print the token; redact it from command output (`-replace … "***"`).
