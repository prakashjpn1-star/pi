# Requirement traceability

| Requirement | Behaviour | Design | Checks |
| --- | --- | --- | --- |
| FW01 | Validate the complete reachable graph before scheduling. Return a concrete cycle path for a cycle and reject missing dependencies or source files without publishing a result. | [Workspace graph and snapshot validation](design/workspace.md) | FW-A01, FW-A07 |
| FW02 | Freeze the source snapshot before key calculation. An edit during a build belongs to the next run and must not create an artifact with mixed revisions. | [Workspace graph and snapshot validation](design/workspace.md) | FW-A04 |
| FW03 | Scan includes deterministically and reject include cycles with a file chain. Resolve an include relative to its including file, then apply workspace path checks. | [Dynamic include discovery and cache keys](design/includes-keys.md) | FW-A03, FW-A07 |
| FW04 | Schedule ready actions in stable ID order. Independent work may run concurrently; a dependent action starts only after verified dependency artifacts are available. | [Workspace graph and snapshot validation](design/workspace.md) | FW-A01, FW-A02 |
| FW05 | Reuse an artifact only after validating its manifest and file digests. Corruption marks that cache entry unusable and forces rebuilding; it must never become a cache hit. | [Artifact verification ownership and publication](design/cache-publication.md) | FW-A06 |
| FW06 | Give concurrent requests for the same action key one publication owner. Use a local lock with process identity and a unique ownership token; an old worker cannot publish after ownership changes. | [Artifact verification ownership and publication](design/cache-publication.md) | FW-A05, FW-A06 |
| FW07 | Model actions as PENDING, READY, RUNNING, SUCCEEDED, FAILED, CANCELLED or BLOCKED. A failed action blocks its dependents while independent branches may finish. Overall success requires every requested target. | [Ready-action scheduling and built-in execution](design/scheduler.md) | FW-A01, FW-A07 |
| FW08 | After process termination, retain completed artifacts and mark unfinished actions interrupted. Retrying recomputes readiness and keys; it does not trust a leftover success marker without an artifact. | [Interrupted builds reader pins and garbage collection](design/recovery-gc.md) | FW-A05 |
| FW09 | Explain cache hits and misses using changed input paths, parameters, environment, implementation or dependency digests. Report all changed categories, with a stable explanation order. | [Dynamic include discovery and cache keys](design/includes-keys.md) | FW-A02, FW-A03 |
| FW10 | Garbage collection starts from selected manifests and active runs. It must not remove pinned artifacts; interrupted temporary files can be collected only when no live owner exists. | [Interrupted builds reader pins and garbage collection](design/recovery-gc.md) | FW-A05, FW-A07 |

All acceptance items are retained in the [execution report](acceptance-report.md). Shared offline/version/artifact/limit/evidence clauses are mandatory in addition to these project IDs; their source is [archived](../../docs/source/requirements-extract.md). Coverage is a plan, not a pass.
