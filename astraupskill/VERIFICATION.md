# Verification

## What was executed (historical record)

One command was executed during the original Astra improvement pass, recorded in
[evidence/results.json](evidence/results.json):

```
node --experimental-vm-modules --test tests/runtime-route-status.test.mjs
```

Recorded result: `"passed": true`, `"executedTests": 5`, `"exitCode": 0`, 5.29 s elapsed, run on
2026-09-22 in a staging copy of the project (the `cwd` field points at a staging directory, not
this clone). The log file the JSON names (`crud-b04-astra-runtime.log`) is not committed to this
repository; only the structured JSON is. Nothing was re-run while this documentation was refined.

## What the five cases execute

The test loads the production `src/services/admin/gateway-route-service.ts` through
`tests/helpers/load-typescript.mjs`, together with the real `src/lib/errors.ts` and
`src/lib/auth/permissions.ts`. It stubs exactly four modules (`tests/runtime-route-status.test.mjs:15-18`):
`@prisma/client`, `@/lib/prisma` (a `$transaction` that just calls the callback, line 14), and the
two repositories. The cases are listed in 04.

The thrown-value matrix at lines 25-29 deliberately includes an `Error`, an unrelated code object,
`null`, and a string, so the guard at `gateway-route-service.ts:110` cannot assume every thrown value
is a conventional `Error`.

## What was not executed

- Native Vitest (`npm test`) and its four `*.test.ts` files.
- Prisma against PostgreSQL, migrations, or the seed.
- Next.js route handlers, middleware, cookies, or the UI.
- A real concurrent delete or transaction rollback.
- Anything on the live gateway path (`src/services/gateway/*`).

## Limits copied from results.json

- Status and policy preconditions remain separate reads and are not made atomic by this error
  translation.
- P2025 is simulated after a successful pre-read.

## How to reproduce

From the repository root, on a Node version that provides `stripTypeScriptTypes` in `node:module`
(the loader imports it at `tests/helpers/load-typescript.mjs:6`), run the command above. No install
is required: the loader only allows `node:crypto`, `node:util`, and `node:buffer` as real imports.
**Check:** the runner prints five passing tests; if it throws `Unstubbed external dependency`, a
production import changed and the stub list at lines 15-18 must be updated deliberately.
