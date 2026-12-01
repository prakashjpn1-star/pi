# CinderVM

Follow a small typed programme through AST interpretation, SSA optimisation and verified bytecode. CinderVM makes overflow, traps, phi inputs and edge copies visible so the three execution paths can be compared meaningfully.

Unlike ForgeLilt, this language has trapping signed Int64 arithmetic and no strings, heap objects, closures or modules. SSA construction and destruction are mandatory core work, not optional labels.

```mermaid
flowchart LR
    Source --> Check["Parser and types"] --> CFG["Control-flow graph"] --> SSA["Dominance, phi placement and renaming"] --> Optimise["Trap-aware passes"] --> Lower["Critical edges and parallel copies"] --> Verify["Verified register bytecode"] --> VM
```

Start with [requirements](docs/requirements.md), [high-level design](docs/high-level-design.md), [low-level component index](docs/design/README.md) and [acceptance plan](docs/acceptance-plan.md).

[JSON Schemas](schemas/README.md), [examples](examples/README.md) and [format/protocol notes](formats/README.md) make the proposed contracts concrete. [Shared offline contracts](../shared/engineering-contracts.md) and [Indian English conventions](../shared/indian-context.md) apply.

**Stage:** documentation baseline, 1 December 2026. Product implementation and acceptance are NOT RUN. MIT [licence](LICENSE). These are AI-assisted design documents; participant-authored submissions and programme approval remain separate.
