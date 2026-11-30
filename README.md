# Groundbox skills

Agent skills from [Groundbox](https://groundbox.dev). They work in Claude Code, Codex, Cursor and any agent that reads `SKILL.md` skills.

## ci-tuneup

Makes your GitHub Actions faster and cheaper. It measures your repo's own runs with `gh`, checks every workflow against our catalog of CI patterns, makes the safe fixes on a branch, and lists the rest with exactly how to do them. Each change comes with what it saves: time off your CI and runner-minutes a month.

```sh
npx skills add Ground-box/skills --skill ci-tuneup
```

Then ask your agent: "tune up our CI".

Needs `gh`, signed in. No account, and nothing is sent anywhere except GitHub's own API.

The catalog grows from what Groundbox's hosted tune-ups and failure diagnoses find on real CI. Want it done for you, with a measured before and after? [groundbox.dev/docs/tuneups](https://groundbox.dev/docs/tuneups)
