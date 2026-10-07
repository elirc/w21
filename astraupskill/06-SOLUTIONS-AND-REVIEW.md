# Solutions and review

## Level 1

| # | Status | Decided at | Update ran |
| --- | --- | --- | --- |
| 1 | 403 | wrapper, `with-admin-access.ts:26-28` (ANALYST lacks `routes:write`) | no |
| 2 | 404 | `gateway-route-service.ts:86-88` (scoped `findFirst` returns null) | no |
| 3 | 409 | `gateway-route-service.ts:92-94` (`PAUSED: ["ACTIVE"]`) | no |
| 4 | 404 | `gateway-route-service.ts:110-112` (mapped P2025) | yes, failed |
| 5 | 400 | `gateway-route-service.ts:96-98` | no |
| 6 | 400 | Zod, `admin-route-schemas.ts:43-45`, caught at `with-admin-access.ts:36-38` | no |

## Level 2

Concurrent delete: the row existed at read time; `update` throws an object with `code: "P2025"`;
line 110 matches; `AppError(404)` reaches the wrapper's `AppError` branch (line 32) -> 404.
Outage: the thrown value has no `P2025` code; line 113 rethrows it; the wrapper falls through to
line 40 -> 500 "Unexpected server error".

## Level 3

`updateMany({ where: { id: routeId, status: route.status }, data: { status: nextStatus } })`. If
`count === 0`, either the row was deleted or its status changed after the read. Returning 409
"route changed, reload" for both is acceptable; a follow-up read can split them into 404 vs 409.
New cases: count 0 -> 409; count 1 -> success returning a re-read row (updateMany does not return
the row); repository receives the expected status.

## Level 4

A plan is complete if it uses a disposable PostgreSQL database, creates a service, node, route with
one policy and a breaker row, wraps `findAccessibleRouteById` so it deletes the route after
returning it, asserts `AppError` 404, and drops the database. The VM test
(`tests/runtime-route-status.test.mjs`) simulates the code; it does not cover this.

## Level 5

Intended: 401 "Missing gateway credentials" (`gateway-execution-service.ts:112`). Actual: the
handler returns the un-awaited promise from inside `try` (`src/app/api/gateway/[routeKey]/route.ts:11`),
so the rejection bypasses the `catch` at lines 12-22 and Next.js treats it as an unhandled route
error (a 500), not the 401 JSON body. The log row with outcome `UNAUTHORIZED` is still written first
(lines 100-110), so metrics and client responses disagree.

## Level 6

Both requests run `findCounterByPolicyAndSubject` (line 73) and compute `refilledTokens >= 1`
(line 80) from the same stored `tokenCount` before either `upsertCounter` (line 83) commits. Both are
allowed; both write `remainingTokens` of roughly 0. Prisma's interactive transactions use the
database default isolation (READ COMMITTED on PostgreSQL), which does not prevent this lost update.
Fixes: an atomic `UPDATE ... SET token_count = token_count - 1 WHERE token_count >= 1`, row locking
(`SELECT ... FOR UPDATE` via raw SQL), SERIALIZABLE with retry, or Redis with a Lua script.

## Senior-review findings from preparing this pack

These were found by reading the code; none were executed.

1. **Gateway errors all become 500.** `src/app/api/gateway/[routeKey]/route.ts:11` —
   `return executeGatewayRequest(...)` without `await` inside `try`. Every `AppError` the service
   throws (404 line 93, 401 lines 112/132, 403 line 150, 400 lines 160/185, 503 lines 266/272 and
   via `assertCircuitAllowsRequest`, 502 line 363) escapes the handler's mapping. Only the 429 path
   works, because it *returns* a response (line 210). One-word fix: `return await`.
2. **Client credentials forwarded upstream.** `src/services/gateway/upstream-proxy-service.ts:26`
   passes the inbound `Headers` object unchanged, including `x-api-key` and `x-client-key`, so every
   upstream node receives the client's plaintext API key. Strip hop-by-hop and credential headers.
3. **Rate-limit lost updates.** `src/services/gateway/rate-limit-service.ts:30-61` and `:71-98` read
   then upsert; concurrent requests under-enforce (Level 6). Separately, policies run sequentially
   (lines 118-135), so a request rejected by the second policy has already consumed from the first.
4. **Circuit counts from a stale snapshot.** `recordCircuitFailure` computes
   `route.circuitBreaker.failureCount + 1` from the row loaded at request start
   (`circuit-breaker-service.ts:60`), so N concurrent failures can record 1. The half-open probe gate
   (`gateway-execution-service.ts:258-261`) is also check-then-set: two concurrent requests can both
   see `halfOpenProbeUsed === false` and both reach the upstream.
5. **Unauthenticated routes are unlimited.** Rate limiting runs only `if (client)`
   (`gateway-execution-service.ts:188`), and caching requires a client (line 276). A route created
   with `requiresAuth: false` has no throttling at all.
6. **API key hash returned to the browser.** `issueGatewayClient` returns the full `client` row
   (`src/services/admin/gateway-client-service.ts:65-75`); `createGatewayClient` does not `select`
   away `apiKeyHash` (`src/repositories/gateway-client-repository.ts:74-90`), so the POST
   `/api/admin/clients` response includes the hash.
7. **Weight is ignored.** `selectRoundRobinNode` (`src/services/gateway/load-balancer-service.ts:17-28`)
   is plain round-robin even though nodes carry `weight` (`prisma/schema.prisma:111`) and are
   ordered by it (`src/repositories/upstream-service-repository.ts:117`). The cursor is also
   per-process memory.
8. **Unlogged rejections.** Invalid JSON (line 160), missing breaker row (227), and no active nodes
   (266, 272) throw without `logGatewayOutcome`, so the metrics pages under-count failures.
9. **Unscoped user list.** `src/app/clients/page.tsx:11` calls `listUsers()` with no scope, so an
   ANALYST viewing the clients page loads every admin user's email and role.

## Review rubric for the P2025 patch

Accept if: exact `P2025` match; unrelated errors rethrown by identity; permission and scope checks
still precede the write; lifecycle invariants unchanged; the limits section is truthful. Reject: a
broad catch, matching on `error.message`, or claiming the VM double proves Prisma behaviour.
