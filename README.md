# datacrash-io/.github

Shared GitHub settings for datacrash-io repositories: issue templates, and two composite
actions. The reusable workflows that used to live here, and the PR reviewer script they ran,
were removed; nothing in this repository runs on its own.

## Contents

- `.github/ISSUE_TEMPLATE/`: the organization's default issue forms.
- `.github/dependabot.yml`: weekly grouped updates of the actions pinned in `actions/`.

## Composite actions

- `actions/tested-tree` (a composite action, not a workflow): outputs `tested=true` when a
  successful `pull_request` run of the listed CI workflow(s) already tested exactly the tree of
  the commit being run, so a post-merge test job (a deploy's `test`) can skip its steps. It needs
  that run's head commit to have the same tree, and the commit's first parent to be an ancestor
  of that head, which together mean CI tested exactly this code. Anything it cannot establish
  means `tested=false` and the tests run; the step never fails. Needs `actions: read` and
  `contents: read`. Guard the steps of the test job, not the job: a skipped job also skips every
  job that needs it, even indirectly.

```yaml
on:
  workflow_call:
    inputs:
      skip_if_tested:
        description: "Skip the steps when PR CI already passed on this exact tree (deploys only)."
        type: boolean
        default: false
jobs:
  test:
    steps:
      - id: tested
        if: inputs.skip_if_tested
        uses: datacrash-io/.github/actions/tested-tree@main
        with:
          ci_workflows: ci.yml
      - uses: actions/checkout@<sha> # every later step gets the same guard
        if: steps.tested.outputs.tested != 'true'
```

- `actions/chaos-guard` (a composite action):
  a review gate for pull requests from an automated agent's branches (head branch `chaos/` by
  default). Same-repository pull requests run CI with the repository's secrets, so put the action
  FIRST in every pull-request job that holds a secret or a write token. For an agent branch it fails
  the job until the pull request carries the review label (its `label` input: one name or several
  separated by spaces or commas, default `review:approved chaos-reviewed`; any one that meets the rules
  counts), read live from the
  API, last applied by `owner`, after the current head commit was pushed: an approval covers one
  commit, and a later push needs the label applied again. A run for an agent branch from any other
  event (push, workflow_dispatch) is denied. Every other run passes without an API call. It fails
  rather than skips, because a skipped check counts as passing. Callers with a `permissions:` block
  grant `pull-requests: read` and `contents: read`.

```yaml
jobs:
  build:
    permissions:
      contents: read
      pull-requests: read
    steps:
      - uses: datacrash-io/.github/actions/chaos-guard@main
        with:
          owner: <owner login>
      - uses: actions/checkout@<sha>
```
