# Verification

The accepted focused suite executes production transition logic, the real role policy and the real AppError. It supplies only repository and transaction boundaries relevant to this operation. Five cases cover mapped missing-target failure, unrelated failures, normal success, permission refusal and pre-write validation failures. The former two-case agent check is preserved as historical evidence, while the expanded root run is the accepted result.

Executed command: `node --experimental-vm-modules --test tests/runtime-route-status.test.mjs`. Result: 5/5 passed in the accepted expanded suite; see the captured evidence below.

The original service is snapshotted; the native test file is unchanged. The new runtime test loads production TypeScript and uses explicit seams; it does not use a copied transition algorithm. Native Vitest, Prisma, PostgreSQL, Next middleware, and a real concurrent delete were not executed. Remaining limits include provider behavior, isolation, and conditional versioning.


The captured log and structured result belong to the staged evidence directory and should be attached by root. No claim is made about production deployment or distributed concurrency. The error case includes an Error, an unrelated code object, null and a string so the guard cannot accidentally assume every thrown value is a conventional Error.
## Astra execution evidence

The captured focused production-source suite executed 5 tests: all passed, zero failed and zero skipped. Read the [captured output](evidence/crud-b04-astra-runtime.log) and [exact command and limits](evidence/results.json). Earlier check records remain preserved in the workspace.
