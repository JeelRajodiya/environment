---
name: commit-unstaged-push
description: Group related unstaged Git changes into atomic commits named with Conventional Commits, then push them. Use when asked to commit unstaged work and push it, or to make atomic commits and push, including short asks such as "commit n push" or "commit and push".
---

# Commit Unstaged Changes and Push

Inspect `git status` and the complete unstaged diff, including untracked files, before staging anything. Commit only files and hunks that are clearly part of the requested code or documentation change. Leave generated logs, research notes, plan files, scratch Markdown, and other incidental or ambiguous files untracked/unstaged unless the user explicitly asks to include them. The same goes for `.gitignore` edits, submodule pointer changes, lockfile changes such as `Cargo.lock`, and generated files that the change does not need. Preserve unrelated changes, and do not amend, reset, stash, or rewrite history unless the user explicitly requests it. The request is the go-ahead: do not ask again before committing and pushing.

Group files and hunks by the smallest independently useful change. Use `git add -p` when a file contains changes for more than one commit. If a safe atomic grouping is ambiguous, ask the user rather than guessing.

Before each commit, inspect its staged diff and check it for credential-like values. Stop and report the affected path if one is found; do not commit or push it.

Create each commit with a Conventional Commits subject:

```text
<type>(optional-scope): concise imperative summary
```

Use the change to select the type (`feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci`, `chore`, and so on). Follow stricter repository conventions when present. Keep commits focused and avoid empty commits.

After committing, if the branch has an upstream, run `git pull --no-rebase` first, so the push includes remote changes (for example a merge from main made on GitHub). If the pull conflicts, stop and report the conflicting files. Then push the current branch with a plain `git push` (use `git push -u origin <branch>` if no upstream is set). Never force-push. If the push is rejected, report the error instead of rebasing or forcing.

After the push, run `git fetch` and check that `git rev-parse HEAD` equals `git rev-parse @{u}`. Finish by showing the created commit hashes, that the remote has them, and any remaining unstaged or untracked files.
