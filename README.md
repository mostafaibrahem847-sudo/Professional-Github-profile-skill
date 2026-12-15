# professional-github-profile-skill

An agent skill for building a GitHub profile README as a stack of animated SVG
cards where **everything is made of squares** — a contribution-graph aesthetic
applied to your portrait, your git history, your stack, your stats, your
languages, your streak, your projects and your links.

Every card is a self-contained SVG: its own subset font, its own CSS keyframes,
its own light and dark variant. No framework, no runtime, no third-party
widgets. One editable JSON file drives all of it.

```
MOSTAFA                         ← 5×7 pixel font, starts as random contribution
▦▦▦▦▦  portrait 40×50 squares   ← your photo, toned into the 7-shade ramp
git log --graph --oneline       ← your recent work as commits
[ 13 stack tiles ] [ stats towers ] [ 10×10 language grid ]
[ full-year contribution heatmap + streak ]
[ projects ] [ links ] [ $ git push origin main → Everything up-to-date ]
```

## What's in this folder

```
professional-github-profile-skill/
├── SKILL.md                 the skill itself — frontmatter + instructions
├── README.md                this file
├── LICENSE                  MIT
├── references/
│   ├── architecture.md      repo layout, config schema, CI, how to add a card
│   ├── design-tokens.md     exact palette, type, geometry, README widths
│   ├── card-specs.md        every card's geometry, delays and behaviour
│   ├── motion-system.md     keyframes, easing, loop timing, reduced motion
│   ├── portrait-grid.md     photo → 40×50 square grid, ramps, failed mattes
│   ├── data-contract.md     GraphQL query, JSON shape, sample data, streaks
│   ├── svg-constraints.md   GitHub <img> sandbox, font subsetting, camo
│   ├── troubleshooting.md   real failures hit while building this, and fixes
│   └── example-config.json  a complete working config to copy
└── prompts/
    ├── 01-build-from-scratch.md
    ├── 02-create-a-card.md
    ├── 03-restyle-a-card.md
    ├── 04-swap-portrait.md
    ├── 05-customize-palette.md
    └── 06-verify-and-ship.md
```

## Quick start

Requirements: Node 20+ (built on Node 24), npm, a GitHub profile repo named
`<username>/<username>`.

```powershell
npm install                      # sharp, simple-icons, subset-font (pinned)
# edit profile/config.json + drop your photo at profile/assets/photo.jpg
$env:GITHUB_TOKEN = "ghp_..."    # optional; without it cards use sample data
npm run build                    # fetch → render 34 SVGs + README.md + preview.html
npm run preview                  # http://localhost:4173/
```

Commit `README.md` and `profile/cards/`. Add the workflow from
`references/architecture.md` so a daily run keeps the numbers fresh.

## Installing the skill

Point any skill-capable agent (opencode, Claude Code, Codex, Cursor, …) at this
folder and have it read `SKILL.md`. If your agent uses a skills directory, copy
the folder into it:

```
<agent-skills-dir>/professional-github-profile-skill/
```

The agent needs `SKILL.md`; the `references/` and `prompts/` folders are read on
demand when a task touches the matching area.

## Design principles

- **One visual system.** Squares everywhere, one pink-red palette, one mono
  font, one 18 px card radius. Nothing else.
- **Motion is a build loop, not a gimmick.** ~1.4 s build, hold to 88% of the
  loop, ~0.6 s clear; the finished card is the resting state, so reduced motion
  shows a complete, static card.
- **Honest data.** No invented numbers: fetched GitHub data, or clearly badged
  deterministic sample data.
- **No cropping away the person.** The header draws the whole frame; a plate
  behind it reads as a framed print.
- **Dark first.** The README's default image is the dark card; light swaps in
  via `prefers-color-scheme: light`.

## Reference implementation

Built and shipped on a real profile:
`https://github.com/mostafaibrahem847-sudo` — 17 cards × 2 themes, ~900 KB total,
~450 KB per README view.

## License

MIT © 2026 mostafaibrahem847-sudo — see [LICENSE](LICENSE). Use it, fork it,
ship it; keep the copyright notice.
