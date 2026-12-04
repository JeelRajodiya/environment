---
name: commit-push-pr
description: Commit the requested changes, push a branch, and open a GitHub pull request. Use when the user explicitly asks to commit, push, and create a PR as one workflow.
---

# Commit, Push, and Open a PR

Inspect the repository status and diff before making changes. Preserve unrelated user changes and stage only files that belong to the requested work. Leave out `.gitignore` edits, submodule pointer changes, lockfile changes such as `Cargo.lock`, and generated files that the change does not need.

For new work, create a descriptive feature branch from the latest `origin/main` (`git fetch origin` first); local changes on the default branch move to the new branch with it. Do not rewrite history or force-push.

Before committing, inspect the staged diff for credential-like values. Stop and report the affected path if one is found; do not commit it.

Create one focused commit using the repository's commit conventions. Push the branch to `origin` with an upstream tracking ref, check that the remote branch has the commit, then create a GitHub pull request with `gh pr create`.

Use the standard commit convention for the title and for body use /write-pr-description skill. Determine the correct base branch from repository metadata when it is not already clear. Report the PR URL and any commands that could not be completed because of authentication, remote configuration, or a GitHub error.
