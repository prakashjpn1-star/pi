# Requirement traceability

| Requirement | Behaviour | Design | Checks |
| --- | --- | --- | --- |
| LS01 | Validate a complete import batch before publication. An invalid item rejects the batch without selecting some updates and omitting others. | [Normalization positions and revision validation](design/analyzer.md) | LS-A03, LS-A04 |
| LS02 | Construct sorted postings with positions and checksummed segment files. Readers validate format/version and reject damaged selected segments with INDEX_CORRUPT. | [Normalization positions and revision validation](design/analyzer.md) | LS-A06 |
| LS03 | Resolve updates and tombstones before computing live document frequency, token totals and posting visibility. A superseded body must not affect a current score. | [Live statistics manifests and immutable readers](design/generations.md) | LS-A02, LS-A04 |
| LS04 | Evaluate phrase adjacency using positions. Repeated terms such as "red red" require two consecutive occurrences; matching a single position twice is invalid. | [Boolean precedence phrases and negative terms](design/query-language.md) | LS-A01, LS-A03 |
| LS05 | Evaluate Boolean precedence exactly and report a query error span for malformed syntax. NOT complements against all live document IDs in the pinned generation. Require at least one term under an even number of NOT operators; only such positive terms contribute scores. | [Boolean precedence phrases and negative terms](design/query-language.md) | LS-A01, LS-A03 |
| LS06 | Implement bounded top-k selection and compare it against full scoring/sorting. Any pruning optimization must have an admissible upper bound and separate equivalence checks. | [BM25 explanations and bounded exact top-k](design/ranking.md) | LS-A02 |
| LS07 | Pin readers to one generation. Imports and compaction publish through an atomic manifest; existing readers finish against their original segments. | [Live statistics manifests and immutable readers](design/generations.md) | LS-A05 |
| LS08 | Compaction preserves visible documents, postings, statistics, scores and tombstones needed to prevent stale resurrection. Garbage collection honors reader pins. | [Compaction retention limits and failure recovery](design/compaction.md) | LS-A04, LS-A05 |
| LS09 | Explain every hit using matching terms, tf, df, document length, generation statistics, score contributions and phrase positions. | [BM25 explanations and bounded exact top-k](design/ranking.md) | LS-A01, LS-A02 |
| LS10 | Expose import, compaction and query limits. Cancellation leaves the prior generation selected. Queries exceeding a configured term or candidate budget return an explicit failure. | [Compaction retention limits and failure recovery](design/compaction.md) | LS-A05, LS-A06 |

All acceptance items are retained in the [execution report](acceptance-report.md). Shared offline/version/artifact/limit/evidence clauses are mandatory in addition to these project IDs; their source is [archived](../../docs/source/requirements-extract.md). Coverage is a plan, not a pass.
