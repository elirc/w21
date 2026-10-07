# Testing Rationale

`src/lib/middleware/with-admin-access.test.ts` — `rejects a role without the required capability`
This matters because admin routes are the sharpest objects in the platform. If capability enforcement regresses here, an analyst can mutate services, routes, or clients. The test mocks `requireCurrentAdmin()` to return an ANALYST and asserts a 403 whose message contains `cannot perform services:write` (lines 15-31). A fuller production suite would add integration tests for every protected route and session edge cases like expired cookies and deleted users.

`src/lib/validation/admin-route-schemas.test.ts` — `rejects malformed route definitions at the validation boundary`
This matters because route config is effectively executable infrastructure policy. If malformed route keys, empty policy lists, or bad recovery thresholds get past the Zod boundary, the gateway hot path inherits invalid state it should never have seen. Note that the fixture (lines 9-23) is invalid in at least six ways at once (non-cuid `serviceId`, short `name`, spaced `routeKey`, `pathTemplate` without a leading slash, empty `allowedScopes`, empty `policies`, plus out-of-range circuit settings), so it proves that *something* fails, not that any particular rule works. A fuller suite would start from one valid payload and break one field per case.

`src/services/admin/gateway-route-service.test.ts` — `blocks invalid route lifecycle transitions`
This matters because status transitions are where rollout safety lives. If a paused route can jump to an illegal state, operators can bypass the invariants the rest of the runtime assumes. The test covers one edge (PAUSED -> DEGRADED) and asserts that `updateGatewayRouteStatus` is never called (line 51).

`tests/runtime-route-status.test.mjs` — five Node test-runner cases
This file was added later and runs without Vitest or Prisma: `tests/helpers/load-typescript.mjs` strips TypeScript types and loads the real `gateway-route-service.ts`, `src/lib/errors.ts`, and `src/lib/auth/permissions.ts`, stubbing only Prisma and the repositories. It covers P2025 -> 404 translation, identity-preserving rethrow of unrelated errors, the success path, analyst refusal before any read, and the missing/illegal/no-policy matrix that must never write. Run it with `node --experimental-vm-modules --test tests/runtime-route-status.test.mjs`.

`src/repositories/upstream-service-repository.test.ts` — `applies service-scope filters for restricted users`
This matters because ownership leaks happen at the query layer, not the UI layer. The risk is a restricted user seeing another team’s service metadata because one repository forgot the scope filter. A fuller production suite would add integration tests against a real database with multiple users, memberships, and services to prove actual row isolation.

## Risks in the Vitest files themselves

All three Vitest files that mock modules declare the mock function as a top-level `const` and reference it inside a `vi.mock` factory (for example `src/repositories/upstream-service-repository.test.ts:5-13`). Vitest hoists `vi.mock` calls above the rest of the module, and its documented way to share variables with a factory is `vi.hoisted`. Whether these files pass on the pinned Vitest (`package.json:42`) has not been verified in this documentation pass.

## What is not tested at all

- `src/services/gateway/*` — rate-limit math, circuit-breaker transitions, cache keys, load balancing, and the proxy timeout have no tests.
- `src/app/api/gateway/[routeKey]/route.ts` — no test calls the handler, which is why the missing `await` on line 11 (thrown `AppError`s escape the `catch`) is not caught.
- Concurrency — rate-limit counters (`src/services/gateway/rate-limit-service.ts:30-61`, `:71-98`) and breaker updates read and then write, and no test runs two requests at once.
- Session handling in `src/lib/auth/session.ts` — tampered signatures, expiry, and malformed payloads.
