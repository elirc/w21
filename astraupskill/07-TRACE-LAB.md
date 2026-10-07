# Trace lab

Fill each table from the code, not from memory. Line numbers are in
`src/services/admin/gateway-route-service.ts` unless stated.

## Lab 1 — the two failure modes of the write

| Step | Concurrent delete | Database outage |
| --- | --- | --- |
| permission (wrapper + 80-82) | allow | allow |
| scoped read (84-88) | route found | route found |
| transition (90-94) | legal | legal |
| policy invariant (96-98) | passes | passes |
| update (103-105) | throws `{ code: "P2025" }` | throws provider error |
| classification (110) | match | no match |
| service result | `AppError(404)` (111) | same error object (113) |
| wrapper (`with-admin-access.ts`) | line 32-34 -> 404 | line 40 -> 500 |

The mapping makes no forensic claim beyond the provider code.

## Lab 2 — errors before the write

| Case | Stops at | Transaction entered? | Runtime test |
| --- | --- | --- | --- |
| ANALYST | 80-82 (after the wrapper already refused) | no | `tests/runtime-route-status.test.mjs:34-37` |
| route outside scope | 86-88 | no | `:38-42`, `{ missing: true }` |
| PAUSED -> DEGRADED | 92-94 | no | `:38-42` |
| ACTIVE with no policies | 96-98 | no | `:38-42`, `{ noPolicy: true }` |

The runtime test calls the service directly, so the ANALYST case exercises the service's own gate;
over HTTP the wrapper (`with-admin-access.ts:26-28`) would have answered first.

## Lab 3 — the success trace

Record the exact object the repository returns and confirm the service returns that same reference
(`tests/runtime-route-status.test.mjs:30-33`). Record the transaction handle passed to the update
(asserted at line 12). These observations verify wiring; they do not make the stubbed transaction an
isolation test.

## Lab 4 — trace a live gateway request (seed data)

Using `prisma/seed.ts`, trace `GET /api/gateway/billing-list-invoices` with headers
`x-client-key: mobile-app`, `x-api-key: demo-mobile-secret`, `x-end-user-id: user-17`.

| Step | File:line | Expected value |
| --- | --- | --- |
| route lookup | `gateway-execution-service.ts:90`, query `gateway-route-repository.ts:133-153` | route found (status ACTIVE, `seed.ts:110`) |
| client lookup | `gateway-client-repository.ts:93-105` | `mobile-app` is ACTIVE and entitled (`seed.ts:189-200`) |
| key check | `gateway-execution-service.ts:119` | scrypt verify succeeds |
| scope overlap | `:135` | `billing.read` in both (`seed.ts:112`, `:195`) |
| contract | `:163-168` | header `x-client-key` required and present (`seed.ts:116`) |
| policy 1 | `rate-limit-service.ts:29-68` | sliding window, CLIENT scope, 120 per 60 s (`seed.ts:124-130`) |
| policy 2 | `rate-limit-service.ts:70-99` | token bucket, END_USER scope, subject `user-17`, capacity 10, refill 1/s (`seed.ts:131-139`) |
| breaker | `gateway-execution-service.ts:226-261` | CLOSED (`seed.ts:142-144` creates defaults) |
| node | `load-balancer-service.ts:17-28` | first call in a fresh process: index 0 of nodes ordered weight desc, label asc -> `billing-us-east` |
| proxy | `upstream-proxy-service.ts:13-42` | fetch to `https://billing-east.internal/v1/invoices` with a 2500 ms timeout |

**Check:** explain why, on a developer machine, the proxy step fails (the seeded hosts are
`.internal` names that will not resolve), which branch runs next (`gateway-execution-service.ts:346-363`),
what it records on the breaker, and — given finding 1 in 06 — what status the caller actually sees.

## Lab 5 — the seeded OPEN breaker

`analytics-event-summary` is seeded DEGRADED with an OPEN breaker whose `nextRetryAt` is 30 seconds
after seeding (`seed.ts:178-185`). Trace a request made 10 seconds after seeding and one made 60
seconds after.
**Check:** the first stops in `assertCircuitAllowsRequest` (`circuit-breaker-service.ts:24-29`) and
logs `SHORT_CIRCUITED` (`gateway-execution-service.ts:241-253`); the second first runs
`moveCircuitToHalfOpen` (line 231), then `consumeHalfOpenProbe` (259), then tries the upstream.
