# PrismQuery

A query plan is useful only if every execution strategy preserves the answer. PrismQuery runs fictional Indian workshop catalogue queries with its own planner and operators, explaining joins, NULLs, estimates and disk spill.

SQLite is an external test oracle only. Production queries run through this engine’s own parser, planner and executor against one pinned immutable dataset revision.

```mermaid
flowchart LR
    Dataset["Typed immutable dataset"] --> Bind["Parser and binder"] --> Logical["Logical plan"] --> Optimise["Checked rewrites and costs"] --> Physical["Physical operators"] --> Spill["Bounded workspace and spill"] --> Result["Complete typed result"]
```

Start with [requirements](docs/requirements.md), [high-level design](docs/high-level-design.md), [low-level component index](docs/design/README.md) and [acceptance plan](docs/acceptance-plan.md).

[JSON Schemas](schemas/README.md), [examples](examples/README.md) and [format/protocol notes](formats/README.md) make the proposed contracts concrete. [Shared offline contracts](../shared/engineering-contracts.md) and [Indian English conventions](../shared/indian-context.md) apply.

**Stage:** documentation baseline, 1 December 2026. Product implementation and acceptance are NOT RUN. MIT [licence](LICENSE). These are AI-assisted design documents; participant-authored submissions and programme approval remain separate.
