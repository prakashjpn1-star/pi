# High-level design

A build should explain why it reran an action and why it trusted a cached file. ForgeWeave builds a fictional Pune workshop workspace from a frozen source revision, discovers literal includes and publishes only verified artifacts.

```mermaid
flowchart LR
    Sources --> Snapshot["Immutable source snapshot"] --> Scan["Transitive includes and DAG"] --> Keys["Content action keys"] --> Schedule["Two bounded workers"] --> Artifacts["Verified immutable artifacts"] --> Selection["Atomic run selection"]
```

Source snapshots, action keys and selected manifests are different identities. File timestamps never prove content identity; downstream inputs reference immutable producer outputs.

The browser and CLI share an application service layer. A lightweight local controller validates immutable input identity, admits one heavy job and launches at most two workers. It never supplies the algorithmic answer. A result is selected only when complete and verified; cancellation and limits remain explicit outcomes.

## Responsibilities

| Component | Owns |
| --- | --- |
| [Workspace graph and snapshot validation](design/workspace.md) | Normalize source/output paths and reject absolute paths, traversal, symlinks and conflicting ownership. |
| [Dynamic include discovery and cache keys](design/includes-keys.md) | Parse literal include directives relative to the including file under the same path policy. |
| [Ready-action scheduling and built-in execution](design/scheduler.md) | Make an action READY only when every dependency artifact is verified. |
| [Artifact verification ownership and publication](design/cache-publication.md) | Verify manifest paths, lengths and SHA-256 before reporting a cache hit. |
| [Interrupted builds reader pins and garbage collection](design/recovery-gc.md) | On restart verify completed artifacts and mark unfinished actions interrupted. |

## Example journey

a.txt contains A; b.txt contains B. The Pune workshop join/publish chain yields AB, reuses both actions unchanged, then yields AC when b.txt changes to C even if length and modification time stay the same.

```mermaid
sequenceDiagram
    actor U as Workbench user
    participant A as Shared CLI and API layer
    participant W as Engine worker
    participant V as Independent checker
    participant S as Artifact selector
    U->>A: Validate a fixed input revision
    A->>W: Admit bounded run with configuration
    W->>W: Execute engine stages with cancellation checks
    W->>V: Candidate result and provenance
    V-->>W: Semantic verification or concrete discrepancy
    W->>S: Complete verified artifact manifest
    S-->>U: Selected result or explicit failure/limit
```

No network/cloud or private data dependency enters the required core.
