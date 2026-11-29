# buildkite-pr-gate

Builds fork pull requests on Buildkite only after a maintainer has approved the exact
commit, using GitHub's own "Approve workflows to run" button.

## How it works

1. **Gate.** The repository has a trivial `pull_request` workflow, the *gate*. With the
   repository (or organization) setting **Require approval for all external
   contributors**, GitHub holds the gate's run for every new commit of an outside
   contributor's fork PR until a maintainer approves it.
2. **Relay.** When a gate run succeeds, a `workflow_run` workflow calls the reusable workflow
   in this repository. It runs from the default branch and checks:
   - the run was approved, or triggered, by someone with write access to the repository;
   - the PR's head is still that commit, and the PR targets an allowed base branch;
   - the PR doesn't touch protected paths (`.github` and `.buildkite` by default).

   It then creates a Buildkite **pull-request build** of that commit through the
   Buildkite API, and cancels the PR's builds of older commits.
3. **Status.** The relay reports its outcome as a commit status (`Buildkite PR gate`) on
   the PR. Buildkite reports the build's status as usual.

The build is the same kind of fork-PR build that the Buildkite webhook used to create.
`BUILDKITE_PULL_REQUEST*` is set, and the agent checks out `refs/pull/N/head` at the
approved commit. Agent hooks that treat fork PRs as untrusted, for example by withholding
secrets, keep working.

Fork-PR builds must be **disabled** in the Buildkite pipeline ("Build pull requests from
third-party forked repositories" off), so the relay is the only way a fork's code reaches
it. Same-repository PRs still build through the webhook as before.

## Usage

Add two workflows to the repository.

`.github/workflows/BuildkiteGate.yml`:

```yaml
name: Buildkite gate
on:
  pull_request:
    types: [opened, synchronize, reopened]
permissions: {}
jobs:
  gate:
    runs-on: ubuntu-latest
    steps:
      - run: "true"
```

`.github/workflows/BuildkiteRelay.yml`:

```yaml
name: Buildkite relay
on:
  workflow_run:
    workflows: ["Buildkite gate"]   # must match the gate's name
    types: [completed]
permissions:
  contents: read
  pull-requests: read
  statuses: write
jobs:
  relay:
    uses: maleadt/buildkite-pr-gate/.github/workflows/relay.yml@v1
    with:
      pipeline: cuda-dot-jl        # the Buildkite pipeline slug
    secrets:
      buildkite-token: ${{ secrets.BUILDKITE_TOKEN }}
```

Inputs:

| Input | Default | |
|---|---|---|
| `pipeline` | (required) | Buildkite pipeline slug |
| `organization` | `julialang` | Buildkite organization slug |
| `base-branches` | the default branch | space-separated glob patterns of base branches to build, e.g. `master release-* backports-release-*` |
| `protected-paths` | `.github .buildkite` | PRs that change these aren't relayed |
| `status-context` | `Buildkite PR gate` | context of the relay's commit status |

The Buildkite token needs the `read_builds` and `write_builds` scopes. Its user should only
be able to build the pipelines that use this gate: anyone holding the token can create
pull-request builds there.

## For maintainers

- **Approving.** Review the latest commit, then click *Approve workflows to run* on the
  PR. Every new push needs a new approval.
- **Read-only members.** Organization members and collaborators without write access
  skip GitHub's approval. Their PRs get a failing `Buildkite PR gate` status instead. To
  build such a commit, re-run the gate workflow from the Actions tab.
- **PRs that change `.buildkite` or `.github`** aren't relayed, because those files decide
  which steps run where. If the change is fine, push the commit to a branch of the
  repository and open the PR from there (or build that branch).

## Security notes

- **The relay never executes PR content.**
  - It reads the PR through the GitHub API and a commits-only fetch into a bare
    repository.
  - It passes all PR-derived strings only through environment variables and `jq`.
- **Approval binds to the commit.**
  - GitHub approves runs, and each run belongs to one commit.
  - The relay requires the PR head to still be that commit (`refs/pull/N/head`).
  - The Buildkite build is pinned to that SHA.
- **What approval grants.** An approved commit runs in the pipeline's usual jobs. These
  jobs may share caches with trusted builds, so only approve code you'd accept running
  there.
