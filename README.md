# wellfitness

Scheduled scraper that records how many people are currently inside each
Wellfitness gym club in Poland. The point is to eventually work out the
quietest times to train.

No server, no always-on machine — everything runs on GitHub's runners.

## How it works

| File | Role |
| --- | --- |
| `poll.ps1` | Logs into the Wellfitness PerfectGym client portal, calls the occupancy endpoint, appends results to CSV. |
| `.github/workflows/poll.yml` | Cron job that runs `poll.ps1` on a schedule and commits the result back to the repo. `ubuntu-latest`, `pwsh`. |

## Upstream API

Undocumented — reverse-engineered from the web portal. Base:
`https://wellfitness.perfectgym.pl/ClientPortal2`

**1. `POST /Auth/Login`**

```json
{"RememberMe":false,"Login":"<email>","Password":"<pass>"}
```

Returns a JWT, in the response body and/or a `CpAuthToken` cookie. Tokens
expire after roughly 4 days, which is why the script logs in on every run
rather than storing one.

**2. `POST /Clubs/Clubs/GetMembersInClubs`**

Empty body. Auth via `Authorization: Bearer <jwt>` plus the session cookie.
Returns all ~105 clubs nationwide:

```json
{"UsersInClubList":[{"ClubName":…,"ClubAddress":…,"UsersLimit":null,"UsersCountCurrentlyInClub":12}]}
```

Both endpoints also require `CP-LANG: pl`, `CP-MODE: desktop`, and
`X-Requested-With: XMLHttpRequest`.

**`UsersLimit` is null for every club**, so there is no capacity figure —
only absolute headcounts. Clubs therefore cannot be compared against each
other on raw numbers; each club is only meaningful against its own history.

## Data files

**`clubs.csv`** — registry, one row per club:

```
id,name,address
```

Keyed on **address**, not name. A club can be renamed but doesn't move, so
this keeps a rename from splitting one location's history into two series.
IDs are assigned as `max(existing) + 1` and never recycled, so a closed club
keeps its ID forever and old rows stay valid.

**`samples-YYYY-MM.csv`** — one file per month, append-only:

```
ts,club_id,n
```

`ts` is UTC at minute resolution; `n` is the headcount. Long format is
deliberate: append-only, schema-stable, and new clubs need no special
handling. Roughly 3–4 MB per month.

## Credentials

Two GitHub repo secrets: `GYM_LOGIN` (account email) and `GYM_PASS`. Never in
the source. Repo is private.

## Verifying it's working

- **Actions log prints zero `new club:` lines** on a healthy run. The last
  line should read like `2026-07-31T00:36Z — 105 rows, 105 clubs known`.
- **Gap histogram on `ts` is mostly the polling interval.** Some drift and
  the occasional missing slot is expected (see below); a run of hour-plus
  gaps is not.
- Commits from `bot` should be landing on schedule. If the newest `sample …`
  commit is a day old, start at the Actions tab.

## Gotchas

- **Actions minutes are no longer a constraint — while the repo stays public.**
  The old limit (2,000 Linux min/month, every job billed rounded up to a full
  minute) applied to private repos on the Free plan, and `*/15` polling blew
  through it. Public repos get unmetered Actions minutes, so the cadence is
  free. Make this repo private again and the budget problem comes straight
  back: move the cron to `*/30` (~1,440 min/month) or collection will stop
  partway through each month.
- **Deploying the page is a job inside `poll.yml`, and it has to stay there.**
  The poll job pushes with the default `GITHUB_TOKEN`, and GitHub deliberately
  refuses to start new workflow runs from `GITHUB_TOKEN` pushes. A separate
  `on: push` Pages workflow would therefore never fire — the site would just
  silently stop updating. The `deploy` job runs in the same workflow run via
  `needs: poll`, which needs no trigger at all, and checks out `ref: main` so
  it publishes the commit the poll job just pushed rather than the older sha
  the run started from.
- **Pages source must be set to "GitHub Actions".** Settings → Pages → Build
  and deployment → Source. On "Deploy from a branch" the `deploy-pages` step
  fails outright, and the legacy `pages-build-deployment` job that source uses
  stops appearing in the Actions tab the moment the source is switched away
  from it. If the site goes stale with no failing run anywhere, check this
  setting first — a silent stop with no red X is exactly what it looks like.
- **UTC storage.** Analysis must convert to `Europe/Warsaw`, not a hardcoded
  offset, or the DST change in late October shifts half the dataset by an hour.
- **Cron is best-effort.** Scheduled runs get delayed or dropped under load.
  At 30-minute polling expect ~40–46 samples/day rather than a clean 48.
  Gaps are normal.
- **Address changes are the one thing that breaks ID stability.** If a club's
  address string changes (relocation, typo fix), the script sees an unknown
  address and files it as a new club, splitting that location's history. The
  tell is a `new club:` line in the Actions log naming a club that has been in
  the data for months. Fix by hand in `clubs.csv`: delete the new row, correct
  the address on the old one.
- **Scheduled workflows are disabled after 60 days of repo inactivity.** The
  bot's own commits normally prevent this, but if collection goes quiet, check
  the Actions tab first.
- **`git add -A` in the workflow is load-bearing.** A `samples-*.csv` glob
  misses `clubs.csv` and deletions, which silently breaks ID persistence.

## Analysis

Lives in `index.html` — a static, dependency-free dashboard ("Wellfitness
Pulse") that reads `clubs.csv` and the `samples-*.csv` files directly in the
browser and recomputes everything on each load, so every bot commit enriches
it with zero extra work. It shows:

- a Leaflet map of all clubs (Esri Dark Gray Canvas basemap — keyless; CARTO's
  `dark_all` started serving "API KEY REQUIRED" tiles, and the page now falls back
  to darkened OSM tiles automatically if Esri ever fails), markers sized by current
  headcount — coordinates come from `clubs-geo.json`, which is hand-placed
  and approximate; edit it to refine positions;
- a searchable, sortable list of all 105 clubs;
- national weekday × hour rhythm plus by-hour and by-day profiles, with each
  club scaled to its own typical peak (90th percentile) since there is no
  capacity figure to normalise against;
- "right now" busiest/quietest leaderboards from the latest sample.

### Club detail — the part that answers the actual question

The club panel sits at the top of the page and is where the real analysis
lives. Two rules apply to every "typical" figure in it:

- **Recent data only, by default.** A **"Based on"** selector (last 4 weeks /
  **6 weeks** (default) / 3 months / all data) picks the slice of history.
  Crowds drift with the season — Wołoska's weekday evenings went from a
  median of ~134 in August to ~174 in November — so pooling the summer in
  understates today's crowds. Persists in `localStorage` (`wf.range`).
- **Public holidays are left out** (Polish statutory holidays incl. Easter-based
  ones, plus 24–31 Dec). They behave nothing like the weekday they land on:
  11 Nov 2026 ran at about half a normal Wednesday. The day-by-day chart and
  table still show them, labelled.

What it shows:

- **Right now vs typical** — the live headcount against the median for this
  weekday and *half-hour* (falling back to the weekday × hour cell, then the
  all-week hour, when data is thin), plus a crowd level — quiet / moderate /
  busy / packed — relative to the club's own busiest typical half-hour.
- **Today vs a typical <weekday>** — today's line over the middle-50% band of
  that weekday, with a rough outlook for the rest of the day: the typical curve
  scaled by how far today has run above/below normal over the last 3 hours,
  fading back to typical over ~4 h.
- **Plan your session** — "I can train between X and Y for N min", with presets
  (Early, Daytime, After work, Late, Any time). Every 30-min start that fits the
  whole workout inside the window is scored by the *average* typical crowd
  across the session (slot medians lightly smoothed ¼–½–¼), giving the best
  start per weekday, a ranked "best starts this week" list, the slot to avoid,
  and the **next quiet session** (the first start from now in the quietest
  quarter of all allowed starts). Window and length persist in `localStorage`.
  Without a window, a 24/7 club always answers "06:00", so set your real hours.
- **Stat strip** — best session, busiest half-hour, typical (median), busy end
  (p90), peak seen, **trend** (06–23 h level, last 4 weeks vs the 4 before),
  predictability and weekend delta; chips add the change since the first 4
  weeks of collection and a heads-up for any public holiday in the next 10 days,
  with how past holidays compared at this club.
- **Charts** — weekday × hour median heatmap; last 48 hours; a pooled "typical
  day" line with the middle-50% band; seven weekday curves on a shared scale;
  daily peak vs median over the whole collection period; and an occupancy
  histogram. Every chart has a hover tooltip, and the hour and day-by-day
  charts have "show numbers" table views.

**"My club"** — the ★ button pins a club to `localStorage`; the page opens
straight to it on load. `DEFAULT_HOME_CLUB` in `index.html` is the fallback
for a fresh browser (currently 93, Warszawa Wołoska).

All times are converted to `Europe/Warsaw` via `Intl` (DST-safe). While the
dataset is younger than ~1 week the page scales colours against the national
field instead of each club's own (meaningless) peak, and shows a
"warming up — day N of ~21" banner. Only the newest 6 monthly sample files
are fetched per load to keep payloads bounded. Per-club aggregates are
computed once per club and cached, and the cache is cleared whenever fresh
samples load.

Leaflet is vendored in `vendor/leaflet/` so the only runtime network
dependency is the map tiles.

**Serving it locally:** the page fetches sibling CSV files, so it needs HTTP —
`python3 -m http.server` in the repo root, then open `localhost:8000`. Opening
`index.html` straight off disk won't work.

**Deployment:** the `deploy` job in `.github/workflows/poll.yml` publishes to
GitHub Pages on every poll, so the live site tracks the data within one poll
interval. It stages only what the site needs — `index.html`, `clubs.csv`,
`clubs-geo.json`, the `samples-*.csv` files and `vendor/` — into `_site`
rather than uploading the repo root, which keeps `.git` out of the artifact
and the payload at roughly 20 MB. Requires Pages source = "GitHub Actions"
(see Gotchas).

**Payload ceiling:** the browser downloads and parses those CSVs on every
load, so page weight grows with the dataset. `MAX_MONTH_FILES = 6` in
`index.html` caps it at the newest six monthly files — about 36 MB and ~7 s to
interactive at the current ~6 MB/month. If that becomes too slow, the fix is
to precompute aggregates at collection time rather than to raise the cap.

Needs roughly 3 weeks of data before the patterns mean anything, and August
is atypical — don't read much into the first month.
