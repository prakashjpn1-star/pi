# High-level design

Follow a small typed programme through AST interpretation, SSA optimisation and verified bytecode. CinderVM makes overflow, traps, phi inputs and edge copies visible so the three execution paths can be compared meaningfully.

```mermaid
flowchart LR
    Source --> Check["Parser and types"] --> CFG["Control-flow graph"] --> SSA["Dominance, phi placement and renaming"] --> Optimise["Trap-aware passes"] --> Lower["Critical edges and parallel copies"] --> Verify["Verified register bytecode"] --> VM
```

Unlike ForgeLilt, this language has trapping signed Int64 arithmetic and no strings, heap objects, closures or modules. SSA construction and destruction are mandatory core work, not optional labels.

The browser and CLI share an application service layer. A lightweight local controller validates immutable input identity, admits one heavy job and launches at most two workers. It never supplies the algorithmic answer. A result is selected only when complete and verified; cancellation and limits remain explicit outcomes.

## Responsibilities

| Component | Owns |
| --- | --- |
| [Grammar types and independent AST semantics](design/frontend-interpreter.md) | Parse the frozen int/bool grammar and retain exact byte spans. |
| [Control flow dominance and SSA verification](design/cfg-ssa.md) | Build explicit terminators and predecessor edges after consistent type checking. |
| [Trap-aware propagation folding CSE and DCE](design/optimisation.md) | Propagate constants and simplify genuinely unreachable branches. |
| [Critical-edge splitting and parallel-copy resolution](design/ssa-lowering.md) | Collect phi assignments per predecessor edge. |
| [Bytecode verification quotas and publication](design/bytecode-vm.md) | Emit deterministic typed fixed records, constants, functions and source map. |

## Example journey

The loop programme starts x=2, increments while x<5, prints 5 and returns 5. A programme computing unused 1/0 must still trap. SSA loop phis and lowered edge copies must preserve these observations.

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
