---
name: agent-brief
description: Write a self-contained prompt or bug report that another agent or person can act on without this conversation. Use when the user asks for a prompt, brief or bug report for another agent, for the planner or Calcite side, or for a colleague.
---

# Agent Brief

Write it as one block the user can copy. Do not send it anywhere.

In this order:

1. Goal: one sentence on what done looks like.
2. Background: the least context needed, with jargon explained.
3. Evidence: the failing query or test, the error, and file:line or links that prove the cause.
4. Decision: the chosen approach and why, and the options ruled out and why.
5. Where: repository, component, branch, submodule path, and the build and install order when several repositories change.
6. Checks: the commands that show it works (tests, a query and its expected result).
7. Limits: what not to touch (forked DataFusion or Arrow, generated files), and to ask before running anything long or costly.

Keep it short enough to read in two minutes.
