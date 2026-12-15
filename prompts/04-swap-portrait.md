# Prompt 04 — swap the header portrait

Use when the user supplies a new photo or asks to change the crop/framing of
the existing one.

---

Replace the portrait used by the header card of the Professional GitHub profile skill,
following the `professional-github-profile-skill` skill (read `SKILL.md`,
`references/portrait-grid.md`, `references/design-tokens.md`).

**New photo**: {{path or attached file}}
**Framing**: {{whole frame (default) | specific crop or "let me choose"}}
**User's complaint/preference, if any**: {{e.g. "complete the frame" / "closer on the face" / "i don't like the old one"}}

Procedure:

1. **Look at the photo first.** Read it (or render a small preview) and note:
   aspect ratio, backdrop (plain, split, busy), subject vs backdrop tones.
2. **Default is the whole frame, no matte.** Prepare the asset:
   `sharp(src).resize(720).jpeg({ quality: 86, mozjpeg: true })` →
   `profile/assets/photo.jpg`. Keep the user's original next to it, untracked;
   don't delete it without asking.
   - Only if the user explicitly asks for a tighter frame: `sharp.extract(...)`
     at the desired aspect before resizing. Confirm the chosen box by rendering
     it, not by arithmetic.
   - Never matte the background out. If the back is dark-on-dark, any mask will
     leave a floating head; the plate behind the full frame is the answer. If a
     future photo has a busy background, still full frame on the plate.
3. **Check the grid fit.** `rows = round(40 × h / w)`; for H = 420 the portrait
   block is `rows × 7.8` tall starting at `py = 15`, so `rows ≤ 51` (4:5 → 50 is
   the max that fits with the plate). A taller aspect needs a decision: scale
   `cell` down or pad the frame — tell the user which.
4. **Test the ramps at real size** if the photo is not the reference one:
   render 2–4 light candidates and 2 dark candidates on the real grid, on the
   card and plate colours, and pick by looking. Current defaults: light
   `round((1-norm)*6)`, dark `round(norm^0.85*6)`, 7-tone `theme.portrait`.
5. **Render**: `PREVIEW_PNG=<dir> npm run render`; open `header-light.png` and
   `header-dark.png` (and the full preview page). Check: face reads in both,
   plate contains the grid, name block not crowded (name still starts at 440).
6. Verify the header still validates (1280×420), the pop-by-column cascade
   still runs (40 `.pop` groups), and reduced motion shows the finished grid.
7. Report: what the new framing is, the JPEG size, the header SVG size, preview
   link, and a note if the user should check the crop.

Never edit the user's source photo in place. Never claim a framing looks good
without opening the rendered PNG.
