# buildkite-pr-relay

Builds pull requests from forks on Buildkite, but only commits a maintainer has approved.

## How it works

GitHub can hold workflow runs on outside contributors' PRs until a maintainer clicks
*Approve workflows to run*. This repository turns that approval into a Buildkite build.

1. **Approval.** Opening, reopening or pushing to a PR triggers a trivial `pull_request`
   run for its head commit. On an outside contributor's fork PR, GitHub holds the run until
   a maintainer approves it.
2. **Relay.** When the run completes, a `workflow_run` workflow on the default branch calls
   [`relay.yml`](.github/workflows/relay.yml), which acts only on successful fork-PR runs.
   The relay:
   - requires the user who triggered the run (who approved or re-ran it, or the author if
     GitHub didn't ask for approval) to have write access;
   - does nothing, and posts no status, unless the commit is still the head of an open PR;
   - by default, requires the PR to target the default branch and to leave `.github/` and
     `.buildkite/` unchanged;
   - creates a Buildkite pull-request build of the commit, or reuses an existing one, and
     cancels the PR's queued or running builds of older commits;
   - reports the outcome as a `Buildkite PR relay` commit status. A success means a build
     exists, not that CI passed.

The relay never checks out or runs PR code.

## Design choices

- **Only fork PRs.** Turn off fork-PR builds in Buildkite, and leave branch pushes, tags and
  same-repository PRs to the Buildkite webhook. Those come from people with write access.
- **Two workflows.** GitHub holds a fork PR's `pull_request` run for approval, but that run
  has no access to secrets and uses the PR's copy of the workflow, which the author can edit. A
  `workflow_run` uses the default branch's copy and gets the Buildkite token.
- **A Buildkite API token, not a branch push.** The API creates a build of the exact commit and
  records the PR number, base branch and fork URL on it, like a webhook-created fork-PR
  build.
  - A push to a branch of the repository would instead create a branch build: PR-only
    pipelines (such as JuliaLang/julia's) would skip it, and pipelines and hooks would see
    it as first-party.
  - Branches would also pile up in every repository.
- **Secrets.** The Buildkite token stays in the GitHub job. The build gets what the
  pipeline and agents give any fork-PR build. For example, hooks that withhold secrets when
  `BUILDKITE_PULL_REQUEST_REPO` is a fork keep doing so.

## Setup

Replace `OWNER/REPO` and `ORG`.

1. **Require approval for all external contributors** at
   https://github.com/OWNER/REPO/settings/actions, or for a whole org at
   https://github.com/organizations/ORG/settings/actions. The first-time-contributor
   options stop asking after one merged PR.
2. **Create a Buildkite API token** with only `read_builds` and `write_builds` at
   https://buildkite.com/user/api-access-tokens/new. It can create builds in every pipeline
   its user can build, so prefer a user limited to the relayed pipelines.
3. **Save the token as the Actions secret `BUILDKITE_TOKEN`** at
   https://github.com/OWNER/REPO/settings/secrets/actions/new, or as an org secret at
   https://github.com/organizations/ORG/settings/secrets/actions/new.
4. **Turn off fork builds in Buildkite.** In the pipeline's GitHub settings, disable
   *Build pull requests from third-party forked repositories*.
5. **Add the two workflows below** to the default branch.

`.github/workflows/BuildkiteApproval.yml`:

```yaml
name: Buildkite approval
on:
  pull_request:
    types: [opened, synchronize, reopened]
permissions: {}
jobs:
  approval:
    runs-on: ubuntu-latest
    steps:
      - run: "true"
```

`.github/workflows/BuildkiteRelay.yml`:

```yaml
name: Buildkite relay
on:
  workflow_run:
    workflows: ["Buildkite approval"]   # must match the name above
    types: [completed]
permissions:
  contents: read
  pull-requests: read
  statuses: write
jobs:
  relay:
    uses: maleadt/buildkite-pr-relay/.github/workflows/relay.yml@v1
    with:
      pipeline: cuda-dot-jl             # Buildkite pipeline slug
    secrets:
      buildkite-token: ${{ secrets.BUILDKITE_TOKEN }}
```

| Input | Default | |
|---|---|---|
| `pipeline` | required | Buildkite pipeline slug |
| `organization` | `julialang` | Buildkite organization slug |
| `base-branches` | default branch | space-separated globs, e.g. `master release-*` |
| `protected-paths` | `.github .buildkite` | git pathspecs; PRs changing them aren't relayed (empty: no check) |
| `status-context` | `Buildkite PR relay` | name of the relay's commit status |

## Approving

- **Every new head commit needs its own approval.** Review the PR, reload it, and check that the head
  commit is still the one you reviewed before clicking *Approve workflows to run*. The
  button approves whatever the head is when you click.
- **PRs that change `.github/` or `.buildkite/` aren't relayed.** To build one, push it to a
  branch of the repository.
- **Org members without write access** skip GitHub's approval, so the relay refuses their
  runs. To approve one, review the commit and re-run its *Buildkite approval* run.

## Security

- **The relay never checks out PR files.** It reads the PR through the GitHub API and
  checks changed paths in a bare git repository.
- **Builds are pinned** to the approved commit.
- **Approved commits run in the pipeline's normal jobs,** which may share caches with
  trusted builds. Approve accordingly.
