# Testing and debugging

## Two test harnesses live in this repo

| Harness | Files | How it resolves imports |
| --- | --- | --- |
| Vitest (`package.json:10`, config `vitest.config.ts:4-14`) | `src/**/*.test.ts` (four files) | `@` alias -> `./src`; `vi.mock` replaces modules |
| Node test runner + VM loader | `tests/runtime-route-status.test.mjs` | `tests/helpers/load-typescript.mjs` strips TypeScript types with `node:module`'s `stripTypeScriptTypes` (line 38) and links modules itself |

The loader is strict on purpose: any bare import that is not stubbed and not one of `node:crypto`,
`node:util`, `node:buffer` throws `Unstubbed external dependency` (lines 12, 44-50). Imports under
`@/` and relative paths load the **real** source (lines 47-48). So in the runtime test,
`@/lib/errors` and `@/lib/auth/permissions` are the production modules; only `@prisma/client`,
`@/lib/prisma`, and the two repositories are stubbed (`tests/runtime-route-status.test.mjs:15-18`).

## The five runtime cases

| Case | Lines | Asserts |
| --- | --- | --- |
| P2025 after a successful pre-read | 21-24 | rejects with `status 404`, message `Route not found`, constructor `AppError`; exactly one transaction; one update recorded |
| Unrelated failures keep identity | 25-29 | for `new Error(...)`, `{ code: "P2002" }`, `null`, `"failure"`: the caught value is the same reference (`assert.equal`) |
| Legal transition succeeds | 30-33 | returns the repository's object by identity; the pre-read got the actor and id; the update ran once |
| Analyst refused | 34-37 | 403 and **zero** reads, updates, transactions — the role check precedes lookup |
| Pre-write failures never write | 38-42 | missing route -> 404, PAUSED->DEGRADED -> 409, no policy -> 400; each with zero transactions |

The transaction stub asserts the handle it passes is the one the repository receives
(`updateGatewayRouteStatus: async (client, ...) => { assert.equal(client, tx); ... }`, line 12),
which proves wiring, not isolation.

## The older Vitest tests

- `src/services/admin/gateway-route-service.test.ts:28-52` covers one illegal transition
  (PAUSED -> DEGRADED) and asserts no update.
- `src/lib/middleware/with-admin-access.test.ts:12-32` covers ANALYST + `services:write` -> 403.
- `src/lib/validation/admin-route-schemas.test.ts:6-26` throws a payload that is wrong in many ways
  at once, so it proves "something fails", not which rule fires.
- `src/repositories/upstream-service-repository.test.ts:16-34` checks the scoped `where`.

Blind spot to check before trusting them: each file declares a `const` mock function at module top
level and references it inside a `vi.mock` factory (e.g. `upstream-service-repository.test.ts:5-13`).
Vitest hoists `vi.mock` above other statements; the documented pattern for sharing variables with a
factory is `vi.hoisted`. These Vitest files were not run for this lesson, so whether they pass on
the pinned Vitest 2.x (`package.json:42`) is unverified.

## What no test covers

- The live gateway (`src/services/gateway/*`) has no tests at all — not the rate-limit math, the
  circuit state machine, the cache key, or the HTTP handler.
- No test exercises real Prisma, PostgreSQL, or concurrency.
- No test calls the Next.js route handlers, so the missing `await` in
  `src/app/api/gateway/[routeKey]/route.ts:11` is invisible to the suite.

## Debugging order for a status change that "didn't work"

1. Status code in the browser network tab. 403 -> role (`src/lib/auth/permissions.ts:13-32`).
2. 404 -> scope. Is the user a member of the route's service? (`ServiceMembership`,
   `prisma/schema.prisma:80-89`; seeded memberships at `prisma/seed.ts:96-101`.)
3. 409 -> the table at `gateway-route-service.ts:27-32`; note the UI never offers DRAFT
   (`src/components/forms/route-status-control.tsx:16`).
4. 400 -> either Zod (`routeStatusTransitionSchema`, `src/lib/validation/admin-route-schemas.ts:43-45`)
   or the zero-policy invariant (line 96-98).
5. 500 -> a rethrown provider error; check server logs. In development Prisma logs queries
   (`src/lib/prisma.ts:10`).

## Exercise

**Goal:** design the missing test for the gateway handler.
**Check:** write (on paper) a test that stubs `executeGatewayRequest` to return a rejected promise
of `new AppError(401, "x")` and asserts the handler's response status. State the status the current
code would produce (the rejection escapes the `try`, so not 401) and the one-word fix (`await`).
