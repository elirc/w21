# Worked change

Before, the service returned the transaction directly:

```ts
return prisma.$transaction(async (tx) => updateGatewayRouteStatus(tx, routeId, nextStatus));
```

After, the call is guarded:

```ts
try {
  return await prisma.$transaction(async (tx) => updateGatewayRouteStatus(tx, routeId, nextStatus));
} catch (error) {
  if (error && typeof error === "object" && "code" in error && error.code === "P2025") {
    throw new AppError(404, "Route not found");
  }
  throw error;
}
```

Trace: scoped route found -> legal target -> update -> P2025 -> AppError 404. An outage follows the same steps but rethrows its sentinel. The runtime test imports the real service and supplies transaction and repository doubles. This is not a version-conflict or transaction redesign.


The important review question is not whether every exception is caught, but whether the service preserves the distinction between a missing target and an unhealthy provider. The test makes that distinction executable. A reviewer should also verify that successful updates still return the repository result unchanged. The catch surrounds the transaction, so a normal route transition keeps its prior response shape.