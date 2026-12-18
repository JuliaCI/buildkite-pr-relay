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
   - does nothing, and posts no status, unless the commit is still the head of an open PR;
   - by default, requires the PR to target the default branch and to leave `.github/` and
     `.buildkite/` unchanged;
   - hands the commit to Buildkite in one of two ways (the `mode` input):
     - **`branch`** (default) points the branch `ci/pr-<N>` at the commit. The pipeline's
       webhook builds it like any branch push. This needs only the repository's own
       `GITHUB_TOKEN`; no Buildkite token.
     - **`api`** creates a Buildkite pull-request build of the commit through the API (or
       reuses an existing one) and cancels the PR's queued or running builds of older commits.
       This needs a Buildkite API token.
   - reports the outcome as a `Buildkite PR relay` commit status. A success means the commit
     was handed to Buildkite, not that CI passed.
3. **Cleanup** (`branch` mode). After every relay, and on the caller's schedule, the relay
   deletes the `ci/pr-<N>` branches of closed PRs.

The relay never checks out or runs PR code.

## Design choices

- **Only fork PRs.** Turn off fork-PR builds in Buildkite, and leave branch pushes, tags and
  same-repository PRs to the Buildkite webhook. Those come from people with write access.
- **Two workflows.** GitHub holds a fork PR's `pull_request` run for approval, but that run
  has no access to secrets and uses the PR's copy of the workflow, which the author can edit. A
  `workflow_run` uses the default branch's copy and gets write access.
- **Branch or API.**
  - **`branch`** needs no credential outside GitHub, so any repository can adopt it. The build
    is a first-party branch build: `BUILDKITE_PULL_REQUEST` is `false`, and pipelines and
    hooks that trust branch builds (for example by decrypting secrets) trust it too. Use it
    only where approved PR code may get what a maintainer's branch gets. Buildkite names
    the build's creator after the commit author's email, which the contributor chooses.
  - **`api`** creates a real pull-request build: PR number, base branch and fork URL are
    recorded, and hooks that withhold secrets from forks keep doing so. PR-only pipelines
    (such as JuliaLang/julia's) need this mode. A leaked token lets anyone create builds in
    the pipelines its user can build.
- **No `pull_request_target`.** GitHub blocks it by default in public repositories from
  2026-12-02, so branch cleanup runs on a schedule and after each relay instead.

## Setup

Replace `OWNER/REPO` and `ORG`.

1. **Set the approval policy** for fork PR workflows at
   https://github.com/OWNER/REPO/settings/actions, or for a whole org at
   https://github.com/organizations/ORG/settings/actions: *Require approval for all
   external contributors*, or *for first-time contributors* to also build returning
   contributors' commits without approval. The relay follows this policy; GitHub's default
   (*first-time contributors who are new to GitHub*) lets almost everyone through.
2. **Configure the Buildkite pipeline** (its GitHub settings):
   - disable *Build pull requests from third-party forked repositories*;
   - `branch` mode: make sure branch builds are on and the branch filter (if any) includes
     `ci/pr-*`. Optionally enable *Cancel intermediate builds* and *Cancel deleted branch
     builds* for `ci/pr-*`, so a newer approval or a closed PR stops older builds. A
     branch named `ci` blocks every `ci/pr-<N>` branch; rename it or set `branch-prefix`.
3. `api` mode only: **create a Buildkite API token** with only `read_builds` and
   `write_builds` at https://buildkite.com/user/api-access-tokens/new, for a user limited to
   the relayed pipelines, and save it as the Actions secret `BUILDKITE_TOKEN` (ideally in an
   environment restricted to the default branch).
4. **Add the two workflows below** to the default branch.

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

`.github/workflows/BuildkiteRelay.yml` (`branch` mode):

```yaml
name: Buildkite relay
on:
  workflow_run:
    workflows: ["Buildkite approval"]   # must match the name above
    types: [completed]
  schedule:
    - cron: "37 * * * *"                # deletes mirror branches of closed PRs
  workflow_dispatch:
permissions:
  contents: write                       # push and delete ci/pr-<N>
  pull-requests: read
  statuses: write
jobs:
  relay:
    uses: JuliaCI/buildkite-pr-relay/.github/workflows/relay.yml@v2
    with:
      pipeline: cuda-dot-jl             # Buildkite pipeline slug, for links
```

For `api` mode, drop the schedule, grant `contents: read` instead of `write`, and add
`mode: api` plus

```yaml
    secrets:
      buildkite-token: ${{ secrets.BUILDKITE_TOKEN }}
```

GitHub disables schedules in public repositories after 60 days without activity; the
cleanup after each relay still runs.

| Input | Default | |
|---|---|---|
| `mode` | `branch` | `branch` or `api`, see above |
| `pipeline` | none | Buildkite pipeline slug; required in `api` mode, used for links in `branch` mode |
| `organization` | `julialang` | Buildkite organization slug |
| `base-branches` | default branch | space-separated globs, e.g. `master release-*` |
| `protected-paths` | `.github .buildkite` | git pathspecs; PRs changing them aren't relayed (empty: no check; `branch` mode always protects `.github/workflows`) |
| `branch-prefix` | `ci/pr-` | `branch` mode: mirror branch name before the PR number |
| `status-context` | `Buildkite PR relay` | name of the relay's commit status |

## Approving

- **Every new head commit needs its own approval.** Review the PR, reload it, and check that the head
  commit is still the one you reviewed before clicking *Approve workflows to run*. The
  button approves whatever the head is when you click.
- **In `branch` mode, PRs whose `.github/workflows` differ from the default branch's aren't
  relayed,** even if the PR didn't change them: GitHub doesn't let `GITHUB_TOKEN` create such a
  branch. After a workflow change on the default branch, contributors have to merge or rebase
  (or a maintainer clicks *Update branch*) and the new commit needs approval.
- **PRs that change `.github/` or `.buildkite/` aren't relayed.** To build one, push it to a
  branch of the repository.
- **The repository's approval policy decides who needs approval.** The relay builds every
  commit whose *Buildkite approval* run GitHub let complete, held or not. With *all external
  contributors*, every commit of an outside contributor needs approval; with *first-time
  contributors*, only those of authors without a merged commit. GitHub's default, *first-time
  contributors who are new to GitHub*, holds almost nobody: aged or compromised accounts
  pass, so don't leave it at that. Org members skip approval under every policy.
- **Updating a fork PR's branch counts as approval.** *Update branch* (or any push by a
  maintainer to the PR branch) triggers a run by that maintainer, which GitHub doesn't hold.

## Security

- **The relay never checks out PR files.** It reads the PR through the GitHub API and
  checks changed paths in a bare git repository.
- **Builds are pinned** to the approved commit. In `branch` mode a newer approval moves
  `ci/pr-<N>`; a PR opened from that branch counts as a same-repository PR, but it can only
  contain commits a maintainer approved.
- **Approved commits run in the pipeline's normal jobs,** which may share caches with
  trusted builds. Approve accordingly.

## Releases

Releases are tagged `vX.Y.Z`; the `TagAlias` workflow then moves the major-version tag
(`v2`) that callers use to the new release.
