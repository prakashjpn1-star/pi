# Product and software requirements

A build should explain why it reran an action and why it trusted a cached file. ForgeWeave builds a fictional Pune workshop workspace from a frozen source revision, discovers literal includes and publishes only verified artifacts.

## Outcome and scope

Build a local incremental build engine that turns declared source files into reusable artifacts. A developer can inspect why an action ran, why an artifact was reused and which downstream actions an edit invalidated. The hard part is maintaining a correct dependency and cache model through dynamic inputs, concurrent workers and interrupted publication.

The primary problem is dependency discovery and artifact validity. A complete workflow imports a fictional workspace, builds a target, edits one input, previews the impact, rebuilds affected actions and recovers after a worker is terminated.

Implement a workspace importer, graph validator, dependency scanner, content digester, scheduler, built-in action runner, immutable artifact store, recovery manager and graph workbench. Required built-in actions are copy, ordered concatenation and a template renderer with literal include directives. Includes may themselves include files; a scanner must discover the transitive closure before an action key is finalized. No arbitrary shell execution is required.

The baseline supports one writable workspace, immutable source snapshots, acyclic action dependencies and up to two action workers. Remote caches, operating system sandboxing, arbitrary compiler dependency discovery and distributed execution are outside scope. A future external tool adapter must declare all inputs and its exact tool identity; it is not part of acceptance.

## Functional requirements

| ID | Required behaviour |
| --- | --- |
| FW01 | Validate the complete reachable graph before scheduling. Return a concrete cycle path for a cycle and reject missing dependencies or source files without publishing a result. |
| FW02 | Freeze the source snapshot before key calculation. An edit during a build belongs to the next run and must not create an artifact with mixed revisions. |
| FW03 | Scan includes deterministically and reject include cycles with a file chain. Resolve an include relative to its including file, then apply workspace path checks. |
| FW04 | Schedule ready actions in stable ID order. Independent work may run concurrently; a dependent action starts only after verified dependency artifacts are available. |
| FW05 | Reuse an artifact only after validating its manifest and file digests. Corruption marks that cache entry unusable and forces rebuilding; it must never become a cache hit. |
| FW06 | Give concurrent requests for the same action key one publication owner. Use a local lock with process identity and a unique ownership token; an old worker cannot publish after ownership changes. |
| FW07 | Model actions as PENDING, READY, RUNNING, SUCCEEDED, FAILED, CANCELLED or BLOCKED. A failed action blocks its dependents while independent branches may finish. Overall success requires every requested target. |
| FW08 | After process termination, retain completed artifacts and mark unfinished actions interrupted. Retrying recomputes readiness and keys; it does not trust a leftover success marker without an artifact. |
| FW09 | Explain cache hits and misses using changed input paths, parameters, environment, implementation or dependency digests. Report all changed categories, with a stable explanation order. |
| FW10 | Garbage collection starts from selected manifests and active runs. It must not remove pinned artifacts; interrupted temporary files can be collected only when no live owner exists. |

## Quality and workload

Target planning 5,000 actions and 20,000 edges in under 5 seconds; a no-change plan over a 50 MiB source snapshot should take under 10 seconds, with file hashing included. Record executed actions and cache checks separately. Limit one source snapshot to 500 MiB and action output to 100 MiB by default.

Milestones are graph and path contracts; immutable snapshots and includes; clean execution and independent evaluator; keying and cache verification; concurrent ownership and recovery; impact explanations and garbage collection; browser integration and final evidence. The first demonstrable slice validates a small graph and executes one dependency chain without a cache. Completion requires the shared release checklist and all FW checks.

The [shared contracts](../../shared/engineering-contracts.md) add offline operation, bounded resources, artifact versioning and honest evidence. Numbers above are proposed pass bars, not measured results.
