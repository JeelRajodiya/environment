---
name: review-loop
description: Review a pull request together with the user, one finding at a time, and post only the accepted findings as short inline comments. Use when the user asks to review a PR or diff, to review only one part of it (for example the native executor or the Rust code), or to re-check whether earlier review comments were fixed.
---

# Review Loop

1. Review only the part the user names (a component, a language, some files), and say the scope at the top.
2. Read the PR description and the diff (`gh pr view`, `gh pr diff`), then the code around each change. If the user has no context, start with three to five lines: what the code did before, what the PR changes, and why.
3. Look for real problems: wrong results, crashes, missed edge cases (NULL, empty, overflow), band-aid fixes, hardcoding, a helper that already exists, a fix in the wrong layer, unrelated changes, needless tests or comments. When the PR claims to match Databricks or Spark, check against their docs or source.
4. Verify each finding before you show it: cite the line, and work it through with a small example. Drop what you cannot support.
5. Show the findings one at a time: what is wrong, a small example, and the change you suggest. Wait for accept or reject before the next one.
6. Post only accepted findings, and only when the user says so: inline comments on the exact lines, in one review (`gh api repos/{owner}/{repo}/pulls/{n}/reviews` with `comments`). One to three plain sentences each, no code block unless the code is the point, nits start with "Nit:". A "personal review" is never posted.
7. Re-review: list the earlier comments and say for each whether it is resolved and whether the claimed fix is real in the new diff.
