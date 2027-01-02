# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) rules and a reusable pull-request check.

## Use it in a repo

`renovate.json`:

```json
{ "extends": ["github>ninja-fire/renovate-config"] }
```

`.github/workflows/dependency-check.yml`:

```yaml
name: Dependency check
on: [pull_request, workflow_dispatch]
permissions:
  contents: read
jobs:
  check:
    uses: ninja-fire/renovate-config/.github/workflows/dependency-check.yml@<commit sha>
    with:
      commands: |
        npm run lint
        npm test
        npm run build
```

## Rules

| Rule | Where |
|---|---|
| Update PRs once a week (created on Monday or Tuesday, Paris time: the hosted app visits repos irregularly, so a narrower window gets missed), grouped: one PR for all minor/patch updates | `default.json` |
| A version must be public for **7 days** before it is proposed (security fixes: 1 day). Lock file maintenance skips this check: it has no release date to count from, so its PRs waited forever | `default.json` |
| Major versions and Expo SDK packages wait for a tick in the Dependency Dashboard issue | `default.json` |
| Nothing is merged automatically | `default.json` |
| GitHub Actions and Docker images pinned to an exact commit / digest | `config:best-practices` |
| `engines` and `peerDependencies` stay ranges (everything else in `package.json` is pinned) | `default.json` |
| Local installs also refuse versions younger than 7 days | repo `.npmrc` (`min-release-age=7`) or `pnpm-workspace.yaml` (`minimumReleaseAge: 10080`) |
| A dependency's install script runs only if approved in `package.json` `allowScripts` (pnpm: `allowBuilds`); an unreviewed one fails the install | repo `.npmrc` (`strict-allow-scripts=true`) or `pnpm-workspace.yaml` (`strictDepBuilds: true`) |
| Every PR: clean install under those rules, `npm audit signatures`, OSV vulnerability scan, the repo's lint/tests/build | `.github/workflows/dependency-check.yml` |

### When a check fails on an install script

A new or updated dependency wants to run an install script. Look at what the script does (`npm view <pkg> scripts`), then either:

- `npm approve-scripts <pkg>` (pins the reviewed version), or
- `npm deny-scripts <pkg>` when the package works without it (most ship prebuilt binaries),

and commit `package.json` on the PR branch. With pnpm, set the package to `true` / `false` under `allowBuilds` in `pnpm-workspace.yaml`.
