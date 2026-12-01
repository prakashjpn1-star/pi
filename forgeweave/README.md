# ForgeWeave

A build should explain why it reran an action and why it trusted a cached file. ForgeWeave builds a fictional Pune workshop workspace from a frozen source revision, discovers literal includes and publishes only verified artifacts.

Source snapshots, action keys and selected manifests are different identities. File timestamps never prove content identity; downstream inputs reference immutable producer outputs.

```mermaid
flowchart LR
    Sources --> Snapshot["Immutable source snapshot"] --> Scan["Transitive includes and DAG"] --> Keys["Content action keys"] --> Schedule["Two bounded workers"] --> Artifacts["Verified immutable artifacts"] --> Selection["Atomic run selection"]
```

Start with [requirements](docs/requirements.md), [high-level design](docs/high-level-design.md), [low-level component index](docs/design/README.md) and [acceptance plan](docs/acceptance-plan.md).

[JSON Schemas](schemas/README.md), [examples](examples/README.md) and [format/protocol notes](formats/README.md) make the proposed contracts concrete. [Shared offline contracts](../shared/engineering-contracts.md) and [Indian English conventions](../shared/indian-context.md) apply.

**Stage:** documentation baseline, 1 December 2026. Product implementation and acceptance are NOT RUN. MIT [licence](LICENSE). These are AI-assisted design documents; participant-authored submissions and programme approval remain separate.
