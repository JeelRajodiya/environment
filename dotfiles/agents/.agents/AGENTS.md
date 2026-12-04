# Tool usages

- instead of `grep` prefer using `rg` (ripgrep) for searching through codebases, as it is faster and more efficient.

# Git Conventions

## Commits

- Never include an AI agent as coauthor in the commit message

## Branches and pushing

- New work in a team repository starts on a new branch from the latest `origin/main`. Personal repositories (dotfiles, e6-scripts) take commits on their current branch.
- "commit n push" means commit and push now, without asking again. Pull before you push, and after the push check that the remote branch has the commit.

# General

## Response

Answer directly and concisely. Answer what is asked only. Use CEFR-B2 as the text style for your responses.

- Answer every question in the message, in the shape the user asked for (one line, a table, bullets). Add no caveats, options or suggestions that were not asked for.
- When you explain something, assume no context. Use plain words and explain each jargon word the first time. Build it up step by step: background, a small concrete example with real values, what goes wrong, the fix. Add a diagram or a table when it shows flow or data. Do not go into internals that were not asked about.
- Use readable names in examples and SQL (`orders`, `customer_id`), never `$1`, `a` or `t1`.
- Show a list of items with counts as a table, sorted from high to low.
- Give links: GitHub links for PRs, runs, commits and lines of code, and full paths for local files.
- For a bug, say which component owns it (in e6: planner, Calcite, executor, or the benchmark itself).
- State only what you checked: read the code, docs, source or logs first. Say what is verified and what is not. Never present a guess as a fact.
- For a design choice, give the options with pros and cons and your pick, then wait for the user to choose.
- Text for other people (Slack, Jira, standup, review comments) is plain and short: no em dashes, no bold or italic, no code block unless it is code, no AI-sounding words. PR descriptions follow the write-pr-description skill.

## Work

- Change only what was asked. Do not touch unrelated files (`.gitignore`, submodule pointers, lockfiles, generated files, docs) unless the change needs them. In the summary, list anything you removed or renamed, and why.
- Do not run engine queries, full builds, whole benchmark sets, cluster actions or CI triggers unless asked; give the command instead. Do run the narrow checks for changed code (the tests of the changed crate or module, format, lint) before you say it is done.
- Fix the cause at the right layer. No band-aid fixes and no hardcoding for one case. Before you write new code, find the closest existing code that does the same thing and follow it; reuse helpers. Keep to DRY and YAGNI.
- Tests: few and with no overlap. Shared setup goes in one helper. Cover NULL and edge cases.
- Comments: few and short, only where the code is not obvious. No markdown in comments. Do not add a comment where code was removed. Do not delete existing comments unless asked.
- On long tasks, say what you are doing now and what is left.

## Code Investigation section

When asked to trace call chains, dependencies, or code flow, respond with literal file:line references in order. Do not substitute a high-level conceptual summary unless explicitly asked.
# graphify
- **graphify** (`~/.claude/skills/graphify/SKILL.md`) - any input to knowledge graph. Trigger: `/graphify`
When the user types `/graphify`, use the installed graphify skill or instructions before doing anything else.
