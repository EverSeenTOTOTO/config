# Heuristics · permissions (权限控制)

Access control is where the worst incidents come from: two users sharing state, a hidden button that still works, a grant that never expires. Read this for every diff that touches an endpoint, a query, a cache key, a session, a code, a notification, a job, or anything with a role attached. Each item is the smell, then the question to ask. Report only what the diff actually shows.

## 越权 — "A saw B's data"

- **Unscoped reads** — a lookup by id with no caller filter: `find(id)` where the rule is "own or permitted". If I change the id in the URL, whose data comes back?
- **Client-decided scope** — a list or search endpoint whose user / tenant filter comes from a request parameter instead of the session. Who decides the scope — the session, or whoever calls?
- **Cache keys without identity** — a key built from the business id but not from the user or tenant who asked. Which two users would share this key?
- **One-time codes bound to the wrong thing** — an invite, verification or reset code stored, compared, or rate-limited under a key that does not bind the target (phone, email) and the purpose (login vs. reset vs. payment) — or compared against the current session's code instead of the target's. Whose code is being compared, and for what purpose?
- **Shared mutable "current context"** — a singleton, module-level variable, or thread-local holding the current user, request, or tenant; not reset between requests in a pool; a global mutated per request under concurrency. What happens with two requests at once?
- **Background work with a drifting identity** — a job or queue message that carries no actor while the consumer reads "current user" (empty, or the enqueuer's); or enqueued with a stale identity. Whose identity does this run as?
- **Identity change on the client** — logout or account switch without clearing the query cache, stores, or persisted state. What does the next user on this device see?
- **Notifications to the wrong party** — a message, push, or email whose recipient is resolved from a shared or stale context instead of from the record being acted on. Who receives this — and who was supposed to?

## The rest of access control

- **Logged in ≠ authorized** — an endpoint that checks the session and nothing else. Authentication answers who; where is the check for whether they may?
- **Enforced only in the UI** — a hidden or disabled button with the API still accepting the call. What happens with curl?
- **Role names instead of permissions** — `role === 'admin'` scattered through the code; a new role means a sweep of every check. What is the capability being gated, and is it checked in one place?
- **Action checked, object not** — "can edit coupons" passes, but is it *this* coupon — own or someone else's, this tenant, this status? Or the reverse: ownership checked, action not.
- **Bulk paths skipping the per-object check** — the single-item endpoint verifies ownership; the batch update, export, or nested route doesn't. Which sibling endpoints forgot?
- **Default-allow on failure** — a permission lookup that throws or times out and falls through to allow. What does the error path grant?
- **Stale grants** — roles baked into a long-lived token, permissions cached for the session; a revoked admin stays admin until re-login. How long after revocation does the old access work?
- **Sensitive changes without re-auth** — changing email, password, phone binding, or permissions on a session alone. What stops a stolen session from taking over the account?
- **Mass assignment** — a user or record updated from the request body wholesale, so `role`, `isAdmin`, or `tenantId` can be posted. Which fields does the client get to set?
- **Internal and impersonation endpoints** — "act as user", admin APIs, or service-to-service routes reachable without a network or auth boundary of their own. Who can reach this, and is it logged?
- **Unaudited privileged actions** — granting a role, exporting data, impersonating, changing a permission with no audit line. After the fact, who did what?
