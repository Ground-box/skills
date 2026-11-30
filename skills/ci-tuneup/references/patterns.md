# Groundbox CI pattern catalog

32 patterns. Generated from Groundbox's catalog; edit it there, not here.

## Split a job that runs independent work one after another
id: split-serial-job · area: structure · saves: wall time · risk: review

Look for: One job runs lint, typecheck, test and build (or several packages' tests) in sequence, and one step is most of its time.
Change: Move the independent parts into parallel jobs or a matrix. The job's wall time becomes the slowest part plus setup instead of the sum.
Keep: Every command still runs on the same events. A job with the old name stays as a gate that needs the new jobs, so required checks still pass.
Size it: New critical path = longest part + checkout and install. Saving = old job time minus that.

## Remove a needs: that only serializes
id: drop-needless-needs · area: structure · saves: wall time · risk: review

Look for: A job needs: another job but uses none of its outputs or artifacts (tests waiting on lint, for example).
Change: Drop the dependency so both start at once. Keep it where an output, artifact or deploy order really depends on it.
Keep: Jobs that consume outputs or artifacts still wait for them.
Size it: Saving = the upstream job's time, when the dependent job is on the critical path.

## Build a shared package or image once
id: build-shared-once · area: structure · saves: wall time and runner-minutes · risk: review

Look for: Several jobs build the same package (a contracts or types package, a Docker image) before their own work.
Change: Build it in one job and pass it on with upload-artifact and download-artifact, or cache it keyed on a hash of its sources.
Keep: Each job still uses a build of the same commit.
Size it: Minutes = build time x (jobs - 1) x runs a month. Wall = build time minus the artifact download, when it is on the critical path.

## Keep a gate job when splitting required checks
id: gate-job-for-required-checks · area: structure · saves: wall time · risk: safe

Look for: A required check is being split or renamed.
Change: Keep a small job under the old name (and name:) with if: always(), needs on the new jobs, failing unless all of them succeeded.
Keep: Branch protection, rulesets and merge queues keep finding the check by name.
Size it: No saving on its own; it makes the other structural changes safe.

## Shard a long test suite by recorded file times
id: shard-by-time · area: tests · saves: wall time · risk: review

Look for: A test step is over about 3 minutes and dominates its job; per-file times are recorded, or the runner has a --shard option.
Change: A matrix of n shards, each running the files groundbox tests split gives it (balanced by recorded time), or the runner's own --shard=i/n. Stop adding shards once the slowest file alone sets the time.
Keep: Every test file still runs in exactly one shard, including files added later. The old job name stays as a gate.
Size it: New time = largest shard's test time + setup. Minutes rise by setup x (n - 1) per run; say so.

## Rebalance uneven shards
id: rebalance-shards · area: tests · saves: wall time · risk: safe

Look for: Shards of one job end far apart (the slowest more than 1.5x the fastest) because files are split by count.
Change: Split by recorded file time instead of count.
Keep: Same files, same shard count.
Size it: Saving = slowest shard minus the mean shard.

## Use the cores the runner has for tests
id: test-workers · area: tests · saves: wall time · risk: review

Look for: The test runner runs with 1 worker (--runInBand, -p 1, workers: 1, maxWorkers 1) on a multi-core runner, and measured CPU stays near one core.
Change: Let it use the runner's cores (workers = vCPUs), unless the tests share state that breaks in parallel; then leave it open with the reason.
Keep: Tests that need isolation keep it (separate databases or ports per worker).
Size it: Roughly test time / min(workers, vCPUs), capped by the slowest file.

## Stop a pull request's matrix at the first failure
id: fail-fast-on-prs · area: tests · saves: runner-minutes · risk: review

Look for: A matrix sets fail-fast: false on pull requests, and its legs fail together often (they share the failing code).
Change: Leave fail-fast on for pull requests, off on the default branch where every leg's result is wanted.
Keep: Main and merge queue runs still report every leg.
Size it: Minutes = failed PR runs a month x the legs cut short x their remaining time.

## Blanket retries that hide flaky tests
id: retries-hide-flakes · area: tests · saves: wall time and runner-minutes · risk: decide

Look for: A test step or the runner config retries every failure (retries: 2, --reruns, a retry action around the whole suite) and the logs show retries passing.
Change: Never change it here. Leave it open: name the tests that needed a retry, and suggest per-test retries or a quarantine instead of a whole-suite retry.
Keep: No test is removed or skipped.
Size it: Minutes = retried time per run x runs a month.

## Cache the package manager's store
id: cache-dependencies · area: cache · saves: wall time and runner-minutes · risk: safe

Look for: An install step (npm ci, pnpm install, pip, poetry, uv, bundle, go mod, cargo fetch, gradle) runs with no cache, or its logs show a download every run.
Change: Turn on the setup action's cache (setup-node cache: pnpm, setup-python cache: pip, setup-go's default) or actions/cache keyed on the lock file.
Keep: The same lock file is installed; the cache only changes where packages come from.
Size it: Saving = install time minus the time on a cache hit (often 60-80% of a cold install).

## Fix a cache key that never hits
id: cache-key-misses · area: cache · saves: wall time and runner-minutes · risk: safe

Look for: The logs show a cache miss on most runs: the key includes the run id, a timestamp, or a file that changes every commit.
Change: Key on the lock file and runner OS, with a restore-keys prefix for partial hits.
Keep: A changed lock file still gets a fresh cache.
Size it: Saving = cold minus warm step time, on the runs that miss today.

## Cache Playwright or Cypress browsers
id: cache-browsers · area: cache · saves: wall time and runner-minutes · risk: safe

Look for: playwright install (or cypress install) downloads browsers on every run.
Change: Cache ~/.cache/ms-playwright (or ~/.cache/Cypress) keyed on the tool's version, and install only system dependencies on a hit.
Keep: The browser version matches the installed Playwright or Cypress.
Size it: Saving = the install step on a hit, usually 30-90 s.

## Cache build outputs between runs
id: cache-build-outputs · area: cache · saves: wall time and runner-minutes · risk: safe

Look for: A build tool with incremental or remote caching runs cold every time: tsc, turbo, nx, next, vite, gradle, ccache, sccache, cargo target.
Change: Cache its cache directory (.turbo, node_modules/.cache, .next/cache, ~/.gradle/caches, target with a pruned key, sccache) keyed on the lock file plus a source hash with restore-keys.
Keep: Outputs are rebuilt when sources change; the cache only reuses unchanged work.
Size it: Saving = build time x the share of packages unchanged on a typical push.

## Save caches only from the default branch
id: cache-save-on-main-only · area: cache · saves: runner-minutes · risk: safe

Look for: Every pull request saves its own large cache, so caches are evicted before they are reused.
Change: Use actions/cache/restore on pull requests and save only on pushes to the default branch.
Keep: Pull requests still restore the default branch's cache.
Size it: Fewer evictions; saving shows up as more cache hits.

## Cancel a pull request's runs when a newer push replaces them
id: cancel-superseded-runs · area: triggers · saves: runner-minutes · risk: safe

Look for: A pull request workflow has no concurrency group, and pull requests often get several pushes in a few minutes.
Change: concurrency: group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}, cancel-in-progress only for pull requests. Never on the default branch or deploys.
Keep: Every push to the default branch still runs in full; deploys are never cancelled.
Size it: Minutes = runs a month that a newer push replaced x their average time.

## Skip expensive jobs on draft pull requests
id: skip-draft-prs · area: triggers · saves: runner-minutes · risk: review

Look for: Full CI runs on every push to draft pull requests, and the repo opens many drafts.
Change: Add ready_for_review to the pull_request types and skip the expensive jobs while github.event.pull_request.draft is true. Keep fast checks (lint, typecheck) running on drafts if the team wants early feedback.
Keep: Marking a pull request ready runs everything; required checks still run before merge.
Size it: Minutes = runs on drafts a month x the skipped jobs' time.

## Skip workflows a change cannot affect
id: path-filters · area: triggers · saves: runner-minutes · risk: review

Look for: An expensive workflow runs on docs-only or other-package changes.
Change: on.pull_request.paths for whole workflows, or dorny/paths-filter for jobs. A required check skipped by paths needs a gate job that passes, or the merge blocks.
Keep: The default branch and merge queue run everything.
Size it: Minutes = share of pull requests that never touch those paths x the workflow's time.

## Run only the affected packages on pull requests
id: affected-only · area: triggers · saves: wall time and runner-minutes · risk: decide

Look for: A monorepo runs every package's tests on every pull request (pnpm -r, turbo run, nx run-many).
Change: turbo --filter=...[origin/main], nx affected or pnpm --filter ...[origin/main] on pull requests, with the full run kept on main and the merge queue. Needs a person's decision on what counts as affected; leave it open with the measured share.
Keep: Main and the merge queue still run everything.
Size it: Saving = test time x share of packages untouched on a typical pull request.

## Stop running the same commit twice
id: duplicate-push-and-pr · area: triggers · saves: runner-minutes · risk: safe

Look for: A workflow runs on push to every branch and on pull_request, so each pull request commit runs twice.
Change: Limit push to the default branch (and release branches); pull requests are covered by pull_request.
Keep: The default branch still runs on push.
Size it: Minutes = duplicated runs a month x their time.

## Keep scheduled workflows off forks
id: schedule-on-forks · area: triggers · saves: runner-minutes · risk: safe

Look for: A schedule: workflow has no repository check.
Change: if: github.repository == '<owner>/<name>' on its jobs.
Keep: The schedule still runs in the main repository.
Size it: Small; worth it on popular open-source repos.

## Set a timeout on jobs that can hang
id: job-timeouts · area: triggers · saves: runner-minutes · risk: safe

Look for: Jobs with no timeout-minutes (the default is 6 hours) that have hung before, or that start servers or emulators.
Change: timeout-minutes at about 3x the job's p90 time.
Keep: No healthy run comes close to the timeout.
Size it: Minutes = hung runs a month x (6 h - timeout).

## Check out only the commit when history is not used
id: shallow-checkout · area: checkout · saves: wall time and runner-minutes · risk: safe

Look for: actions/checkout with fetch-depth: 0 in a job that never reads history (no git log, describe, diff against a base, changelog or versioning step).
Change: Use the default fetch-depth: 1, or a small depth when only the merge base is needed.
Keep: Steps that read tags or history keep the depth they need.
Size it: Saving = full checkout minus shallow checkout time, per job.

## Fetch LFS files and submodules only where used
id: skip-lfs-and-submodules · area: checkout · saves: wall time and runner-minutes · risk: review

Look for: lfs: true or submodules: recursive on jobs that never read them.
Change: Turn them off on those jobs.
Keep: Jobs that build or test with them still fetch them.
Size it: Saving = the fetch time on those jobs.

## Size each runner to what the job uses
id: right-size-runners · area: runners · saves: wall time and runner-minutes · risk: safe

Look for: Measured CPU stays far under the runner's vCPUs and memory under half (smaller), or CPU is pinned at its vCPUs for most of the job (bigger).
Change: Move runs-on to the size the measured average and peak call for.
Keep: Peak memory stays under the new size with room to spare.
Size it: Minutes cost scales with vCPUs: a job at a quarter of its cores costs 4x what it needs.

## Jobs waiting for a runner
id: queue-time · area: runners · saves: wall time · risk: decide

Look for: A job's p95 wait from queued to started is over a minute, or its median over 10 seconds.
Change: Not a workflow change. Leave it open: name the label and the wait, and say whether it is a concurrency limit, a busy pool or a label nothing serves.
Keep: Nothing changes in the repository.
Size it: Wall = the p95 wait on the critical path.

## Many tiny jobs on runners billed by the minute
id: billing-rounding · area: runners · saves: runner-minutes · risk: decide

Look for: Many jobs under 30 seconds on runners that round each job up to a whole minute.
Change: On per-second runners there is nothing to do. On per-minute runners, merging tiny checks into one job saves the rounding; leave it open as a choice.
Keep: Each check still reports.
Size it: Minutes = (billed minutes - real minutes) a month.

## Reuse Docker layers between runs
id: docker-layer-cache · area: docker · saves: wall time and runner-minutes · risk: safe

Look for: docker build or docker compose build on a fresh runner, in a workflow or a script it calls, rebuilding every layer.
Change: BuildKit with a layer cache: docker/setup-buildx-action and build-push-action with cache-from and cache-to type=gha (mode=max, a scope per image), same Dockerfile, context, tags, args and push.
Keep: The same image is built and pushed to the same place.
Size it: Saving = build time minus the time on a warm cache (often most of it when only the app layer changes).

## Copy dependency files before source in the Dockerfile
id: dockerfile-layer-order · area: docker · saves: wall time and runner-minutes · risk: review

Look for: COPY . . comes before the dependency install, so every source change reinstalls everything.
Change: Copy the lock files, install, then copy the rest.
Keep: The final image has the same contents.
Size it: Saving = the install layer on runs where only source changed.

## A faster drop-in tool for a slow step
id: faster-drop-in-tool · area: tools · saves: wall time and runner-minutes · risk: decide

Look for: A slow step uses a tool with a much faster drop-in: tsc -> the native TypeScript compiler, eslint -> a native linter for the rules in use, pip -> uv, jest -> vitest, cargo test -> nextest, black/flake8 -> ruff.
Change: Never switch here. Leave it open with the step's time, the tool and the catch (rule coverage, config differences). Vendors' speed claims are not measurements; say it is unbenchmarked.
Keep: Nothing changes until a person tries it.
Size it: Unknown until benchmarked on the repo; give the step's time as the ceiling.

## Install or build the same thing twice in a job
id: install-twice · area: hygiene · saves: wall time and runner-minutes · risk: safe

Look for: The same install or build command runs twice in one job, or a step repeats work a previous step did.
Change: Remove the repeat.
Keep: Every later step still finds what it needs.
Size it: Saving = the repeated step's time.

## A step that cannot fail
id: masked-failures · area: hygiene · saves: runner-minutes · risk: decide

Look for: continue-on-error: true or || true on a step whose logs show it failing every run.
Change: Never change it here. Leave it open: it costs time and checks nothing.
Keep: Nothing changes until a person decides.
Size it: Minutes = the step's time x runs a month.

## Upload only artifacts someone uses
id: artifacts-nobody-reads · area: hygiene · saves: runner-minutes · risk: review

Look for: Large artifacts (coverage HTML, full logs, build trees) uploaded on every run, never downloaded by a later job.
Change: Upload on failure only (if: failure()), or with a short retention-days.
Keep: Artifacts later jobs download are untouched.
Size it: Minutes = upload time x runs a month.
