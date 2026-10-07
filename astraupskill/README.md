# w21 route lifecycle upskill

This lesson pack follows one administrative mutation in PulseGate (package name
`global-rate-limited-api-platform`, `package.json:2`) — changing a gateway route's status — through
permission checks, a scoped pre-read, lifecycle validation, a Prisma transaction, and error
translation. The accepted correction maps a Prisma `P2025` ("record to update not found") raised by
the status update to `AppError(404, "Route not found")`, while every other failure keeps its
identity and stays an operational error. Concurrent deletion is the motivating scenario; the error
code alone does not prove that a delete happened.

The affected code is `transitionRouteStatus` in
[gateway-route-service.ts](../src/services/admin/gateway-route-service.ts) (lines 75-115), reached
from `POST /api/admin/routes/[routeId]/status`
([route.ts](../src/app/api/admin/routes/[routeId]/status/route.ts)). The pre-fix service is kept in
[snapshots](snapshots/src/services/admin/gateway-route-service.ts); the only difference is the
`try`/`catch` at `gateway-route-service.ts:102-114` (13 lines added, 3 removed).

## What the app is

PulseGate is a single Next.js 15 app (`package.json:22`) with two very different halves:

| Half | Entry points | Core logic |
| --- | --- | --- |
| Admin control plane | `src/app/api/admin/**/route.ts`, server pages in `src/app/*/page.tsx` | `src/services/admin/*`, guarded by `withAdminAccess` (`src/lib/middleware/with-admin-access.ts:21-43`) |
| Live gateway | `src/app/api/gateway/[routeKey]/route.ts` (GET/POST/PUT/PATCH/DELETE) | `executeGatewayRequest` (`src/services/gateway/gateway-execution-service.ts:87-365`) |

Persistence is PostgreSQL through Prisma (`prisma/schema.prisma:5-8`). Eleven models cover users,
service memberships, upstream services and nodes, routes, rate-limit policies and counters, gateway
clients and their route entitlements, circuit-breaker state, and request logs.

## How to use this pack

1. Read [01-CODEBASE-MAP](01-CODEBASE-MAP.md) with the code open; every claim cites a line.
2. Read [02-CONCEPTS](02-CONCEPTS.md) for the ideas (scope vs id, provider vs domain errors,
   check-then-write).
3. Walk the patch in [03-WORKED-CHANGE](03-WORKED-CHANGE.md).
4. Read [04-TESTING-AND-DEBUGGING](04-TESTING-AND-DEBUGGING.md) to see what the tests prove and
   what they cannot.
5. Do [05-PRACTICE](05-PRACTICE.md) before opening [06-SOLUTIONS-AND-REVIEW](06-SOLUTIONS-AND-REVIEW.md).
6. Fill in the tables in [07-TRACE-LAB](07-TRACE-LAB.md).
7. [VERIFICATION](VERIFICATION.md) records what was actually executed and what was not.

## What you should be able to do afterwards

- Explain why the route id names a row but the actor's service scope decides whether that row
  can be addressed (`findAccessibleRouteById`, `src/repositories/gateway-route-repository.ts:61-74`).
- Classify every exit from `transitionRouteStatus` as 403, 404, 409, 400, mapped 404, or rethrown.
- Say why the fix does not make the read and the write atomic, and describe a conditional update
  that would.
- Find at least three defects in the wider codebase that this lesson does not fix (06 lists the
  ones found while preparing this pack, including a missing `await` that turns every thrown
  gateway error into a 500).

## Scope boundary

The fix leaves the legal transition table (`gateway-route-service.ts:27-32`), the scope predicate,
and the schema unchanged. It does not touch the live gateway path. Native Vitest, Prisma against a
real PostgreSQL database, and the Next.js HTTP layer were not executed for this lesson; see
VERIFICATION for the one command that was.
