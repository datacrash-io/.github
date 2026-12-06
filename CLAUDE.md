# datacrash-io/.github

Shared GitHub settings for the `datacrash-io` organization. `actions/` holds composite actions,
called as a step with `uses: datacrash-io/.github/actions/<name>@main`. The reusable workflows and
the PR reviewer script that used to live here were removed. Nothing in this repo runs on its own.

## What is here

| File | Purpose |
|---|---|
| `actions/tested-tree/action.yml` | Composite action: `tested=true` when a successful `pull_request` CI run already tested exactly this commit's tree (same tree, and the commit's parent is an ancestor of that run's head). Lets a post-merge test job skip its steps; anything it cannot establish runs the tests. |
| `actions/chaos-guard/action.yml` | Review gate for an automated agent's pull requests (head branch `chaos/`): fails a secret-bearing job of an agent branch until the owner's review label is on the PR, applied after its current head was pushed (read live, fail closed; non-PR runs of an agent branch are denied). |
| `.github/ISSUE_TEMPLATE/` | The organization's default issue forms. |
| `.github/dependabot.yml` | Weekly grouped PR bumping the actions pinned in `actions/` (majors by hand). |
| `README.md` | One entry per action plus a caller example. |

## This repository is public

Everything committed here is readable by anyone, including the history. Never add:
- secrets, tokens or keys, even ones you believe are expired
- internal hostnames, IPs, cluster or namespace names, server paths
- personal information about anyone, or account details: plans, budgets, credit or spend amounts, usage numbers
- how individual people configure their own tools or AI assistants

Describe behaviour, not the infrastructure behind it. "Runs on the runner label passed in
`runs_on`" is fine; a server's address is not. The same applies to PR descriptions and
commit messages.

## Writing an action

- **Callers pin `@main`, so a merge ships to every repo at once.** Keep changes backwards
  compatible: add an input with a default that preserves the current behaviour, don't change
  what an existing input means.
- **Document every input** in its `description`.
- **Pin third-party actions to a full commit SHA** with the version as a comment
  (`uses: owner/action@<sha> # v1.2.3`).
- **Untrusted input** (PR title, body, branch name, commit messages, comments) only goes into
  `run:` through `env:` and a quoted variable, never inline as `${{ ... }}`.
- **Fail closed:** a read that fails means "deny", never "pass".

## Before you open a PR

- Run `actionlint` on the files you changed.
- Update `README.md` (and the table above) when you add or change an action.
- Commit messages and PR descriptions say why the change is needed, not only what changed.
