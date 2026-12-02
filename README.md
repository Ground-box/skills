<p align="center">
  <a href="https://groundbox.dev?utm_source=github&utm_medium=readme&utm_campaign=skills">
    <img alt="Groundbox" src="https://groundbox.dev/brand/mark.svg" width="64" height="64">
  </a>
</p>

<h1 align="center">Groundbox agent skills</h1>

<p align="center">
  Faster, cheaper GitHub Actions, done by your coding agent.<br>
  Ask Claude Code, Codex or Cursor to "tune up our CI" and get the changes on a branch.
</p>

<p align="center">
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-d2cdc6"></a>
  <a href="./skills/ci-tuneup/SKILL.md"><img alt="Skill: ci-tuneup" src="https://img.shields.io/badge/skill-ci--tuneup-e27d4e"></a>
  <a href="./skills/ci-tuneup/references/patterns.md"><img alt="32 CI patterns" src="https://img.shields.io/badge/catalog-32%20CI%20patterns-23211f"></a>
</p>

<p align="center">
  <a href="https://groundbox.dev/docs/tuneups?utm_source=github&utm_medium=readme&utm_campaign=skills">Docs</a> ·
  <a href="https://app.groundbox.dev/signup?utm_source=github&utm_medium=readme&utm_campaign=skills">Get a free account</a> ·
  <a href="https://groundbox.dev?utm_source=github&utm_medium=readme&utm_campaign=skills">groundbox.dev</a>
</p>

---

## Quick start

```sh
npx skills add Ground-box/skills --skill ci-tuneup
```

Then ask your agent:

> "Tune up our CI."

Works in Claude Code, Codex, Cursor and any agent that reads `SKILL.md` skills. Needs `gh`, signed in. No account, and nothing is sent anywhere except GitHub's own API.

## ci-tuneup

Makes your GitHub Actions faster and cheaper, sized from your repo's own runs.

1. **Measures** where the time and runner-minutes go, from your recent runs, with `gh`.
2. **Checks** every workflow against a catalog of [32 CI patterns](skills/ci-tuneup/references/patterns.md): jobs that wait on each other for no reason, test suites that could be split, caches that miss, matrices that keep running after a failure, and more.
3. **Makes the safe fixes** on a branch, each one explained.
4. **Lists the rest** with exactly how to do them, for changes that need a person's call.

Each change comes with what it saves: time off your CI and runner-minutes a month.

The catalog grows from what Groundbox's hosted tune-ups and failure diagnoses find on real CI.

## Want it done for you?

Groundbox's hosted [CI tune-up](https://groundbox.dev/docs/tuneups?utm_source=github&utm_medium=readme&utm_campaign=skills) prepares one pull request that makes a repository's CI faster, with a measured before and after. You review it and open it from the dashboard. Free on every plan.

## Why Groundbox

- **70% less than GitHub runners.** Change one `runs-on` line. Billed by the second.
- **About twice as fast.** On 10 open-source projects, 2 vCPU against 2 vCPU, the median job ran 2.4× faster with a warm cache. [Method and raw timings](https://github.com/Ground-box/benchmarks).
- **Sandboxes for agents too.** A Linux VM for each agent, on the same API key and the same bill.
- **Start free.** 3,000 CI minutes a month and $5 of usage, no card. [Pricing](https://groundbox.dev/pricing?utm_source=github&utm_medium=readme&utm_campaign=skills)

## More from Groundbox

| | |
|---|---|
| [setup-build](https://github.com/Ground-box/setup-build) | GitHub Action: Docker builds on a Groundbox builder with a layer cache kept per project |
| [groundbox-integrations](https://github.com/Ground-box/groundbox-integrations) | Groundbox sandboxes for OpenCode, Mastra, Pydantic AI, the OpenAI Agents SDK and more |
| [benchmarks](https://github.com/Ground-box/benchmarks) | The CI runner benchmark: workflows, harness and every raw result |

## License

MIT
