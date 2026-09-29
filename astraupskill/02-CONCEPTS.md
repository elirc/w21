# Concepts

CRUD identity has two dimensions: route id identifies the row, while accessible service scope identifies whether the actor may address it. A pre-read can succeed and a later update can fail if another actor deletes the row. P2025 indicates a required record was not found by the operation; concurrent deletion is a possible cause in this update path. Mapping it to AppError 404 tells the client the resource no longer exists.

Provider error codes describe storage failures; domain errors describe the service contract presented to callers. Translation should be local to a boundary whose operation gives the code meaning. Here, the transaction contains one route update. If future code adds unrelated writes to the same transaction, a broad transaction-level P2025 catch could mislabel another missing record as a missing route. That future change should revisit the classification boundary.

Error classification remains narrow. Mapping every exception to 404 would hide outages, schema failures, and connection errors. This is different from a 409 illegal transition detected before the write, and from 403 permission refusal before the read. The transaction protects the update operation but does not make the earlier read and later write serializable. Conditional updates or version columns would be a separate design.
