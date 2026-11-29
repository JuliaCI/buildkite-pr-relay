# buildkite-pr-relay

Builds pull requests from forks on Buildkite only after a maintainer has approved the
exact commit, using GitHub's own "Approve workflows to run" button.

Only fork PRs go through the relay. Pushes, tags and same-repository PRs come from people
with write access and keep building through the Buildkite webhook as usual.

## How it works

1. **Approval.** The repository has a trivial `pull_request` workflow, *Buildkite
   approval*. With the setting **Require approval for all external contributors**, GitHub
   holds its run for every new commit of an outside contributor's fork PR until a
   maintainer approves it.
2. **Relay.** When that run succeeds, a `workflow_run` workflow calls the reusable workflow
   in this repository. It runs from the default branch and checks:
   - the run was approved, or triggered, by someone with write access to the repository;
   - the PR's head is still that commit, and the PR targets an allowed base branch;
   - the PR doesn't touch protected paths (`.github` and `.buildkite` by default).

   It then creates a Buildkite **pull-request build** of that commit through the Buildkite
   API, and cancels the PR's builds of older commits.
3. **Status.** The relay reports its outcome as a commit status (`Buildkite PR relay`) on
   the PR. Buildkite reports the build's status as usual.

The build is the same kind of fork-PR build that the Buildkite webhook used to create.
`BUILDKITE_PULL_REQUEST*` is set, and the agent checks out `refs/pull/N/head` at the
approved commit. Agent hooks that treat fork PRs as untrusted, for example by withholding
secrets, keep working.

## Setup

Replace `OWNER/REPO` and `ORG` below.

1. **Require approval for outside contributors.** Under *Approval for running fork pull
   request workflows from contributors*, select **Require approval for all external
   contributors** at https://github.com/OWNER/REPO/settings/actions. To set it for every
   repository at once, use https://github.com/organizations/ORG/settings/actions instead.
   The weaker "first-time contributor" options stop asking after one merged PR.
2. **Create a Buildkite API token** at https://buildkite.com/user/api-access-tokens/new,
   restricted to the organization, with only the `read_builds` and `write_builds` scopes.
   Preferably create it as a dedicated user whose team can build only the relayed
   pipelines: anyone holding the token can create PR builds there.
3. **Store the token as an Actions secret, not a variable.** Variables are readable in plain
   text by anyone with access to the repository settings, and aren't masked in logs. Add a
   repository secret at https://github.com/OWNER/REPO/settings/secrets/actions/new, or an
   organization secret shared with selected repositories at
   https://github.com/organizations/ORG/settings/secrets/actions/new. A repository secret
   overrides an organization secret with the same name.
4. **Disable fork builds in Buildkite.** In the pipeline's GitHub settings, turn off *Build
   pull requests from third-party forked repositories*, so that the relay is the only way a
   fork's code reaches the pipeline. Leave *Build pull requests* on for same-repository PRs.
5. **Add the two workflows** below. The relay only runs once it is on the default branch.

## Workflows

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
      pipeline: cuda-dot-jl             # the Buildkite pipeline slug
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
| `status-context` | `Buildkite PR relay` | context of the relay's commit status |

## For maintainers

- **Approving.** Review the latest commit, then click *Approve workflows to run* on the
  PR. Every new push needs a new approval.
- **The button approves the head at the moment you click, not the commit you reviewed.**
  It sends no commit or run ID. If the author pushes in between, the click approves the
  new commit. Reload the PR right before approving, or approve from the workflow run's
  own page, which shows the commit. Every relayed build gets an `Approved by …` status on
  its exact commit, so an unexpected commit shows up afterwards.
- **Read-only members.** Organization members and collaborators without write access skip
  GitHub's approval. Their PRs get a failing `Buildkite PR relay` status instead. To build
  such a commit, re-run its *Buildkite approval* workflow from the Actions tab.
- **PRs that change `.buildkite` or `.github`** aren't relayed, because those files decide
  which steps run where. If the change is fine, push the commit to a branch of the
  repository and build it from there.

## Security notes

- **The relay never executes PR content.**
  - It reads the PR through the GitHub API and a commits-only fetch into a bare repository.
  - It passes all PR-derived strings only through environment variables and `jq`.
- **Approval binds to the commit.**
  - GitHub approves runs, and each run belongs to one commit.
  - The relay requires the PR head to still be that commit (`refs/pull/N/head`).
  - The Buildkite build is pinned to that SHA.
- **What approval grants.** An approved commit runs in the pipeline's usual jobs. These
  jobs may share caches with trusted builds, so only approve code you'd accept running
  there.
