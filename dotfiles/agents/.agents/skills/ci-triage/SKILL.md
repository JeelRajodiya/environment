---
name: ci-triage
description: Find why a GitHub Actions run, a PR's checks or main's regression failed, and whether the PR caused it. Use when the user pastes a run, job or PR checks URL, or asks why CI, a regression, lint or a test failed, or after whose change main started failing.
---

# CI Triage

Diagnose first. Do not change code, rerun jobs or push until the user says so.

1. Read the run with `gh`, never a web fetch (the repositories are private): `gh run view <run> --json name,headBranch,headSha,event,createdAt,conclusion,jobs` and `gh run view <run> --log-failed`. For a PR, list its checks with `gh pr checks <pr>`. Search long logs with `rg` for `error|panic|FAILED|Exception`.
2. Find the first real error, not the last line or a failure that follows from it. Quote it in one or two lines.
3. Decide where it comes from, with evidence:
   - **The PR**: the failing test or code path is in the PR diff (`gh pr diff <pr>`), directly or through a rule or function the PR changes.
   - **Main**: the same job also fails on main or on other PRs (`gh run list --workflow <workflow> --branch main`). For a main regression, find the last green and the first red run, list the commits between them (`git log --oneline <green-sha>..<red-sha>`), and name the first bad commit, its PR and its author.
   - **Infra or flaky**: image not published yet, runner out of disk or memory, timeout, expired AWS login, network. Show why (the same commit passed on a rerun, the error text).
4. Give the narrowest command that reproduces it locally: one test, one file, one lint check.
5. Report the error, where it comes from, the local command and a fix plan. Say how sure you are and what you did not check.
6. Only when the user asks: rerun the failed jobs (`gh run rerun <run> --failed`), fix it on the PR branch, or open a fix PR from the latest `origin/main`.
