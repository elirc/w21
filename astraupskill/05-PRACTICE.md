# Practice

Level one: classify an analyst role, an inaccessible route, PAUSED to DEGRADED, and P2025 during legal DRAFT to ACTIVE. Predict status and whether update runs.

Level two: trace a concurrent delete between pre-read and update. Identify the stale assumption and the boundary where P2025 becomes 404. Then trace a connection outage and explain why it remains the original error.

Level three: propose a conditional update with expected current status. State its response for zero affected rows and the extra repository test required.

Level four: design a Prisma integration test that controls deletion between operations. Include cleanup, but do not claim the staged VM check covers it.


Record each boundary in a table: actor, visible route, expected transition, repository call, thrown value, and outward response. A complete answer names which state remains after failure and why no local success object should be returned. Do not replace the provider code check with message matching; messages vary by version and localization.