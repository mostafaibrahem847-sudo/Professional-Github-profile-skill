# Data contract

Two producers feed the renderer:

- **real**: `profile/fetch.mjs` → `profile/data/github.json` (gitignored)
- **sample**: `sampleData(cfg)` inside `render.mjs`, used when that file is
  missing, unreadable, or lacks `calendar.weeks`.

The card builders receive a single `data` object and never know which one they
got — except through `data.sample`, which drives the `Sample data` badge.

## GraphQL query (fetch.mjs)

```graphql
query ($login: String!, $from: DateTime!, $to: DateTime!) {
  user(login: $login) {
    followers { totalCount }
    repositories(ownerAffiliations: OWNER, isFork: false, first: 100) {
      totalCount
      nodes {
        name
        stargazerCount
        primaryLanguage { name }
        languages(first: 12, orderBy: { field: SIZE, direction: DESC }) {
          edges { size node { name } }
        }
      }
    }
    contributionsCollection(from: $from, to: $to) {
      totalCommitContributions
      totalPullRequestContributions
      totalIssueContributions
      contributionCalendar {
        totalContributions
        weeks { contributionDays { date contributionCount } }
      }
    }
  }
}
```

- Endpoint: `https://api.github.com/graphql`, `POST`, `authorization: bearer <GITHUB_TOKEN>`,
  `user-agent: <username>-profile-cards`.
- Window: `from = now - 365 days`, `to = now` (ISO strings).
- Only `OWNER` affiliations, non-forks, first 100 repos.
- Throws (exit 1) on non-2xx, GraphQL `errors`, or missing `data.user`.
- No token → prints `No GITHUB_TOKEN set — skipping the fetch. Cards will use sample data.` and **exits 0**.
- A read-only token (Contents: read, or a fine-grained PAT without write) is
  enough for fetching and rendering; write is only needed to push.

## Output JSON shape (`profile/data/github.json`)

```json
{
  "fetchedAt": "2026-12-15T...",
  "login": "mostafaibrahem847-sudo",
  "followers": 4,
  "repoCount": 14,
  "stars": 20,
  "commits": 144,
  "pullRequests": 0,
  "issues": 1,
  "totalContributions": 156,
  "languages": [ { "name": "TypeScript", "size": 412000 }, { "name": "CSS", "size": 96000 } ],
  "repos": [ { "name": "motion-skill", "stars": 0, "language": null } ],
  "calendar": { "weeks": [ [ { "date": "2025-12-15", "count": 2 }, … ] ] },
  "streaks": {
    "current": { "days": 1, "start": "2026-12-15", "end": "2026-12-15" },
    "longest": { "days": 4, "start": "2026-10-03", "end": "2026-10-06" }
  }
}
```

- `languages` = sum of each repo's `languages.edges[].size` by language name,
  sorted descending.
- `stars` = sum of `stargazerCount`. `commits`/`pullRequests`/`issues` come from
  `contributionsCollection` (last 12 months).
- `weeks` = array of weeks, each an array of `{date, count}` days (Sunday first
  as GitHub returns it).
- `repos[].language` = `primaryLanguage?.name ?? null` — used by `render.mjs` to
  override `project.language` when non-null.

## Streak rules

```js
// longest: simple scan; a running count of consecutive days with count > 0,
// remembering start/end of the best run.
// current: start from the end; if today (last day) is empty, skip that one day
// (today may simply not be over). Then count consecutive days > 0 backwards.
```

- A single trailing zero does not break the current streak. A zero *before*
  today does.
- Dates are `YYYY-MM-DD` strings; no Date maths in the streak scan.
- `streaks.longest.start`/`.end` drive the per-day glow on the streak card; if
  there is no streak (`start` null) no day glows.
- Edge: `current.days === 0` → `start` is null → card shows `no active streak`.

## Sample data (render.mjs → `sampleData(cfg)`)

Deterministic: `rng('sample:' + cfg.username)` (xorshift, seed mixed from
FNV-1a). Same username → identical sample forever, so CI/local renders don't
churn.

- 371 days ending today (UTC midnight).
- Weekends: 62% chance of 0, else 1–3. Weekdays: 30% chance of 0, else 1–7.
- Plants a **27-day run** starting at `days.length - 47` and a live **6-day
  run** at the end so the streak card has something to show.
- `weeks` rebuilt by splitting on Sundays.
- Fixed totals: `commits: 486, pullRequests: 38, issues: 21, stars: 17,
  repoCount: 10, followers: 4, totalContributions: 612`; six languages
  (TypeScript 412000, CSS 96000, JavaScript 74000, HTML 38000, Python 12000,
  Shell 4000).
- `sample: true`.

Renderers must never invent numbers: when `data.sample` is true, `stats`,
`languages` and `streak` show the `Sample data` badge (`sampleBadge`). No badge
on other cards.

## How `loadData(cfg)` decides

```js
const file = path.join(HERE, 'data', 'github.json');
try {
  await access(file);
  const data = JSON.parse(await readFile(file, 'utf8'));
  if (!data.calendar?.weeks?.length) throw new Error('calendar missing');
  // override project languages from live repo data
  …
  return { ...data, sample: false };
} catch {
  return sampleData(cfg);  // console: "No usable profile/data/github.json — using sample data."
}
```

The "sample data" line is printed on every fallback render and suffices as the
CLI signal (`Wrote README.md and preview.html (sample data)`).

## Stats scaling

Log scale so a 144-commit tower doesn't dwarf a 1-issue one:

```js
blocks(v) = max <= 0 ? 1 : max(1, round(log10(v + 1) / log10(max + 1) * 9))
```

`max` is the largest of the five values. 1..9 blocks, stacked bottom-up.

## Language folding

- `pct = size / total * 100`.
- Legend = top 4 + `other` (sum of the rest, coloured `theme.muted`) only when
  the rest is **> 0.5%**. Otherwise the rest is dropped silently.
- Rationale: 4 non-empty contribution shades exist; a 5th entry in the legend
  needs a distinguishable key. `other` uses `muted`.

## Calendar → streak graph

- `weeks` from GitHub: each week is Sun..Sat. The renderer draws week columns
  at `pitch 16`, row = day index, and labels months when `new Date(date + 'T00:00:00Z').getUTCMonth()`
  changes across the first day of the week.
- `max` day count drives level: `c === 0 ? 0 : min(4, 1 + floor(c / max * 3.999))`.

## Things that are easy to get wrong

- `from`/`to` for `contributionsCollection` are **DateTime** — pass
  `.toISOString()`, not a date-only string.
- `stars` counts stargazers on non-fork owned repos only.
- A repo with markdown-only files returns `primaryLanguage: null` and an empty
  `languages` → the project card keeps the configured `language` (e.g.
  `Markdown`).
- The renderer must not mutate `cfg.projects` in a way that leaks between
  themes — `loadData` mutates `project.language` once, before any builder runs.
- `commit.message` → `hash7` is presentation only (FNV-1a hex); it is not the
  real git hash and the card never claims it is.
