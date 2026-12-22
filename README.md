# renovate-config

The shared [Renovate](https://docs.renovatebot.com/) preset for our repositories.

## Use it

Put this `renovate.json` at the root of a repository:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>zonhoren/renovate-config"]
}
```

`github>zonhoren/renovate-config` loads [`default.json`](default.json) from this repository's `main` branch. The preset is public, so a repository in any GitHub organisation can extend it. The Renovate app still has to be installed on that repository's organisation.

Add a rule to a repository's own `renovate.json` only when that rule is unique to the repository: an ignored path, a package held below a major version, a custom manager for a file Renovate cannot read. Give every such rule a `description` that says why.

## What the preset does

| Setting | Effect |
|---|---|
| `config:best-practices` | Renovate's recommended base, plus pinned digests for GitHub Actions and container images |
| Schedule | PRs are opened or updated on Mondays, America/Toronto time. The window is the whole day because the Mend app runs a repository on its own cadence (daily until a Renovate PR is merged, then every 4 hours), so a short window can pass without a run |
| `minimumReleaseAge: 5 days` | A release is proposed only once it is five days old, so a compromised or yanked release is usually caught first. A package rule repeats the 5 days for major, minor and patch updates, because `config:best-practices` would otherwise set npm packages to 3 days. An update whose source gives no release date never gets old enough, so Renovate opens no PR. A git submodule commit is one such update: a repository that follows one sets `minimumReleaseAge` to `null` in its own submodule rule |
| Grouping | One PR for all patch updates, one for all minor updates, one for GitHub Actions; every major update gets its own PR, labelled `dependency/major` |
| Lock file maintenance | A weekly PR refreshes lock files, so transitive dependencies stay current. The release age does not apply here: the package manager picks the versions, so Renovate has no release date to check. Read the versions it changes, and wait to merge until each is five days old |
| Limits | At most 2 new PRs an hour and 10 open at once |
| Vulnerability PRs | On, from GitHub's vulnerability alerts and from OSV (`osvVulnerabilityAlerts`, experimental, direct dependencies only). A security PR ignores the Monday schedule, the release age, the grouping and the open-PR limit, and is labelled `security`. Indirect `go.mod` modules are updated too (Renovate skips them by default). No repository needs Dependabot security updates on; the GitHub alerts Renovate reads only need Dependabot alerts enabled. Turned on 2026-12-21 (commit 9093386): Renovate skips `// indirect` Go modules in version updates, so only a vulnerability PR covers an alert on an indirect module, and the preset had them off and relied on Dependabot security updates, which many repositories never enabled, so alerts stayed open with no PR. It needs GitHub alerts enabled on the repository. A security PR for a major update is not automerged (the automerge rule matches patch and minor only), so a person merges it |
| Automerge | Patch and minor updates merge once every check on the branch has passed; Renovate does the merge, not GitHub's auto-merge. Majors, digest-only updates and lock file maintenance wait for a person. melange, apko and crane updates wait for a person, because only publish workflows run them. A repository with no CI on pull requests merges nothing by itself. A check that is skipped counts as passed |

## Change it

Change the policy by changing `default.json`. A change reaches every repository at its next Renovate run, so keep each change to one policy and validate it first:

```sh
npm run validate
```

The `validate` workflow runs the same check on every push and pull request. An invalid preset stops Renovate in every repository that extends it.

`validate` proves only that the config parses, not that a rule raises an update. To see what Renovate would do, run it on a clone of the repository that extends the preset, and read the log for `pendingChecks` and `releaseTimestamp`:

```sh
LOG_LEVEL=debug npx renovate --platform=local --dry-run=lookup
```

The hosted app runs on its own cadence. Ticking the rebase/retry checkbox of any Renovate pull request, a merged one included, has made it run within a minute.

This repository keeps policy only: never add credentials, tokens or internal hostnames.

## Licence

[MIT](LICENSE)
