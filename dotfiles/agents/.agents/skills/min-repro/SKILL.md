---
name: min-repro
description: Write the smallest SQL query that reproduces a bug, wrong result or error, with readable names. Use when the user asks for a minimal, focused or small query, a query to test or reproduce something, or a query to run on both e6 and Databricks.
---

# Minimal Repro Query

Give the query. Do not run it unless the user asks: they usually run it themselves.

1. Find what triggers the bug (the operator, function, planner rule or data shape) by reading the code or the failing plan. Do not guess.
2. Prefer a query without tables, with inline data in `VALUES` or a `WITH` block. If real tables are needed, use the smallest ones (the `tpcds_1` tables), check first that the columns exist and have the types you need, and write unqualified table names unless told otherwise.
3. Remove every clause that is not needed to show the bug.
4. Use meaningful names (`orders`, `customer_id`, `amount`), never `t1`, `a` or `$1`.
5. Add edge-case rows only when they matter: NULL, empty, negative, overflow, duplicate keys.
6. Under the query, say in one or two lines: the correct result, what e6 returns instead (or the error), and which component is at fault (planner, Calcite, executor) if you know it.
7. When the user wants to compare with Databricks, also give a Databricks version, and label each case so pasted results can be matched row by row.
8. When asked, show the wrong and the correct plan side by side and mark the difference.
