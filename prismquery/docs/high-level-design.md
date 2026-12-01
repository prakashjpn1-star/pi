# High-level design

A query plan is useful only if every execution strategy preserves the answer. PrismQuery runs fictional Indian workshop catalogue queries with its own planner and operators, explaining joins, NULLs, estimates and disk spill.

```mermaid
flowchart LR
    Dataset["Typed immutable dataset"] --> Bind["Parser and binder"] --> Logical["Logical plan"] --> Optimise["Checked rewrites and costs"] --> Physical["Physical operators"] --> Spill["Bounded workspace and spill"] --> Result["Complete typed result"]
```

SQLite is an external test oracle only. Production queries run through this engine’s own parser, planner and executor against one pinned immutable dataset revision.

The browser and CLI share an application service layer. A lightweight local controller validates immutable input identity, admits one heavy job and launches at most two workers. It never supplies the algorithmic answer. A result is selected only when complete and verified; cancellation and limits remain explicit outcomes.

## Responsibilities

| Component | Owns |
| --- | --- |
| [SQL subset parsing binding and typed semantics](design/frontend.md) | Parse the declared SELECT/join/filter/group/sort/limit subset with byte spans. |
| [Logical rewrites cardinalities and join order](design/rewrites.md) | Build an unoptimised correct plan and retain its nodes for comparison. |
| [Batch operators joins aggregates and ordering](design/operators.md) | Implement scan/filter/project plus nested-loop and hash inner/left joins. |
| [Memory budgets skew fallback and external sort](design/spill.md) | Reserve operator workspace within a process-wide bounded allocator. |
| [Dataset pins counters and result publication](design/results.md) | Pin the dataset revision before binding/planning and retain it until all readers close. |

## Example journey

The Pune workshop left-join fixture has stock IDs 1 and 2, with two matching rows (1,7) and (1,8). It returns (1,7),(1,8),(2,NULL); the post-join filter value > 7 retains only (1,8).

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
