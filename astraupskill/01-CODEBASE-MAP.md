# Codebase map

Start at [gateway-route-service.ts](../src/services/admin/gateway-route-service.ts). `transitionRouteStatus` checks role, loads an accessible route, validates the state graph, requires a policy before activation, and invokes `updateGatewayRouteStatus` in a Prisma transaction. The repository uses `gatewayRoute.update`, which throws when its where clause finds no row. The route handler wraps the service and returns the result.

Follow the error toward its consumer as well as toward its source. The service uses the actual AppError class from src/lib/errors.ts; the admin route invokes transitionRouteStatus after request validation. The repository update is inside the transaction callback, while the accessible read and lifecycle checks occur before it. This placement explains both the missing-row error case and the remaining gap between checking a status and writing it.

Trace: request -> admin wrapper -> service permission -> scoped read -> transition validation -> policy invariant -> transaction -> repository update -> response or mapped error. Scope is enforced in `findAccessibleRouteById`; it is not inferred from route id alone. The fix sits around the transactional call because P2025 can occur after the pre-read.
