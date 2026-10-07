# Concepts Demonstrated

## Service layer
Where to look: `src/services/admin/gateway-route-service.ts` — `createRoute()` and `transitionRouteStatus()` own business rules instead of route handlers.
Also see: `src/services/admin/gateway-client-service.ts` for another service-layer mutation boundary.
Risk if wrong: Route lifecycle and entitlement logic will leak into controllers and become inconsistent.

## Repository pattern
Where to look: `src/repositories/upstream-service-repository.ts` — `listAccessibleServices()` and `findAccessibleServiceById()` isolate Prisma queries.
Also see: `src/repositories/gateway-route-repository.ts` for a separate admin read model vs hot-path lookup.
Risk if wrong: Data scope filters get duplicated, skipped, or drift over time.

## Zod validation boundary
Where to look: `src/app/api/admin/routes/route.ts` — `createRouteSchema.parse()` rejects malformed route config before the service layer runs.
Also see: `src/lib/validation/gateway-contract.ts` for runtime validation of live gateway requests against route config.
Risk if wrong: Broken config or malformed requests leak deeper into the system and fail unpredictably.

## Auth/session flow
Where to look: `src/services/auth/auth-service.ts` — `loginAdmin()` and `requireCurrentAdmin()` connect password verification to signed session cookies.
Also see: `src/lib/auth/session.ts` for cookie signing and verification.
Risk if wrong: Session spoofing or stale user state compromises every admin route.

## Role-based access control
Where to look: `src/lib/middleware/with-admin-access.ts` — `withAdminAccess()` calls `roleHasCapability()` before handlers run.
Also see: `src/lib/auth/permissions.ts` for the capability matrix itself.
Risk if wrong: Low-privilege users can mutate platform configuration.

## Data isolation without multi-tenancy
Where to look: `src/lib/auth/access-scope.ts` — `buildAdminAccessScope()` computes `accessibleServiceIds`.
Also see: `src/repositories/upstream-service-repository.ts` where `scopedServiceWhere()` turns that scope into a query filter.
Risk if wrong: Restricted users can read another team’s services and routes.

## Status and state transitions
Where to look: `src/services/admin/gateway-route-service.ts` — `allowedTransitions` and `transitionRouteStatus()` define legal route status changes.
Also see: `src/services/gateway/circuit-breaker-service.ts` for a second state machine on the runtime side.
Risk if wrong: Invalid releases or silent bad state changes reach production.

## Caching layer integration
Where to look: `src/services/gateway/gateway-execution-service.ts` — `buildCacheKey()` plus `getCachedResponse()` and `setCachedResponse()` decide when GET responses are cached.
Also see: `src/services/gateway/cache-service.ts` for the current in-memory adapter.
Risk if wrong: Stale or cross-client responses can leak data.

## Load balancing
Where to look: `src/services/gateway/load-balancer-service.ts` — `selectRoundRobinNode()` keeps a per-service cursor in process memory (line 15). It ignores `UpstreamNode.weight` (`prisma/schema.prisma:111`) even though nodes arrive ordered by weight (`src/repositories/upstream-service-repository.ts:117`).
Also see: `src/repositories/upstream-service-repository.ts` for `listActiveNodesForService()`.
Risk if wrong: Traffic hot-spots one node and failover becomes ineffective.

## Circuit breaker
Where to look: `src/services/gateway/circuit-breaker-service.ts` — `assertCircuitAllowsRequest()` (lines 17-35), `recordCircuitSuccess()` (37-49), `recordCircuitFailure()` (51-75), `moveCircuitToHalfOpen()` (77-87), and `consumeHalfOpenProbe()` (89-99). The OPEN -> HALF_OPEN move is triggered from `src/services/gateway/gateway-execution-service.ts:230-234`.
Also see: `src/repositories/circuit-breaker-repository.ts` for persistence of breaker state.
Risk if wrong: The gateway either hammers failing upstreams or stays open forever.
Known gap: `recordCircuitFailure()` computes the next count from the row loaded at the start of the request (line 60), so concurrent failures can be under-counted, and the half-open probe gate at `gateway-execution-service.ts:258-261` is check-then-set, so two concurrent requests can both act as the probe.

## Metrics and operational read models
Where to look: `src/repositories/gateway-metrics-repository.ts` — `createGatewayRequestLog()`, `getDashboardSnapshot()`, and `getMetricSnapshots()`.
Also see: `src/app/metrics/page.tsx` for how the admin UI consumes that read model.
Risk if wrong: Operators make decisions on incomplete or misleading runtime data.

## API key issuance and storage
Where to look: `src/services/admin/gateway-client-service.ts` — `issueGatewayClient()` generates the one-time key and stores only `apiKeyHash`. Caveat: it returns the full created row (lines 72-75), and `createGatewayClient()` in `src/repositories/gateway-client-repository.ts:74-90` does not exclude `apiKeyHash`, so the hash is included in the `POST /api/admin/clients` response.
Also see: `src/lib/auth/password.ts` for the shared hashing and verification helpers.
Risk if wrong: Plaintext credential storage or route entitlement mistakes expand blast radius immediately.
