# Component hand-offs

These are implementation boundaries for LexiShard. The controller, CLI and browser call the same headless services; none may bypass an engine invariant. Data passed between stages is immutable unless the owner below explicitly maintains reversible or simulated state.

| Component | Input | Output | Invariant |
| --- | --- | --- | --- |
| Analyser | document text or query literal + analyser version | normalised token stream with zero-based positions | NFKC, casefold, then ASCII runs; original-display offsets are not assumed. |
| Generation manager | revisioned upsert/delete batches + pinned generation | segments + tombstones + statistics + next manifest | A stale revision cannot resurrect a deletion; all statistics refer to one generation. |
| Query parser and posting evaluator | query + pinned live-ID universe | Boolean candidate set + phrase positions + positive terms | NOT complements live IDs; at least one term under even NOT parity is required. |
| BM25 ranker | candidate IDs + positive distinct terms + same-generation statistics | top-k scores + per-term explanation | Natural-log formula; ties by doc_id; full-sort oracle within 1e-10 score tolerance. |
| Compactor and retention manager | selected segments + tombstones + active reader pins | equivalent compacted generation + safe collection plan | Visibility, scores and statistics stay equivalent before and after compaction. |

The [component designs](design/README.md) describe the algorithms and diagrams. The [schema catalogue](../schemas/README.md) defines transport structure; [format contracts](../formats/README.md) define cross-field and semantic checks that JSON Schema cannot prove. Every implementation change must keep [traceability](traceability.md) current.
