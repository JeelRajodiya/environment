---
name: status-update
description: Draft a standup update, a Slack message or a short status note from real data (merged PRs, CI runs, pass rates). Use when the user asks for a standup line, a Slack message, a one-liner about a change, a list of merged PRs, or before/after numbers.
---

# Status Update

Draft only. The user sends it.

1. Get the facts, do not recall them. Merged PRs: `gh pr list --state merged --author <user> --search "merged:>=<date>" --json number,title,url,mergedAt,additions,deletions`. Pass rates: the bucket-report skill.
2. Write plain text to paste: one short paragraph of a few lines, or short bullets when the user asks for a list. No code block, no bold or italic, no em dashes, no emoji, no AI words (delve, leverage, robust, seamless).
3. Say what changed and its effect in numbers (queries fixed, pass-rate jump). Put each PR's link on its name.
4. A one-liner is one sentence. A "notes to self" draft is for the user only.
5. A pass-rate table uses CI runs only: Part | Before | Now | % | Jump, with one total row.
