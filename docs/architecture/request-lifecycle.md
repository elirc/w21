# Request Lifecycle

Request: Admin creates an upstream service
1. `src/app/api/admin/services/route.ts:14` — `POST` is the function returned by `withAdminAccess("services:write", ...)`, so the wrapper runs first.
2. `src/lib/middleware/with-admin-access.ts:24-28` — `requireCurrentAdmin()` resolves the actor, then `roleHasCapability()` checks `services:write`.
3. `src/services/auth/auth-service.ts:48-72` — `requireCurrentAdmin()` verifies the signed cookie, reloads the user, and rebuilds service scope.
4. `src/app/api/admin/services/route.ts:15-16` — only now does the handler read JSON and validate it with `createServiceSchema` (`src/lib/validation/admin-service-schemas.ts:11-17`).
5. `src/services/admin/upstream-service-service.ts:51-57` — `createService()` re-checks `canManageService()` and opens a transaction.
6. `src/repositories/upstream-service-repository.ts:72-102` — `createUpstreamService()` writes the service row and nested upstream nodes.
7. Returns `201` with the created service and node payload (`route.ts:18`).

Request: Gateway client calls a live route
1. `src/app/api/gateway/[routeKey]/route.ts:8-11` — the method handler forwards the request to `executeGatewayRequest()`.
2. `src/services/gateway/gateway-execution-service.ts:90` — `findGatewayRouteForExecution()` loads the route (status ACTIVE or DEGRADED only), service, policies, circuit breaker, and client join rows.
3. `src/repositories/gateway-client-repository.ts:93-105` — `findGatewayClientForAuth()` confirms the client is ACTIVE and entitled to the route.
4. `src/services/gateway/gateway-execution-service.ts:119-186` — `verifyPassword()` checks the API key hash, scope overlap is checked (line 135), and `validateGatewayContract()` enforces the request contract.
5. `src/services/gateway/rate-limit-service.ts:113-144` — `enforceRateLimits()` evaluates each policy in order; this step is skipped when the route does not require auth (`gateway-execution-service.ts:188`).
6. `src/services/gateway/circuit-breaker-service.ts:17-35` — `assertCircuitAllowsRequest()` blocks if the route is still open-circuited or the half-open probe is used.
7. `src/repositories/upstream-service-repository.ts:111-119` — `listActiveNodesForService()` returns active nodes for load balancing.
8. `src/services/gateway/load-balancer-service.ts:17-28` — `selectRoundRobinNode()` chooses the next upstream node.
9. `src/services/gateway/gateway-execution-service.ts:275-304` — for cacheable methods with a TTL, a cache hit returns here.
10. `src/services/gateway/upstream-proxy-service.ts:13-42` — `proxyToUpstream()` issues the outbound fetch with an `AbortController` timeout, forwarding the inbound headers unchanged (line 26).
11. `src/services/gateway/circuit-breaker-service.ts` — `recordCircuitSuccess()` or `recordCircuitFailure()` updates resilience state from the outcome (`gateway-execution-service.ts:317-321`).
12. `src/repositories/gateway-metrics-repository.ts:15-39` — `createGatewayRequestLog()` appends an operational log entry.
13. Returns upstream status with upstream body and headers.

Request: Analyst tries to create a service and is rejected
1. `src/app/api/admin/services/route.ts:14` — the `POST` handler is wrapped in `withAdminAccess("services:write", ...)`.
2. `src/lib/middleware/with-admin-access.ts:24` — `requireCurrentAdmin()` loads the analyst session.
3. `src/lib/auth/permissions.ts:31` — ANALYST's capability list has no `services:write`, so `roleHasCapability()` returns false.
4. `src/lib/middleware/with-admin-access.ts:26-28` — the wrapper returns the rejection response without reading the body or calling `createService()`.
5. Returns `403` with `{ error: { message: "Role ANALYST cannot perform services:write" } }`.

Request: Gateway request is rejected at the validation boundary
1. `src/app/api/gateway/[routeKey]/route.ts:11` — forwards the request to `executeGatewayRequest()`.
2. `src/services/gateway/gateway-execution-service.ts:96-162` — authenticates the client and reads the request body (non-JSON bodies throw a 400 at line 160 without a log row).
3. `src/lib/validation/gateway-contract.ts:43-57` — `validateGatewayContract()` checks configured body/query/header requirements and returns the first error message.
4. `src/services/gateway/gateway-execution-service.ts:170-183` — `logGatewayOutcome()` records a `VALIDATION_FAILED` request log.
5. Intended: `400` with the validation error message (`AppError`, line 185).

## Caveat on the gateway status codes

The two gateway flows above end in a thrown `AppError` whenever they reject. Because the handler at `src/app/api/gateway/[routeKey]/route.ts:11` returns the service promise without `await` from inside its `try`, those rejections bypass the `catch` that maps `AppError` and `ZodError` to JSON responses (lines 12-22). As written, the intended 400/401/403/404/502/503 responses surface as unhandled route errors; the 429 rate-limit path is unaffected because it returns a `NextResponse` (`gateway-execution-service.ts:210-222`). The request-log row is written before the throw in most rejection paths, so the metrics pages still record the intended outcome.
