# Heuristics · SQL and data

The lead's list for anything that touches a database: queries, writes, migrations. Not style — if the feature works and nothing here fires, it is good code. Each item is the smell, then the question to ask. Report only what the diff actually shows.

- **A query without an index behind it** — new `WHERE` / `ORDER BY` / `JOIN` columns: does an index cover them, in that order? A diff that adds a query but no index, with none in the data model, is a finding.
- **Index-defeating predicates** — leading wildcard `LIKE '%x%'`, functions on columns (`DATE(created_at) = …`), implicit casts (string vs int). Can this use an index at all?
- **N+1** — a query inside a loop, or an ORM relation access inside `map`. How many queries for a page of 50?
- **Unbounded reads** — a list without `LIMIT`, deep `OFFSET` pagination, `COUNT(*)` on a large table per request, a whole table loaded into memory. What happens at 100× the rows?
- **Wide rows on hot paths** — `SELECT *` where three columns are used. Is the row width the cost?
- **Row-by-row writes** — inserts or updates in a loop; a big transaction holding locks while it loops. Batch or chunk?
- **Migration hazards** — a new NOT NULL column without a default, an index on a large table without `CONCURRENTLY`, a column dropped or renamed in one step. Does this lock or break the live table?
- **Transaction scope** — multiple writes with no transaction; an HTTP call inside one. What is the failure state, and how long are locks held?
- **Check-then-act writes** — `SELECT` then `INSERT` / `UPDATE` with no unique constraint, lock or version. What happens when two requests pass the check together?
- **Read-modify-write** — `x = obj.n; obj.n = x + 1; save()` instead of `SET n = n + 1`. Is the increment atomic?
