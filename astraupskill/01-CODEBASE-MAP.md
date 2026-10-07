# Codebase map

Read this with the files open. Line numbers refer to the current tree.

## 1. The status-change path, hop by hop

| # | Hop | File:line | What happens |
| --- | --- | --- | --- |
| 1 | UI button | `src/components/forms/route-status-control.tsx:16-21` | Renders ACTIVE / PAUSED / DEGRADED buttons (never DRAFT); click calls `mutation.mutate(status)`. |
| 2 | Hook | `src/hooks/use-transition-route.ts:12-19` | `fetchJson` POSTs `{ status }` to `/api/admin/routes/${routeId}/status`; on success `router.refresh()` re-renders the server page. |
| 3 | Wrapper | `src/lib/middleware/with-admin-access.ts:22-30` | `requireCurrentAdmin()` first, then `roleHasCapability(actor.role, "routes:write")`; a miss returns 403 without calling the handler. |
| 4 | Actor | `src/services/auth/auth-service.ts:48-72` | Verifies the signed cookie, re-reads the user from the database, rebuilds service scope on every request. |
| 5 | Handler | `src/app/api/admin/routes/[routeId]/status/route.ts:9-15` | Takes the route id from the URL path (`split("/").at(-2)`, line 10), parses the body with `routeStatusTransitionSchema` (line 12). |
| 6 | Service gate | `src/services/admin/gateway-route-service.ts:80-82` | Second role check (`canManageRoutes`) — defence in depth if a future caller skips the wrapper. |
| 7 | Scoped read | `gateway-route-service.ts:84-88` -> `src/repositories/gateway-route-repository.ts:61-74` | `findFirst({ id, ...scopedRouteWhere(scope) })`. A route in another team's service is indistinguishable from a missing one: both 404. |
| 8 | Transition rule | `gateway-route-service.ts:90-94` | `allowedTransitions[route.status]` (table at lines 27-32); illegal target -> 409. |
| 9 | Invariant | `gateway-route-service.ts:96-98` | Moving to ACTIVE with zero policies -> 400. |
| 10 | Write | `gateway-route-service.ts:102-105` -> `gateway-route-repository.ts:122-131` | `gatewayRoute.update({ where: { id } })` inside `prisma.$transaction`. |
| 11 | Translation | `gateway-route-service.ts:106-114` | Only an object with `code === "P2025"` becomes `AppError(404)`; anything else is rethrown unchanged. |
| 12 | HTTP shape | `with-admin-access.ts:31-41` -> `src/lib/http/api-response.ts:7-17` | `AppError` -> `{ error: { message, details } }` with its status; `ZodError` -> 400; anything else -> 500 "Unexpected server error". |

Note the ordering in hop 5: the request body is parsed only after the wrapper has authenticated and
authorised the caller (hop 3), because parsing happens inside the handler the wrapper calls.

## 2. Why the fix sits where it does

The scoped read (hop 7) and the write (hop 10) are two separate statements. Between them another
operator can delete the route; Prisma's `update` throws `P2025` when its `where` matches no row.
Before the fix that error escaped to hop 12 and became a generic 500. The `try` wraps only the
transaction (lines 102-105), so a `P2025` can only come from the single `update` inside it — that
is what makes the 404 classification honest. The 409 and 400 checks run earlier on the pre-read
snapshot and are not re-checked at write time (see 02, "check-then-write").

## 3. The rest of the system, for orientation

**Admin auth stack.** `src/lib/auth/session.ts` signs a base64url JSON payload with HMAC-SHA256
(`sign`, lines 26-28) and checks the signature with `timingSafeEqual` (lines 48-53) and expiry
(line 57). Passwords and gateway API keys share `scrypt` with a random 16-byte salt
(`src/lib/auth/password.ts:6-23`). Capabilities live in one table, `ROLE_CAPABILITIES`
(`src/lib/auth/permissions.ts:13-32`): ANALYST has only read capabilities; OPERATIONS_ENGINEER lacks
only `clients:write`.

**Service scope.** `buildAdminAccessScope` (`src/lib/auth/access-scope.ts:21-39`) returns `null`
("all services") only for PLATFORM_ADMIN; every other role gets a concrete array, possibly empty.
Each repository turns that into a `where` filter (`scopedRouteWhere`,
`gateway-route-repository.ts:19-29`; `scopedServiceWhere`,
`src/repositories/upstream-service-repository.ts:20-30`; `scopedClientWhere`,
`src/repositories/gateway-client-repository.ts:17-33`).

**Live gateway.** `executeGatewayRequest` (`src/services/gateway/gateway-execution-service.ts`)
runs in this order: route lookup by key + method + status ACTIVE/DEGRADED (lines 90-94, query at
`gateway-route-repository.ts:133-153`); credential headers (96-113); client lookup and scrypt verify
(115-133); scope overlap, 403 (135-151); body parse and contract validation (153-186); rate limits,
only when a client exists (188-224); circuit breaker (226-261); node selection (263-273); cache
(275-304); proxy (306-345); failure path (346-364). Most rejections write a `GatewayRequestLog` row
via `logGatewayOutcome` (57-85) before throwing.

**Tests.** Four Vitest files (`src/lib/middleware/with-admin-access.test.ts`,
`src/lib/validation/admin-route-schemas.test.ts`, `src/services/admin/gateway-route-service.test.ts`,
`src/repositories/upstream-service-repository.test.ts`) and one dependency-free
Node test, `tests/runtime-route-status.test.mjs`, which loads the real service source through
`tests/helpers/load-typescript.mjs`.

## Exercise

**Goal:** prove to yourself that scope, not the id, gates access.
**Check:** in `gateway-route-repository.ts:61-74`, point to the exact spread that adds the
`serviceId: { in: [...] }` filter, and state what `findFirst` returns for a valid id in a service
the actor is not a member of (answer: `null`, which `gateway-route-service.ts:86-88` turns into 404).
