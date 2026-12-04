---
name: verify-fix
description: Prove that a fix works on a real engine, before and after, with the same settings as the benchmark CI. Use when the user asks to verify, test or prove a fix or PR on their cluster (zeel-qs) or the local engine, or to check a PR build against the queries it should fix.
---

# Verify a Fix

Calling this skill is the user's request to run queries, but ask first before anything long or costly: a whole query set, starting the cluster, a deploy, or `apply_env` (it restarts services).

1. Pick the queries: a focused query that fails with the bucket's error (`query-lab` `get_focused_query`, or the min-repro skill), plus a few real queries from the dataset that are in the bucket. Not the whole set.
2. Before: run them on the current build and confirm they fail with the expected error. Say which build (commit) ran them.
3. Get the fixed build: the PR's published CI image when there is one, else a deploy of the branch through Query Lab. Use the benchmark's env (`use_benchmark_env`) so the settings match CI.
4. After: run the same queries, and compare result, row count and time.
5. Report a table: query | before | after | build. Say what was not checked (other parts, speed of other queries).
6. If you started the cluster, offer to stop it when you are done: it costs money.
