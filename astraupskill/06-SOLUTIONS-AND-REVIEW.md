# Solutions and review

Level one: analyst is 403, inaccessible route is 404 before update, PAUSED to DEGRADED is 409 before update, and P2025 is 404 after update attempt. Level two: the row existed at read time, another actor removed it, Prisma raised P2025, and only that code was translated; an outage is rethrown.

Conditional updates can make expected state explicit, but require a changed repository contract and conflict tests. Review rubric: exact P2025 classification, unrelated identity, permission/scope ordering, lifecycle invariants, and truthful limits. Reject a broad catch, string-message match, or claim that a VM double proves Prisma.


Before approval, compare the source snapshot, the repository update semantics, and the five runtime cases. The patch is bounded because it changes only error translation at the service boundary. A good score requires explaining why a 404 is the client contract rather than merely repeating the numeric code. A reviewer should require a regression case for every mapped provider code and keep the AppError message stable for clients.
