# LexiShard

Search fictional library notes and inspect why each result matched. LexiShard owns token positions, Boolean/phrase evaluation, generation statistics and BM25 ranking through updates, deletion and compaction.

Queries pin one complete index generation. Analyzer v1 is Unicode NFKC then casefold then ASCII alphanumeric tokens; Indian English examples do not imply Hindi or other language morphology support.

```mermaid
flowchart LR
    Corpus["Versioned fictional documents"] --> Analyze["NFKC, casefold and positions"] --> Segments["Immutable postings"] --> Generation["Pinned live-version manifest"] --> Query["Boolean and phrase evaluator"] --> BM25["Exact BM25 and top-k"] --> Explain["Score and position explanation"]
```

Start with [requirements](docs/requirements.md), [high-level design](docs/high-level-design.md), [low-level component index](docs/design/README.md) and [acceptance plan](docs/acceptance-plan.md).

[JSON Schemas](schemas/README.md), [examples](examples/README.md) and [format/protocol notes](formats/README.md) make the proposed contracts concrete. [Shared offline contracts](../shared/engineering-contracts.md) and [Indian English conventions](../shared/indian-context.md) apply.

**Stage:** documentation baseline, 1 December 2026. Product implementation and acceptance are NOT RUN. MIT [licence](LICENSE). These are AI-assisted design documents; participant-authored submissions and programme approval remain separate.
