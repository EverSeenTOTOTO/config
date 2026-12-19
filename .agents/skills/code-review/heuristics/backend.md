# Heuristics · backend

The lead's list for server code: endpoints, services, jobs, config. Not style — if the feature works and nothing here fires, it is good code. Each item is the smell, then the question to ask. Report only what the diff actually shows.

- **Swallowed errors** — an empty `catch`, a log-and-continue on a write path, errors folded into a 200. Who finds out, and when?
- **Leaked internals** — stack traces, SQL, or secrets in a client-facing error. What does the user see?
- **No timeout** — an outbound HTTP, DB, or Redis call with no timeout or the client default. What happens when the dependency hangs?
- **Unvalidated input on a boundary** — a page size without a cap, a number without a range, a string into SQL or a shell. What is the worst value?
- **Unbounded memory** — an ever-growing map, a buffer with no limit, a result set loaded whole. What stops it?
- **Time assumptions** — local time where UTC is meant; two `now()` calls compared; dates without a timezone. What happens across a DST change or a server in another zone?
- **Hardcoded environment** — a URL, key, or flag value in code rather than config; a new flag that defaults to on. Does this work on the next environment?
- **Silent hot path** — a new endpoint, job, or payment path with no log line and no metric. How would we know it broke?
