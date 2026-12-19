# Heuristics · frontend state

The lead's list for client code: components, hooks, stores, data fetching. Not style — if the feature works and nothing here fires, it is good code. Each item is the smell, then the question to ask. Report only what the diff actually shows.

- **Server state copied into client state** — API data set into `useState` and synced by hand instead of living in the query cache. Who updates this when the data changes elsewhere?
- **Missing invalidation** — a mutation that does not invalidate the queries it affects; an optimistic update with no rollback on failure. What does the user see after submit — stale data?
- **Derived state stored** — a value computed from props or other state kept in its own `useState`, or two states synced through an effect. Can they disagree? Derive it.
- **Boolean explosion** — `isLoading`, `isError`, `isSuccess` as separate booleans. Which combinations are impossible? Make it one status.
- **Stale response race** — a fetch whose result is set regardless of whether the request is still current; no abort, no key match. What happens on quick filter switches?
- **Duplicated source of truth** — the same data held in several components, or in a global store but used in one. Where is it owned? Lift it, or sink it.
- **Double submit** — a submit handler with no pending state; the button stays clickable. What does a double click produce?
- **List identity** — `key={index}` on a list that reorders or deletes. Which item does the state belong to after a delete?
- **Missing UI states** — a data-driven view with no empty, error, or no-permission branch. What renders at zero rows, and on a 500?
- **Effects as glue** — an effect that syncs state, subscribes without cleanup, or runs every render because of a fresh object in its deps. Is this a derived value, or a subscription that needs a cleanup?
