# job-scout

A small repo that tells a Claude agent who Rohith Reghu is and what work truly fits him, so it can watch job boards and report only the openings worth his time.

The agent's instructions are in [CLAUDE.md](CLAUDE.md). Claude Code reads that file automatically when it starts in this folder.

## What's here

| File | What it holds |
|---|---|
| [CLAUDE.md](CLAUDE.md) | What the agent does on each run, the report format, and the rules |
| [profile/about-me.md](profile/about-me.md) | Who Rohith is, how he works, what he wants, and how to write in his voice |
| [profile/resume.md](profile/resume.md) | The facts the agent may use, the numbers, wording rules, and claims never to make |
| [profile/job-search.md](profile/job-search.md) | The search so far: lanes tried, lessons learned, Canadian-experience notes |
| [profile/roworks-co.md](profile/roworks-co.md) | His portfolio site: case studies, works and links |
| [profile/qoud-io.md](profile/qoud-io.md) | His writing site: essays, notes and what they say about him |
| [search/what-fits.md](search/what-fits.md) | Hard filters, target roles, green flags and red flags |
| [search/scoring.md](search/scoring.md) | The 100-point fit score |
| [search/sources.md](search/sources.md) | Where to search, the queries to use, and each site's quirks |
| [tracking/applied.md](tracking/applied.md) | Every job he has applied to or made materials for (don't recommend these again) |
| [tracking/seen.md](tracking/seen.md) | Every posting a run has opened, with its verdict, so later runs skip it |
| [reports/](reports/) | One dated report per run |

## Running it

From this folder, ask Claude to run the job scout, for example: "Run today's job scout." To run it on a schedule, point a scheduled task at this repo with that prompt.

## Keeping it accurate

Update `profile/resume.md` when something real changes: a new role, a new project, a new number. Add to `tracking/applied.md` whenever you apply somewhere. The agent's judgement is only as good as these files.
