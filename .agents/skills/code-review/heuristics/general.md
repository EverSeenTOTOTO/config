# Heuristics · general

The lead's list for every diff, whatever the layer. Not style — if the feature works and nothing here fires, it is good code. Each item is the smell, then the question to ask. Report only what the diff actually shows.

- **Debug residue** — `console.log`, `debugger`, commented-out code, a TODO with no owner. Is this meant to ship?
- **The third copy** — the same logic pasted a third time instead of extracted. When it changes, how many places?
- **New dependency** — a package for something the codebase or stdlib already does; on the frontend, its bundle cost. Worth the supply-chain and upgrade surface?
- **Logging in a loop** — a log line per item at info level. What does that do to log volume at scale?
- **Sensitive data in logs** — tokens, phone numbers, IDs in a log line. Who can read this log?
