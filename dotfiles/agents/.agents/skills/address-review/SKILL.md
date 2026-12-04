---
name: address-review
description: Work through review comments on the user's own PR, or judge someone else's review comment, question or Slack message and draft a reply. Use when the user asks what a reviewer means, whether a review comment is right, to fix or resolve review comments, or what to answer a colleague.
---

# Address Review Comments

1. Get the comments: inline threads with `gh api repos/{owner}/{repo}/pulls/{n}/comments`, review bodies with `gh pr view <n> --comments`. For a Slack message or pasted text, use the text given.
2. For each comment, say in one or two plain sentences what the person asks for.
3. Check whether they are right: read the code and the docs, and for Spark or Databricks behaviour the Spark source. Say agree or disagree, with the reason and a link or file:line.
4. When the user says to fix them: one commit per comment, run the narrow checks (the tests of the changed crate or module, format, lint), push, and check that the remote has the commits. Do not touch code the comments do not ask about.
5. Draft a short reply for each thread: what changed with the commit link, or why not. Post replies or resolve threads only when the user says so.
6. When the user wants their own reply checked: say whether it is correct and what is missing, and give a shorter version in plain text.
