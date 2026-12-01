# ForgeWeave original requirements

## Purpose and end state

Build a local incremental build engine that turns declared source files into reusable artifacts. A developer can inspect why an action ran, why an artifact was reused and which downstream actions an edit invalidated. The hard part is maintaining a correct dependency and cache model through dynamic inputs, concurrent workers and interrupted publication.

This extends the earlier durable execution work into build correctness. The primary problem is dependency discovery and artifact validity. A complete workflow imports a fictional workspace, builds a target, edits one input, previews the impact, rebuilds affected actions and recovers after a worker is terminated.

## Scope and components

Implement a workspace importer, graph validator, dependency scanner, content digester, scheduler, built-in action runner, immutable artifact store, recovery manager and graph workbench. Required built-in actions are copy, ordered concatenation and a template renderer with literal include directives. Includes may themselves include files; a scanner must discover the transitive closure before an action key is finalized. No arbitrary shell execution is required.

The baseline supports one writable workspace, immutable source snapshots, acyclic action dependencies and up to two action workers. Remote caches, operating system sandboxing, arbitrary compiler dependency discovery and distributed execution are outside scope. A future external tool adapter must declare all inputs and its exact tool identity; it is not part of acceptance.

## Inputs and output contracts

The version 1 build document contains workspace_id, targets and actions. Each action has id, kind, ordered inputs, declared outputs, parameters, allowed_environment and dependency action IDs. Paths are relative to the workspace and normalized before validation. Reject absolute paths, path traversal, symlinks, duplicate output ownership and output paths that overlap input paths. Source files are read from an immutable build snapshot.

The action key hashes the engine contract version, action kind and implementation version, canonical parameters, ordered input path and content digests, selected environment values and the dependency output digests. Source modification time is never sufficient. A dynamic include is a real input; changing, removing or adding an included file changes the key or produces a missing-input error.

The run manifest contains run_id, graph_digest, snapshot_digest, requested targets, action keys, artifact digests, state and rebuild explanations. An artifact manifest lists normalized paths, lengths and SHA-256 digests. Proposed CLI contracts are forgeweave validate, plan, build, explain, verify and gc. Each command accepts JSON input or returns a JSON report through an explicit flag.

## Small reference example

Source a.txt contains A and b.txt contains B. Action join concatenates them in that order into joined.txt; action publish copies joined.txt into result.txt. A clean build yields AB in both outputs. An unchanged rebuild runs neither action. Replacing b.txt with C runs both actions and yields AC, even if the file length and timestamp stay unchanged.

## Functional requirements

FW01 Validate the complete reachable graph before scheduling. Return a concrete cycle path for a cycle and reject missing dependencies or source files without publishing a result.

FW02 Freeze the source snapshot before key calculation. An edit during a build belongs to the next run and must not create an artifact with mixed revisions.

FW03 Scan includes deterministically and reject include cycles with a file chain. Resolve an include relative to its including file, then apply workspace path checks.

FW04 Schedule ready actions in stable ID order. Independent work may run concurrently; a dependent action starts only after verified dependency artifacts are available.

FW05 Reuse an artifact only after validating its manifest and file digests. Corruption marks that cache entry unusable and forces rebuilding; it must never become a cache hit.

FW06 Give concurrent requests for the same action key one publication owner. Use a local lock with process identity and a unique ownership token; an old worker cannot publish after ownership changes.

FW07 Model actions as PENDING, READY, RUNNING, SUCCEEDED, FAILED, CANCELLED or BLOCKED. A failed action blocks its dependents while independent branches may finish. Overall success requires every requested target.

FW08 After process termination, retain completed artifacts and mark unfinished actions interrupted. Retrying recomputes readiness and keys; it does not trust a leftover success marker without an artifact.

FW09 Explain cache hits and misses using changed input paths, parameters, environment, implementation or dependency digests. Report all changed categories, with a stable explanation order.

FW10 Garbage collection starts from selected manifests and active runs. It must not remove pinned artifacts; interrupted temporary files can be collected only when no live owner exists.

## Workbench and operator flow

Show the dependency graph, each action's current state and an artifact file browser. Selecting an action compares its current key inputs against the previous selected run. The user can preview a change, run a build, cancel it, inspect a failure and retry from the same frozen snapshot. Large graph rendering may collapse groups but cannot hide failed descendants in the status summary.

## Acceptance and failure checks

FW-A01 On a 100-action branching fixture, a clean build produces exactly the bytes specified by an independent direct evaluator. The second build executes zero actions.

FW-A02 Mutate one leaf input without changing length or modification time. Exactly its transitive dependents execute, and unrelated artifacts keep their digests.

FW-A03 Change a nested include, parameter and declared environment value separately. Each change invalidates the affected action and reports the correct reason.

FW-A04 Edit sources while a worker is paused. The current result matches the old snapshot and the next build matches the new one.

FW-A05 Terminate a worker before artifact rename and after artifact rename but before run selection. Restart exposes a valid prior selection or a fully valid new selection, with no partial success.

FW-A06 Corrupt a cached output and submit two builds for its key. Verification rejects it and at most one owner publishes the replacement.

FW-A07 Run 200 generated DAGs of at most 40 actions against the direct evaluator. Include missing files, cycles, duplicate outputs, cancellation and stale-owner publication.

## Resource targets and milestones

Target planning 5,000 actions and 20,000 edges in under 5 seconds; a no-change plan over a 50 MiB source snapshot should take under 10 seconds, with file hashing included. Record executed actions and cache checks separately. Limit one source snapshot to 500 MiB and action output to 100 MiB by default.

Milestones are graph and path contracts; immutable snapshots and includes; clean execution and independent evaluator; keying and cache verification; concurrent ownership and recovery; impact explanations and garbage collection; browser integration and final evidence. The first demonstrable slice validates a small graph and executes one dependency chain without a cache. Completion requires the shared release checklist and all FW checks.

The [shared original clauses](../../docs/source/requirements-extract.md) apply as well.
