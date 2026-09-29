# Trace lab

| Step | Concurrent delete | Database outage |
| --- | --- | --- |
| permission | allow | allow |
| scoped read | route found | route found |
| transition | legal | legal |
| update | P2025 | sentinel |
| service result | AppError 404 | same sentinel |
| HTTP meaning | missing route | server failure |

An illegal transition stops before the transaction; a role refusal stops before the scoped read. A senior trace asks whether P2025 reflects deletion or another provider condition; this mapping makes no forensic claim beyond the provider code.


Repeat the table for a route with no policies moving to ACTIVE; the policy check rejects it before the transaction. Repeat for a missing scoped route; the service returns its existing not-found error before any write. The trace separates errors raised before the write from errors raised by the write, which is the key debugging distinction.
For the success trace, record the exact object returned by the repository and require the service to return that same object. Also record the transaction handle passed to the update. These observations verify wiring; they do not make the mocked transaction an isolation test. Compare the actual permission and error modules with the adapters to see which behavior ran and which was simulated.
