# High-level design

Search fictional library notes and inspect why each result matched. LexiShard owns token positions, Boolean/phrase evaluation, generation statistics and BM25 ranking through updates, deletion and compaction.

```mermaid
flowchart LR
    Corpus["Versioned fictional documents"] --> Analyze["NFKC, casefold and positions"] --> Segments["Immutable postings"] --> Generation["Pinned live-version manifest"] --> Query["Boolean and phrase evaluator"] --> BM25["Exact BM25 and top-k"] --> Explain["Score and position explanation"]
```

Queries pin one complete index generation. Analyzer v1 is Unicode NFKC then casefold then ASCII alphanumeric tokens; Indian English examples do not imply Hindi or other language morphology support.

The browser and CLI share an application service layer. A lightweight local controller validates immutable input identity, admits one heavy job and launches at most two workers. It never supplies the algorithmic answer. A result is selected only when complete and verified; cancellation and limits remain explicit outcomes.

## Responsibilities

| Component | Owns |
| --- | --- |
| [Normalization positions and revision validation](design/analyzer.md) | Validate the entire batch and increasing per-document revision before selection. |
| [Live statistics manifests and immutable readers](design/generations.md) | Resolve visible document revisions/tombstones across segments. |
| [Boolean precedence phrases and negative terms](design/query-language.md) | Parse unary NOT, parentheses, implicit/explicit AND and lower-precedence OR. |
| [BM25 explanations and bounded exact top-k](design/ranking.md) | Score each distinct positive term using pinned N, df, tf and live document length. |
| [Compaction retention limits and failure recovery](design/compaction.md) | Merge selected live revisions and preserve tombstones needed to reject stale writes. |

## Example journey

Fictional notes d1="red red blue" and d2="red blue" demonstrate repeated phrase positions. Deleting d1 at revision 2 removes its hits and statistics; a reader pinned earlier still sees its old generation.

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
