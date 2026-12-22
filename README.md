# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) settings for my repositories,
in [default.json](default.json). It lives in its own public repository because
Renovate won't let a public repository extend a preset from a private one.

## Using it

A repository opts in with a `renovate.json` of:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>jrduncans/renovate-config"]
}
```

Merge that, deleting the repository's `.github/dependabot.yml` in the same pull
request, and then add the repository to the Mend Renovate app's repository
list. Adding it after the merge means Renovate skips its onboarding pull
request.

## What it does

- **One pull request per repository for minor and patch updates.** Major
  versions get their own pull requests.
- **Fridays from midnight to 5 pm, Pacific time.** These are the hours Renovate
  may open or refresh pull requests, so they're ready to review after work.
  Renovate visits repositories one at a time through the day, so the window
  starts well before 5 pm. Merging a pull request lets Renovate open another
  for anything that has since become ready, so merge after 5 pm: later updates
  then wait for the next Friday. If a pull request falls behind `main` after
  5 pm, tick the rebase checkbox in its description. Avoid GitHub's "Update
  branch" button: its merge commit has your name on it, and Renovate stops
  updating a branch once someone else has committed to it.
- **Versions at least 3 days old.** Malicious or broken releases are usually
  caught and pulled within a day or two, and npm packages can be unpublished
  for 72 hours. With the weekly schedule, updates arrive 3 to 10 days after
  release.
- **Security fixes skip the schedule and the 3 days.** They need Dependabot
  alerts on, which they are for every repository.
- **No automerge.**
- **`go mod tidy` after Go updates**, as Dependabot does.
- **OpenTofu's `required_version` is left alone.** Renovate checks it against
  Terraform's releases; `mise.toml` pins the real OpenTofu version.
- **arbitre, mr-boxington and rumdl versions without the `v`.** Their
  release tags start with `v`, which Renovate's mise manager would otherwise
  copy into `mise.toml`.
- **govulncheck looked up as `golang.org/x/vuln`.** Under the command path that
  `mise.toml` uses, Renovate finds versions without release dates, so the
  3-day minimum would hold them back indefinitely.
- **No Dependency Dashboard issue.** Each repository's page at
  [developer.mend.io](https://developer.mend.io) shows the same things:
  detected dependencies, updates held back and why, and checkboxes to create
  them now.

## Checks

CI (`.github/workflows/ci.yml`) runs `renovate-config-validator --strict` on
`default.json` and this repository's own `renovate.json`, which extends the
preset so Renovate keeps the validator and the workflow's actions current.
The validator is the `renovate` npm package, pinned in `mise.toml`, with its
dependency tree locked under `.mise/locks/`. Run it locally with
`mise install` and the same command.
