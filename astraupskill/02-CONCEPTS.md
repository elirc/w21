# Concepts

## 1. Identity has two dimensions

A route id identifies a row; the actor's service scope decides whether the actor may address that
row. `findAccessibleRouteById` (`src/repositories/gateway-route-repository.ts:61-74`) combines both
in one `where`, so "exists but not yours" and "does not exist" collapse into the same `null` and the
same 404 (`src/services/admin/gateway-route-service.ts:86-88`). That is deliberate: a 403 for
out-of-scope ids would confirm to a probing user that the id exists.

The scope itself is built per request (`src/services/auth/auth-service.ts:61`) from
`ServiceMembership` rows (`src/repositories/service-membership-repository.ts:13-20`). Only
PLATFORM_ADMIN gets `null`; the comment at `src/lib/auth/access-scope.ts:32-33` explains why a
restricted user with no memberships must get `[]`, not `null` — every `scoped*Where` helper treats
`null` as "no filter".

## 2. Provider errors vs domain errors

`P2025` is Prisma's code for "an operation required a record that was not found". It describes the
storage call. `AppError(404, "Route not found")` (`src/lib/errors.ts:1-10`) describes the service
contract. Translating one into the other is only honest where the code can have exactly one meaning.
Inside `transitionRouteStatus` the transaction callback contains one statement,
`updateGatewayRouteStatus` (`gateway-route-repository.ts:122-131`), so a `P2025` can only mean "the
route row was gone at update time".

If someone later adds a second write to the same transaction (say, an audit row referencing another
record), a transaction-wide `P2025` catch could mislabel that record's absence as a missing route.
That change must revisit the classification boundary.

The guard checks shape, not class: `error && typeof error === "object" && "code" in error &&
error.code === "P2025"` (`gateway-route-service.ts:110`). That keeps the service free of a Prisma
runtime import and makes it safe against thrown `null` or strings, which the runtime test exercises
(`tests/runtime-route-status.test.mjs:25-29`).

## 3. Narrow classification

Mapping every exception to 404 would hide outages, connection failures and schema drift behind a
"not found". The service keeps four distinct outcomes before the write and one mapped outcome at
the write:

| Outcome | Raised at | Write attempted? |
| --- | --- | --- |
| 403 role refusal | `gateway-route-service.ts:80-82` | no (also no read) |
| 404 not in scope / missing | `gateway-route-service.ts:86-88` | no |
| 409 illegal transition | `gateway-route-service.ts:92-94` | no |
| 400 ACTIVE without policies | `gateway-route-service.ts:96-98` | no |
| 404 mapped P2025 | `gateway-route-service.ts:110-112` | yes, it failed |
| anything else | `gateway-route-service.ts:113` | yes, rethrown -> 500 in the wrapper |

## 4. Check-then-write is not atomic

The transaction protects the update statement; it does not make the earlier read and the later
write serialisable. Two operators can both read `ACTIVE`; one moves it to PAUSED, the other to
DEGRADED. Both pass the check (`ACTIVE: ["PAUSED", "DEGRADED"]`, line 29), both updates succeed, and
the row may end up having gone PAUSED -> DEGRADED, which the table forbids (`PAUSED: ["ACTIVE"]`,
line 30). The same gap applies to the policy invariant: a policy deleted after line 96 is not
noticed. A conditional update (`where: { id, status: expected }`, then treat zero affected rows as
409) or a version column would close it; both are outside this lesson.

## 5. The same patterns elsewhere in the code

- **Second state machine.** The circuit breaker (`src/services/gateway/circuit-breaker-service.ts`)
  moves CLOSED -> OPEN when `failureCount + 1 >= circuitFailureThreshold` or on any failure while
  HALF_OPEN (lines 60-62), OPEN -> HALF_OPEN when `nextRetryAt` has passed
  (`gateway-execution-service.ts:230-234`), and back to CLOSED on any upstream status below 500
  (`circuit-breaker-service.ts:37-49`, called at `gateway-execution-service.ts:317-321`). It has the
  same check-then-write gap: the failure count written at line 67 is computed from the snapshot
  loaded at the start of the request.
- **Two rate-limit algorithms.** Sliding window weights the previous window's count by the unexpired
  fraction (`src/services/gateway/rate-limit-service.ts:47-50`); token bucket refills
  `elapsedSeconds * refillRate` up to capacity (lines 74-81). Both read then upsert inside a
  transaction at the default isolation level, so concurrent requests can read the same counter.
- **One-time secrets.** `issueGatewayClient` generates `gway_` + 24 random bytes
  (`src/services/admin/gateway-client-service.ts:27-29`), stores only the scrypt hash (line 68), and
  returns the plaintext once (lines 72-75).

## Exercise

**Goal:** separate errors raised before the write from errors raised by the write.
**Check:** for each row of the table in section 3, name the test case in
`tests/runtime-route-status.test.mjs` that covers it (lines 21-43), then name the layer that none
of them exercises (answer: a real Prisma transaction — `$transaction` is a stub at line 14).
