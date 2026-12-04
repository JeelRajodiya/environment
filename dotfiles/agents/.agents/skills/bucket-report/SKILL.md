---
name: bucket-report
description: Report benchmark failures as tables of error buckets and causes, with counts, share, owner and fix status, or as before/after pass rates, using the Query Lab MCP. Use when the user asks for error buckets, causes, row-count or out-of-memory breakdowns, what is left to fix, whether a run includes a fix, or pass-rate numbers for a benchmark run or part.
---

# Benchmark Bucket Report

Read-only. Do not run queries, start clusters or trigger CI runs for this.

## Find the data

1. Call the `query-lab` tools `status` and `current_view` to learn which query set, reference run and status run are in view. Use the runs the user named; otherwise the latest whole CI run of each part. Name the runs you used: set, run number, branch, commit, date.
2. Use `list_buckets` (buckets, and sub-buckets by cause), `get_result` (one query's error and cause), `list_ci_runs` and `bucket_history`. If the MCP is not there, read the CI run summaries (`get_ci_run_files`, or `run_summary.md` on S3) and say so.

## The table

Sorted by query count, high to low:

| Bucket or cause | Owner | Queries | % of set | Status |
|---|---|---|---|---|

- Owner: planner, Calcite, executor, transport or benchmark baseline. Mark a guess as a guess.
- Status: fixed (fix PR merged and the latest run passes), merged but still failing, open PR (link), no PR.
- Apply the user's filter exactly, for example "executor errors, not fixed". End with a total row.
- Add a row for queries that never ran, with the reason (cut run, expired AWS login, watchdog, hang).

## Does this run include the fix?

For each fix PR, get the merge commit and time with `gh pr view <pr> --json mergeCommit,mergedAt`, and the run's commit from the run. Check with `git merge-base --is-ancestor <merge-commit> <run-commit>`. Then say which buckets should be gone in that run, which still fail with the same error, and how many queries should pass in the next run once the open PRs merge.

## Pass rate before and after

| Part | Before | Now | % now | Jump |
|---|---|---|---|---|

Use CI runs only, not the user's own cluster. Mark parts where not every fix PR was merged before the run. End with one total row. When it is for standup, give it as plain text.
