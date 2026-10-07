# Practice

Work with the code open. Answers are in 06; attempt each level first.

## Level 1 — classify outcomes

**Goal:** predict status and whether `updateGatewayRouteStatus` runs.
For each case, use `src/services/admin/gateway-route-service.ts:75-115` and
`src/lib/auth/permissions.ts:13-32`:

1. ANALYST asks DRAFT -> ACTIVE.
2. OPERATIONS_ENGINEER, route in a service they are not a member of.
3. OPERATIONS_ENGINEER, own route, PAUSED -> DEGRADED.
4. PLATFORM_ADMIN, DRAFT -> ACTIVE, route has one policy, row deleted just before the update.
5. PLATFORM_ADMIN, DEGRADED -> ACTIVE, route has zero policies.
6. PLATFORM_ADMIN sends `{ "status": "ARCHIVED" }`.

**Check:** a six-row table: status code, line that decides it, update ran yes/no.

## Level 2 — two traces

**Goal:** explain where a stale assumption becomes a 404, and why an outage does not.
Trace a concurrent delete between the pre-read (line 84) and the update (line 104). Then trace a
connection failure at the same point.
**Check:** for each, name the value thrown by the transaction, the branch taken at line 110, and the
final HTTP status after `src/lib/middleware/with-admin-access.ts:31-41`.

## Level 3 — close the check-then-write gap

**Goal:** design a conditional update.
Propose a repository function that updates only when the stored status still equals the status you
validated. Use Prisma's `updateMany({ where: { id, status: expected }, data })`, which returns a
count instead of throwing.
**Check:** state the response for `count === 0` (and how you would distinguish "deleted" from
"status changed" — a second read, or accept one 409 for both), and list the new test cases needed in
`tests/runtime-route-status.test.mjs` style.

## Level 4 — a real-database test plan

**Goal:** prove the P2025 mapping against PostgreSQL, not a stub.
Design a test that seeds a route, calls `transitionRouteStatus` with a repository wrapper that
deletes the route between the pre-read and the update, and asserts a 404 `AppError`.
**Check:** your plan names the database setup (`prisma/schema.prisma` + `prisma/seed.ts` or a
fixture), the injection point for the delete, cleanup, and explicitly says the existing VM test does
not cover it.

## Level 5 — review the gateway handler

**Goal:** apply this lesson's `return await` rule elsewhere.
Read `src/app/api/gateway/[routeKey]/route.ts:8-23` and
`src/services/gateway/gateway-execution-service.ts:92-113`.
**Check:** for a request with no `x-client-key` header to a `requiresAuth` route, write down the
status the code intends (401, line 112) and the status the handler actually produces, with the
reason.

## Level 6 — find a race on the hot path

**Goal:** spot check-then-write outside the admin code.
Read `src/services/gateway/rate-limit-service.ts:70-99` (token bucket).
**Check:** describe two concurrent requests for the same subject with one token left, show which
lines both execute before either upsert lands, and state how many requests are allowed.

Record every answer in a table: actor, visible route, expected transition, repository call, thrown
value, outward response. Do not replace the provider-code check with message matching — Prisma
messages are not a stable contract.
