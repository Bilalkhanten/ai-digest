# Architecture

A small, boring-on-purpose system: one Python script per job, plain files as the database, and
GitHub Actions as the scheduler and runtime. Everything is standard-library Python.

## The daily run

```mermaid
flowchart TD
    T1(["Schedule 07:17 UTC"]) --> V
    T2(["Manual run"]) --> V
    V["verify: offline tests"] -->|pass| F
    V -->|fail| A["open or update failure issue"]
    subgraph F["fork job"]
        S1["search GitHub by rotating topic"] --> S2["filter, score, README check"]
        S2 --> S3["fork with FORK_PAT"]
        S3 --> S4["write digest page and INDEX"]
        S4 --> S5["commit and push to main"]
    end
    F -->|fail| A
    F --> N["notify: @mention on the run log issue"]
    F --> P["optional: build site and RSS, publish to Pages"]
    OK(["next successful run"]) -.->|closes| A
```

## Data flow

```mermaid
flowchart LR
    GH[("GitHub API")] --> DAILY["daily_fork.py"]
    DAILY --> STATE[("forked.json and digest pages")]
    STATE --> WEEKLY["weekly_rollup.py"]
    STATE --> SITE["build_site.py"]
    STATE --> DOG["watchdog.py"]
    STATE --> INV["fork_inventory.py"]
    GH --> WEEKLY
    GH --> SITE
    GH --> INV
    WEEKLY --> WP["weekly pages"]
    SITE --> PAGES["Pages: site, stats, RSS, open data"]
    DOG --> ISSUE["alert issue"]
    CHECK["data_check.py"] --> ISSUE
    STATE --> CHECK
    INV --> REPORT["inventory issue"]
```

Git is the database. `forked.json` is the state, `digest/YYYY-MM-DD.md` are the pages, and every
change is a commit, so the history is the audit log and a same-day rerun is a no-op.

## Workflows

| Workflow | When | Job |
|---|---|---|
| CI | every push and PR | tests on Python 3.10 to 3.13, ruff, shellcheck, actionlint, mypy (with `check_untyped_defs`), a 90% coverage floor, and a sole-author check |
| Daily pipeline run | 07:17, 13:43 and 19:29 UTC | tests gate the fork; pick, fork, commit; notify; optional site publish. Extra slots are backups: a run does nothing if today's digest exists |
| Weekly roll-up | Sundays 18:23 UTC | weekly page with topic, language and star-gain stats |
| Data check | daily 03:41 UTC and in CI | validates the data files (`forked.json`, digest pages, index, weekly pages, config) |
| Watchdog | daily 12:07 and 18:47 UTC | starts the daily workflow if today's digest is missing; opens an issue if there is none for 2+ days |
| Copilot CI | pushes and PRs that touch `copilot/` | builds and tests the TypeScript incident copilot on Node 22 and 24, and replays its demo scenario. Separate from the main CI and the daily run, so it can never block the digest |
| Copilot e2e | pushes and PRs that touch `copilot/`, and manual runs | creates a real `kind` cluster, deploys a workload that exceeds its memory limit, and checks that the copilot (bundled CLI and container image) diagnoses the OOM kill with a read-only identity that cannot delete pods or read secrets. Nothing is published |
| Copilot publish | a `copilot-vX.Y.Z` tag; manual run is a dry run | publishes the incident copilot as an npm package and a container image on GitHub Packages, using only the built-in token. Refuses a tag that does not match the package version, and refuses to publish while the package has no license. Publishes the exact tarball it packed, and attests the build provenance of the tarball and the image (verifiable with `gh attestation verify`) |
| CodeQL | pushes and PRs to `main`, Thursdays 04:31 UTC | static analysis (SAST) of the Python scripts and the TypeScript copilot, results in the Security tab |
| Scorecard | pushes to `main`, Tuesdays 05:17 UTC, and branch-protection changes | OpenSSF Scorecard of the repository's supply-chain practices, published and uploaded to the Security tab. Read-only, with no `run` steps |
| Token health | Mondays 06:43 UTC | checks the token's validity, scopes and expiry |
| Fork inventory | 1st of the month | read-only report of forks made by the tool |

## Design decisions

- **Tests gate the fork.** A broken script must never fork or commit. The `verify` job runs the
  offline suite first and the fork job depends on it.
- **Scheduled runs are unreliable, so the system repairs itself.** GitHub can delay or skip
  scheduled workflows (on day one the data check ran about 8 hours 44 minutes late and the daily
  run never fired). The daily workflow therefore has two backup slots, and the watchdog starts it
  if today's digest is still missing. Every run is idempotent, so repeats do nothing.
- **Failures are loud, and heal themselves.** A failed run opens one issue and `@mentions` the
  owner; the next success closes it. The watchdog catches the case where nothing runs at all.
- **Unknown is not a strike.** If a README or release lookup fails (rate limit, network), the
  candidate is kept. Only a genuinely missing README or a stub counts against a repo.
- **Weighted randomness, not a leaderboard.** Picks are random but weighted by stars, growth and
  push recency, with a release bonus and an owner cooldown, so the feed stays varied.
- **Least privilege everywhere.** Workflows start with no permissions; each job asks for the
  minimum. First-party actions are pinned to commit SHAs and kept current by Dependabot. The
  token is a classic PAT with only `public_repo`, and its expiry is monitored.
- **The data is checked, not trusted.** Git is the database, so a bad write would be permanent
  history. A nightly job (and CI) verifies the entries, that each has a matching digest page,
  that the index agrees with them, and that the config is coherent. It checks
  structure, not exact text, so changing a template never makes it fail.
- **One contributor, enforced.** CI fails if a new commit has an author or committer outside
  `.github/allowed-authors.txt`, or a `Co-authored-by` line for anyone else. It is a separate job,
  not part of the daily run's test gate, so a slip can never stop the daily digest.
- **Independent concurrency groups.** Each workflow queues on its own, so one stuck run cannot
  block another.
- **Protect history, not the workflow.** The `main` ruleset blocks force-pushes and deletion but
  does not require pull requests, because the bot commits straight to `main`.
- **Rule-based summaries instead of an LLM.** The "At a glance" section (README excerpt, install
  command, sections, release notes, security advisories) uses only public repo data. GitHub Models
  was retired and free LLM tiers carry data-use and regional terms, so an LLM summary is optional
  and off by default (set `ANTHROPIC_API_KEY` to enable it).
- **Suggest, never act, on other people's repos.** The "Contribution opportunities" section only
  lists open `good first issue` / `help wanted` issues and the CONTRIBUTING link. Nothing is
  commented, claimed or submitted automatically; automated pull requests to projects that did
  not ask for them are spam. A failed lookup just leaves the section out. The site's Contribute page
  (`board.py`) applies the same filters to the 40 newest picks, rebuilt on each publish.
- **No JavaScript required.** The website is static HTML; the filters are an enhancement and the
  page works without them.

## Known limits

- Scheduled workflows can be delayed by hours or skipped by GitHub, and are paused after 60 days
  without repository activity; the backup slots, the watchdog's repair step and the daily commit
  cover this. The watchdog is itself scheduled, so a very bad day can still delay a repair.
- The token expires (90 days by default) and has to be renewed by hand.
- The search API returns at most 100 repos per topic per call, and unauthenticated calls are heavily
  rate-limited, so every job uses a token.
- One fork a day adds up; the monthly inventory exists so old forks can be pruned by hand. The tool
  never deletes anything.

## Runbook

| Symptom | Likely cause | Fix |
|---|---|---|
| Issue "Daily pipeline run failed" | expired or revoked token, GitHub outage, or a failing test | open the linked run; regenerate `FORK_PAT` if it is a 401 |
| Issue "FORK_PAT token needs attention" | token expiring within 14 days, or has extra scopes | regenerate with `public_repo` only and update the secret |
| Issue "Pipeline output is overdue" | the schedule was skipped and the repair did not help, or the run keeps failing | check the Actions tab; run "Daily pipeline run" manually |
| "Publish site" job red, but the report was committed | GitHub occasionally fails to find the Pages artifact it was just given ("Fetching artifact metadata failed"); the job retries once automatically | re-run the failed job, or wait: the next run republishes the whole site. No data is lost |
| No notification | notifications off for the app | Settings > Notifications, enable mentions |
