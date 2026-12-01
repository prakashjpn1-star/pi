# Dynamic include discovery and cache keys

The proposed template syntax is {{include "relative-path"}} with UTF-8 literal text and no scripts/expressions. Include discovery finishes before key finalisation; missing/new/changed included content changes the key or fails.

```mermaid
flowchart TD
    N0["Parse literal include directives relative to the including file under the same path policy."] --> N1
    N1["Walk the transitive include graph in stable order and reject cycles with the file chain."] --> N2
    N2["Hash engine/action implementation versions, canonical parameters, ordered paths/content, selected environment "] --> N3
    N3["Explain all changed categories in stable order when comparing with the previous selected run."]
```

## Operation

1. Parse literal include directives relative to the including file under the same path policy.
2. Walk the transitive include graph in stable order and reject cycles with the file chain.
3. Hash engine/action implementation versions, canonical parameters, ordered paths/content, selected environment and dependency digests.
4. Explain all changed categories in stable order when comparing with the previous selected run.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| FW03 | Scan includes deterministically and reject include cycles with a file chain. Resolve an include relative to its including file, then apply workspace path checks. | FW-A03, FW-A07 |
| FW09 | Explain cache hits and misses using changed input paths, parameters, environment, implementation or dependency digests. Report all changed categories, with a stable explanation order. | FW-A02, FW-A03 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.
