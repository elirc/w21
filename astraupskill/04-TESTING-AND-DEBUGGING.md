# Testing and debugging

The expanded suite loads the actual transition service, AppError class and role-capability policy. Repository calls and the Prisma transaction are explicit adapters. Five named cases cover P2025 translation, unrelated object and primitive errors, successful return identity and transaction-handle wiring, analyst refusal, and a matrix of missing route, illegal transition and absent activation policy. This checks preconditions as well as the new error branch without pretending to execute Prisma.

A DRAFT fixture with one policy reaches the write; the adapter verifies the transaction handle and records the requested target status. An ANALYST uses the actual policy and stops before lookup. Missing and invalid preconditions stop before transaction entry. Sentinel errors and primitive thrown values must retain identity unless the code is exactly P2025.

Debug in order: permission, scoped lookup, transition, transaction callback, then error classification. The native Vitest/Prisma stack was not run; the VM loader executes the real service source with explicit seams. The test does not prove provider wording, concurrency timing, or route serialization.
