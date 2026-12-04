---
name: write-pr-description
description: Draft or revise GitHub pull request titles and descriptions. Use when asked to write, improve, or update a PR body, including during PR creation; do not use for commit messages or code review.
---

# Write a PR Description

Write for a reviewer who has **never seen the failing case**: they do not know the table names, the benchmark, the plan, or the internal rule names. After reading, they should know what goes wrong, where in the code, how the change fixes it, and what evidence shows it works.

Ground the description in the actual change and the user's stated motivation. Preserve more specific user or repository conventions when they are provided; when the repository has a PR template (for example `.github/pull_request_template.md`), follow it. If the existing PR description has images or charts, keep them.

## Format

Use these bold sections, in this order. Each section is two to four short sentences, plus at most one code block or table.

```
**Problem**

<What the component does, in plain words, with a tiny generic example.>
<Where it goes wrong: the exact limit, branch or assumption, linked to the line.>

<Optional: one schematic before/after sketch in a code block.>

<The visible effect: which cases fail and how (out of memory, wrong rows, an error).>

**Fix**

<What changed, linked to the new code.> <What stays the same, and why any old
guard is kept.>

**Result**

<Where and how it was measured.>

| Case | Correct | <metric> | <metric> |
|---|---|---|---|
| ... | yes | before → after | before → after |

<Costs or side effects (for example slower planning), and anything not verified.>

<One short paragraph on tests: what the new test checks, which expected outputs
changed and why the new ones are right, which suites are unchanged.>
```

Leave out **Result** when nothing was measured; then say in **Fix** what was checked and what was not.

## Plain Language

- Explain each internal name (a rule, flag, operator or service) the first time, in plain words: "Calcite's rule `JOIN_PUSH_TRANSITIVE_PREDICATES` copies a filter across a join".
- In examples, use short meaningful names (`orders`, `customers`, `cust_id`), not single letters or `$1`, so the reader does not have to keep a mapping in mind. Name real benchmark queries, tables or customers only to say where the problem showed up.
- Show no plan dumps, log excerpts or stack traces. Reduce a plan to a few readable lines and label it schematic.
- Prefer one base example that develops from the old behavior into the new one, with **Before:** and **After:** lines, over several unrelated examples.
- Use short sentences and common words (CEFR B2). Bold only the few terms that carry the point.

## Ground It First

Before writing, trace the behavior through the changed code. Do not infer intermediate plans, values or runtime output from the final result alone. For a change that crosses layers, work out the full chain (input, internal representation, each boundary, the receiving side, the output) for yourself, then put in the body only the steps the reader needs to follow the fix, as a short schematic.

Every number in **Result** must come from a run, a log or a test you saw. Say plainly what was not run or not measured.

## Links

Link the line where the problem is and the code that fixes it. When updating an existing PR, link to the changed lines in the PR's Files view; if a stable link is not available, use an immutable head-commit line link. When no PR exists yet, use literal `file:line` references and replace them with links after the PR is created.

## Example

From e6data/e6-query-engine#2890 (shortened, names changed):

```
**Problem**

The planner can copy a filter across a join. For `orders JOIN customers ON
orders.cust_id = customers.cust_id WHERE orders.cust_id BETWEEN 1 AND 100`, it also
adds `customers.cust_id BETWEEN 1 AND 100`, so only the matching rows of `customers`
are read. Calcite's rule `JOIN_PUSH_TRANSITIVE_PREDICATES` does this, and we
run it with a fixed budget of **10 uses for the whole query** ([link]).

A query that repeats the same joins many times, for example in several `UNION ALL`
branches, needs more than 10 uses, so the last branches read the **whole table**:

    Before:  branches 1–4 read only customers with cust_id BETWEEN 1 AND 100
             branches 5–6 read all of customers       <- budget used up
    After:   all 6 branches read only the matching customers

In three benchmark queries the unfiltered table has about 400M rows, and the
executor runs out of memory.

**Fix**

The budget now grows with the query: `max(10, 2 × number of joins)` ([link]).
Queries with 5 joins or fewer keep the old budget of 10. A budget still exists, so
it still stops the endless loop it was added for.

**Result**

| Query | Rows match expected | Peak executor memory | Total time |
|---|---|---|---|
| 0744 | yes | 103.7 GB → 40.2 GB | 267 s → 224 s |
```

## Do Not Include

- detailed file-by-file changelogs;
- test instructions;
- long or exhaustive bullet lists;
- Markdown `#` headings (use bold text);
- AI attribution footers.
