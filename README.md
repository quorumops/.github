# quorumops/.github

The CI every repository in this account calls, and the community files GitHub
uses when a repository does not have its own. Two repositories use it today:
[k8s-debug-labs](https://github.com/quorumops/k8s-debug-labs) and the
[profile](https://github.com/quorumops/quorumops).

## The workflows

| Workflow | What it does | Runs on |
| --- | --- | --- |
| `gates.yml` | calls the three gates below and adds one `gates ok` job that is red when any of them is | wherever a repository calls it |
| `secret-scan.yml` | gitleaks over every commit in the history | push, pull request |
| `dependency-review.yml` | fails a pull request that adds a dependency with a known vulnerability | pull requests only |
| `codeql.yml` | CodeQL for the languages a repository actually contains | push, pull request, schedule |
| `shell-lint.yml` | shellcheck on every tracked shell script | push, pull request |
| `unit-tests.yml` | a repository's test command, on a clean runner, no cluster | push, pull request |
| `readme-links.yml` | every link in a markdown file resolves | push, schedule |

## Wiring a repository

Add one workflow to the repository. This is the whole file:

```yaml
name: ci

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
  schedule:
    - cron: "17 3 * * 1"

permissions:
  contents: read
  security-events: write
  actions: read

jobs:
  gates:
    name: gates
    uses: quorumops/.github/.github/workflows/gates.yml@main
    with:
      codeql-languages: actions

  ci-ok:
    name: ci-ok
    if: always()
    needs: [gates]
    runs-on: ubuntu-latest
    steps:
      - env:
          RESULTS: ${{ toJSON(needs) }}
        run: |
          set -euo pipefail
          echo "$RESULTS" | jq -r 'to_entries[] | "\(.key): \(.value.result)"'
          failed="$(echo "$RESULTS" | jq -r 'to_entries[] | select(.value.result != "success" and .value.result != "skipped") | .key')"
          if [ -n "$failed" ]; then
            echo "::error::not green: $(echo "$failed" | tr '\n' ' ')"
            exit 1
          fi
```

Two things that bite if they are left out:

- **Permissions.** A called workflow cannot have more than its caller, so the
  calling workflow has to declare `security-events: write` (CodeQL uploads its
  results) and `actions: read`. Everything else here is read-only.
- **`codeql-languages`.** Name what the repository actually contains, one of
  `actions`, `python`, `javascript-typescript`, `go`, `java`, `csharp`, `ruby`,
  `swift`, `cpp`, comma separated. An empty value skips CodeQL, which is right
  for a repository that is only markdown.

## The one check to require

`ci-ok` is the single check a branch protection rule should require. Each
repository's workflow puts it on top of its own jobs, so one red job anywhere
makes one red check. `gates ok` covers the shared gates on its own; `ci-ok`
covers those plus whatever else the repository runs.

## Pinning and trust

Every action is pinned to a commit SHA with the version in a comment next to
it. gitleaks and shellcheck are downloaded from their releases at a fixed
version and checked against a SHA-256 recorded in the workflow, so nothing
here runs from a mutable tag or a "latest".

Nothing here writes to the repositories it checks. Every workflow has
`contents: read`, and the only permission above that is `security-events:
write`, which CodeQL needs to upload a result. No workflow creates a commit,
a comment, a tag or a release.

## What needs a paid plan

Secret scanning, the shell lint, the unit tests and the link check run on any
repository. **Dependency review and CodeQL are GitHub Advanced Security
features**: free on public repositories, paid on private ones. Every
repository in this account is public, so both run here.

## Still a repository setting, not a file

Requiring `ci-ok` on `main`: Settings, Branches, add a branch protection rule,
require the status check `ci-ok`. It is left off deliberately while the
default is to push to `main` directly.
