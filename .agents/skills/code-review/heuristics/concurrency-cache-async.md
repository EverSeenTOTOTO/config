# Heuristics · concurrency, cache, async

The lead's list for anything shared in time: caches, locks, queues, jobs, retries. Not style — if the feature works and nothing here fires, it is good code. Each item is the smell, then the question to ask. Report only what the diff actually shows.

- **Stale cache** — a write to the DB without invalidating the cache key that serves it, or invalidating far too broadly. Which readers see the old value, for how long?
- **Cache stampede** — a hot key rebuilt on every miss with no lock or single-flight. What happens when it expires under load?
- **Unprotected shared state** — a distributed lock without expiry or without release in `finally`; a lock held across IO. What if the holder dies?
- **At-least-once consumers** — a message handler with no idempotency key; a retry with no backoff or cap; a dead letter nobody reads. What happens when the same message lands twice — or twenty times?
- **Publish ordering** — an event sent inside the transaction, or a commit that can happen without its event. Can the consumer see the effect before the commit, or never?
- **Non-idempotent retry** — retrying a POST that creates. Does the retry double-charge?
- **Overlapping schedules** — a cron or timer whose previous run can still be going when the next starts. What stops two runs from processing the same batch?
