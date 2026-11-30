---
name: ci-tuneup
description: Make a repository's GitHub Actions CI faster and cheaper. Measures where the time and runner-minutes go from the repo's own run history, checks every workflow against Groundbox's catalog of 32 CI patterns, then makes the safe fixes on a branch and lists the rest with how to do them. Use when someone says CI is slow, GitHub Actions costs too much, they are out of Actions minutes, PRs wait on checks, or asks to speed up, tune or audit their workflows.
---

# ci-tuneup

Make a repository's GitHub Actions faster (wall time: push to the last required check) and cheaper (runner-minutes: the bill). Measure first, change second, and size every change from the repo's own runs.

You make the changes. Not a report of things someone else should do: edits on a branch, each explained, each with its expected saving, ready for a pull request. Changes that need a person's decision are listed with exactly how to make them.

**Needs:** `gh`, signed in (`gh auth status`), and the repository checked out. Nothing is sent anywhere except GitHub's own API through `gh`.

## 1. Measure

Work from numbers, never from the YAML alone. Set `R=owner/name` and `B=` the default branch (`gh repo view --json nameWithOwner,defaultBranchRef`).

Recent runs and their jobs (last 30 days, default branch and pull requests):

```sh
gh run list -R "$R" --limit 200 --json databaseId,workflowName,event,headBranch,status,conclusion,createdAt,updatedAt > /tmp/ci-runs.json
# For the busiest workflows, pick ~10 recent successful runs on $B and ~10 on pull requests, then per run:
gh api "repos/$R/actions/runs/<run_id>/jobs?per_page=100" \
  --jq '.jobs[] | {name, labels, conclusion, created_at, started_at, completed_at, steps: [.steps[] | {name, started_at, completed_at}]}'
```

From those, work out per job:
- **Median and p90 time** (`completed_at - started_at`) and the **step that dominates** it.
- **Runs a week and minutes a week.** Minutes a month = minutes a week x 4.3.
- **Wait for a runner:** `started_at - created_at`. A median over 10 s or a p95 over a minute is worth reporting.
- **Waste:** runs `cancelled` part-way (usually a newer push), runs on draft pull requests, the same commit run by both `push` and `pull_request`.

Which checks gate merging (the ones people wait for):

```sh
gh api "repos/$R/branches/$B/protection/required_status_checks" --jq '.contexts' 2>/dev/null
gh api "repos/$R/rules/branches/$B" --jq '[.[] | select(.type=="required_status_checks") | .parameters.required_status_checks[].context]' 2>/dev/null
```

With no required checks, treat the slowest check on a typical pull request as the gate.

For the slowest step of the top jobs, read the log to see what really happens inside (per-package times, test summaries, cache hits or misses):

```sh
gh api "repos/$R/actions/jobs/<job_id>/logs" | grep -E "Duration|passed|Cache (restored|not found|hit)|took|real" | head -100
```

Write a short "where the time goes" summary before changing anything: the gating path, its slowest job and step, the top minute-spenders, and any runner waits.

## 2. Check every pattern

Read [references/patterns.md](references/patterns.md) and go through **every** pattern against every workflow, the build files they call (package.json, Makefile, Dockerfile, scripts) and the measured runs. For each one that applies, note its evidence: the file and line, and the measured cost. A pattern only applies when the measured runs show it costs something on this repo. A missing log line is not proof.

Risk decides what you do with a hit:
- `safe`: make it.
- `review`: make it when you are sure, and explain it plainly.
- `decide`: never make it. List it with why, the measured cost, and how.

Slow spots no pattern covers still count: read the log, name the cause, and fix or list it the same way.

The catalog:

**Structure**

- `split-serial-job` (wall time, review): Split a job that runs independent work one after another
- `drop-needless-needs` (wall time, review): Remove a needs: that only serializes
- `build-shared-once` (both, review): Build a shared package or image once
- `gate-job-for-required-checks` (wall time, safe): Keep a gate job when splitting required checks

**Tests**

- `shard-by-time` (wall time, review): Shard a long test suite by recorded file times
- `rebalance-shards` (wall time, safe): Rebalance uneven shards
- `test-workers` (wall time, review): Use the cores the runner has for tests
- `fail-fast-on-prs` (runner-minutes, review): Stop a pull request's matrix at the first failure
- `retries-hide-flakes` (both, decide): Blanket retries that hide flaky tests

**Cache**

- `cache-dependencies` (both, safe): Cache the package manager's store
- `cache-key-misses` (both, safe): Fix a cache key that never hits
- `cache-browsers` (both, safe): Cache Playwright or Cypress browsers
- `cache-build-outputs` (both, safe): Cache build outputs between runs
- `cache-save-on-main-only` (runner-minutes, safe): Save caches only from the default branch

**Triggers**

- `cancel-superseded-runs` (runner-minutes, safe): Cancel a pull request's runs when a newer push replaces them
- `skip-draft-prs` (runner-minutes, review): Skip expensive jobs on draft pull requests
- `path-filters` (runner-minutes, review): Skip workflows a change cannot affect
- `affected-only` (both, decide): Run only the affected packages on pull requests
- `duplicate-push-and-pr` (runner-minutes, safe): Stop running the same commit twice
- `schedule-on-forks` (runner-minutes, safe): Keep scheduled workflows off forks
- `job-timeouts` (runner-minutes, safe): Set a timeout on jobs that can hang

**Checkout**

- `shallow-checkout` (both, safe): Check out only the commit when history is not used
- `skip-lfs-and-submodules` (both, review): Fetch LFS files and submodules only where used

**Runners**

- `right-size-runners` (both, safe): Size each runner to what the job uses
- `queue-time` (wall time, decide): Jobs waiting for a runner
- `billing-rounding` (runner-minutes, decide): Many tiny jobs on runners billed by the minute

**Docker**

- `docker-layer-cache` (both, safe): Reuse Docker layers between runs
- `dockerfile-layer-order` (both, review): Copy dependency files before source in the Dockerfile

**Tools**

- `faster-drop-in-tool` (both, decide): A faster drop-in tool for a slow step

**Hygiene**

- `install-twice` (both, safe): Install or build the same thing twice in a job
- `masked-failures` (runner-minutes, decide): A step that cannot fail
- `artifacts-nobody-reads` (runner-minutes, review): Upload only artifacts someone uses

## 3. Change

Make the changes on a new branch (`git switch -c ci-tuneup`). Rules:

- **Keep every check.** Every test, lint, typecheck and build that ran before still runs on the same events, with the same commands or an even split of them. Never skip or delete a test, edit test files, lower a timeout or coverage threshold, or turn a failing step into one that cannot fail.
- **Keep required checks by name.** When you split or rename a job, keep a job with the old name (and `name:`) that `needs:` the new ones, runs `if: always()`, and fails unless they all succeeded.
- **Split loops completely.** When splitting `pnpm -r`, `turbo run` or a Makefile loop, cover packages added later: give big packages their own jobs and run the rest with an exclusion filter, not a hand-made list.
- **Deploys:** caching and shallow checkouts are fine. Never change what is deployed, where, with which credentials, or when, and never cancel a deploy.
- **The default branch and merge queues run everything.** Path filters, affected-only runs, draft skips and cancel-in-progress apply to pull requests only.
- **Secrets:** never read `.env` files, keys or credentials, and never print the environment.

## 4. Report

For each change: the file, what changed and why, the pattern id, and its expected effect on both axes from the measured numbers (for example "~40 s off the gating path; ~1,200 runner-minutes a month: 30 cancelled runs a week x 9 min"). Say plainly when a number is a guess. Then the total runner-minutes a month, and the list of `decide` items left open.

Validate the edited workflows (`actionlint` if installed, else a YAML parse). Ask before pushing or opening a pull request. Once its CI has run, compare the pull request's job times with the medians you measured in step 1, and report what actually changed.

## Want it done for you?

Groundbox runs this same tune-up as a service: it measures from your runs, makes the changes in a sandbox, opens one pull request, and shows the measured before and after once CI has run. It is free on every plan: [groundbox.dev/docs/tuneups](https://groundbox.dev/docs/tuneups).
