# w21 route lifecycle upskill

This lesson follows an administrative route-status update through permission checks, a scoped pre-read, lifecycle validation and persistence. The correction handles a missing update target consistently with the existing not-found contract. A P2025 failure from the transaction is mapped to AppError 404; unrelated failures remain operational errors. Concurrent deletion is one motivating scenario, not a forensic fact established by the error code or the test.

The affected service is [gateway-route-service.ts](../src/services/admin/gateway-route-service.ts), called by the admin status route. Before the fix, a missing-row provider error escaped as an unclassified failure. The test simulates a missing-row error after a successful pre-read and a sentinel persistence failure. The first becomes 404; the second retains identity. The original service is preserved in [snapshots](snapshots/src/services/admin/gateway-route-service.ts).

The chapters teach lifecycle CRUD, scope, provider classification, transaction boundaries, traces, exercises, and concrete answers. They separate concurrent absence from illegal transitions and permission refusal.


The accepted behavior improves client truthfulness without changing the legal transition table, scope predicate, or persistence schema. A later reviewer can add database evidence without rewriting this contract.