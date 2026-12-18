# Support Role Radar

Live site: https://diniverse.github.io/support-role-radar/

A free, self-updating list of school-support and youth jobs around Hull and Leeds: teaching assistant, cover supervisor, SEND & SEMH, exam invigilation, mentoring and pastoral, youth and community, tutoring, arts in education and student roles.

- `index.html`: the page (no build step). Filters for role, area, hours and "no car" reach from Hull or Leeds. Save / Applied / Hidden are stored in your browser.
- `scripts/crawl_jobs.py`: the crawler (Python standard library only).
- `data/jobs.json`, `data/meta.json`, `data/last_run.txt`: output of the latest crawl.
- `.github/workflows/daily.yml`: runs the crawler every morning at 05:47 UTC on GitHub's free runners and commits the results.

## Sources
- GOV.UK Teaching Vacancies open-data API (every state school in England), filtered to Yorkshire and the Humber.
- DWP Find a Job is tried, but it currently refuses GitHub's servers.
- Optional, for supply agencies and other boards: add free developer keys under Settings → Secrets and variables → Actions as `ADZUNA_APP_ID` + `ADZUNA_APP_KEY` (developer.adzuna.com) and/or `REED_API_KEY` (reed.co.uk/developers).

## Turn on the website
Settings → Pages → Source "Deploy from a branch", branch `main`, folder `/ (root)`. The site appears at `https://diniverse.github.io/support-role-radar/`.

Search words, areas and scoring are at the top of `scripts/crawl_jobs.py` (`ROLES`, `AREAS`, `REACH`, `EXCLUDE_TITLE`).
