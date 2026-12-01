# Product and software requirements

Search fictional library notes and inspect why each result matched. LexiShard owns token positions, Boolean/phrase evaluation, generation statistics and BM25 ranking through updates, deletion and compaction.

## Outcome and scope

Build a positional full text search engine with immutable index segments, phrase queries and explainable BM25 ranking. A user searches fictional documents, inspects matched token positions, updates the corpus and compares results across index generations. Correct retrieval and ranking must survive updates, compaction and interrupted publication.

The retrieval core implements token positions, posting traversal, Boolean and phrase evaluation, corpus statistics and exact top-k selection.

Implement an analyzer, document store, segment writer and reader, inverted index, query parser, posting iterators, Boolean/phrase evaluator, ranking engine, compactor and search workbench. Include a deliberately simple corpus-scan reference. Required baseline is a single logical index with at most two import workers and concurrent immutable readers.

Support required terms, AND, OR, NOT, parentheses and exact phrases. AND binds more tightly than OR; NOT is unary. Adjacent unquoted terms imply AND. A pure negative query is rejected with NEED_POSITIVE_TERM. Exclude stemming, fuzzy matching, semantic search, embeddings, ML, distributed sharding and language-specific morphology.

## Functional requirements

| ID | Required behaviour |
| --- | --- |
| LS01 | Validate a complete import batch before publication. An invalid item rejects the batch without selecting some updates and omitting others. |
| LS02 | Construct sorted postings with positions and checksummed segment files. Readers validate format/version and reject damaged selected segments with INDEX_CORRUPT. |
| LS03 | Resolve updates and tombstones before computing live document frequency, token totals and posting visibility. A superseded body must not affect a current score. |
| LS04 | Evaluate phrase adjacency using positions. Repeated terms such as "red red" require two consecutive occurrences; matching a single position twice is invalid. |
| LS05 | Evaluate Boolean precedence exactly and report a query error span for malformed syntax. NOT complements against all live document IDs in the pinned generation. Require at least one term under an even number of NOT operators; only such positive terms contribute scores. |
| LS06 | Implement bounded top-k selection and compare it against full scoring/sorting. Any pruning optimization must have an admissible upper bound and separate equivalence checks. |
| LS07 | Pin readers to one generation. Imports and compaction publish through an atomic manifest; existing readers finish against their original segments. |
| LS08 | Compaction preserves visible documents, postings, statistics, scores and tombstones needed to prevent stale resurrection. Garbage collection honors reader pins. |
| LS09 | Explain every hit using matching terms, tf, df, document length, generation statistics, score contributions and phrase positions. |
| LS10 | Expose import, compaction and query limits. Cancellation leaves the prior generation selected. Queries exceeding a configured term or candidate budget return an explicit failure. |

## Quality and workload

Generate 20,000 documents totaling about 50 MiB. Target indexing within 120 seconds and a median below 500 ms for each of 50 fixed warm-cache queries, k=20. Report query distribution, corpus statistics, index size and process memory. Cap individual documents at 1 MiB and queries at 64 terms by default.

Milestones are analyzer and corpus oracle; positional segments; Boolean and phrase evaluation; ranking and top-k; revisions and snapshot statistics; compaction and fault recovery; workbench and evidence. The first slice builds one segment and answers a term query. Completion requires all LS checks, including score preservation after compaction.

The [shared contracts](../../shared/engineering-contracts.md) add offline operation, bounded resources, artifact versioning and honest evidence. Numbers above are proposed pass bars, not measured results.
