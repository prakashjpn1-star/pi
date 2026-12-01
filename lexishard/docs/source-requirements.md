# LexiShard original requirements

## Purpose and end state

Build a positional full text search engine with immutable index segments, phrase queries and explainable BM25 ranking. A user searches fictional documents, inspects matched token positions, updates the corpus and compares results across index generations. Correct retrieval and ranking must survive updates, compaction and interrupted publication.

The earlier IndexTurnstile work focused on rebuild verification and cutover. This project centers on implementing the retrieval algorithms themselves: token positions, posting traversal, Boolean and phrase evaluation, corpus statistics and exact top-k selection.

## Scope and components

Implement an analyzer, document store, segment writer and reader, inverted index, query parser, posting iterators, Boolean/phrase evaluator, ranking engine, compactor and search workbench. Include a deliberately simple corpus-scan reference. Required baseline is a single logical index with at most two import workers and concurrent immutable readers.

Support required terms, AND, OR, NOT, parentheses and exact phrases. AND binds more tightly than OR; NOT is unary. Adjacent unquoted terms imply AND. A pure negative query is rejected with NEED_POSITIVE_TERM. Exclude stemming, fuzzy matching, semantic search, embeddings, ML, distributed sharding and language-specific morphology.

## Corpus and ranking contracts

A document has schema_version, doc_id, revision and body. doc_id is a stable ASCII identifier; revision is a strictly increasing positive integer. Updates replace the complete body. A repeated identical revision/body is idempotent; a repeated revision with different content returns REVISION_CONFLICT. Deletes carry a revision and create a tombstone. Older writes cannot resurrect a deleted document.

Analyzer version 1 applies Unicode NFKC, then casefold, then maximal runs of ASCII a-z and 0-9 as tokens. No stop words are removed. Other characters separate tokens. Positions count emitted tokens from zero. Highlight offsets refer to the normalized body, not the original source; the UI labels that view explicitly. Store analyzer version in every segment and reject mixed analyzer versions in a selected generation.

Postings contain term, doc_id, live revision, term frequency and increasing positions. A generation manifest identifies segments, visible document versions, tombstones, live document count N and total live token count. All query statistics come from the pinned generation. Empty documents count toward N and have length zero; average length is total tokens/N, with an explicit zero-length branch.

Use BM25 with k1=1.2 and b=0.75. For each distinct positive query term, idf=ln(1+(N-df+0.5)/(df+0.5)); its contribution is idf*tf*(k1+1)/(tf+k1*(1-b+b*length/average_length)). Empty corpora return no hits. No term contribution exists when average length is zero. Phrases constrain matching but add no bonus. Negative terms contribute no score. Sort by descending score, then ascending doc_id; return enough precision to reproduce ordering. Proposed CLI contracts are lexishard import, delete, search, explain, compact and verify.

## Small reference example

Document d1 revision 1 has body "red red blue"; d2 revision 1 has body "red blue". The phrase query "red red" matches only d1, at positions 0 and 1. Deleting d1 at revision 2 removes that hit and its contribution to live corpus statistics. Replaying d1 revision 1 cannot bring it back. A reader pinned before the delete still sees its original generation.

## Functional requirements

LS01 Validate a complete import batch before publication. An invalid item rejects the batch without selecting some updates and omitting others.

LS02 Construct sorted postings with positions and checksummed segment files. Readers validate format/version and reject damaged selected segments with INDEX_CORRUPT.

LS03 Resolve updates and tombstones before computing live document frequency, token totals and posting visibility. A superseded body must not affect a current score.

LS04 Evaluate phrase adjacency using positions. Repeated terms such as "red red" require two consecutive occurrences; matching a single position twice is invalid.

LS05 Evaluate Boolean precedence exactly and report a query error span for malformed syntax. NOT complements against all live document IDs in the pinned generation. Require at least one term under an even number of NOT operators; only such positive terms contribute scores.

LS06 Implement bounded top-k selection and compare it against full scoring/sorting. Any pruning optimization must have an admissible upper bound and separate equivalence checks.

LS07 Pin readers to one generation. Imports and compaction publish through an atomic manifest; existing readers finish against their original segments.

LS08 Compaction preserves visible documents, postings, statistics, scores and tombstones needed to prevent stale resurrection. Garbage collection honors reader pins.

LS09 Explain every hit using matching terms, tf, df, document length, generation statistics, score contributions and phrase positions.

LS10 Expose import, compaction and query limits. Cancellation leaves the prior generation selected. Queries exceeding a configured term or candidate budget return an explicit failure.

## Workbench and operator flow

Provide corpus import, generation selection, a query editor, ranked results and normalized-body highlighting. A result panel shows why a document matched and how its score was calculated. The user can update or delete a document, open a new generation and compare it with a pinned previous generation.

## Acceptance and failure checks

LS-A01 Compare Boolean sets and phrase hits for 500 generated queries against the independent corpus scan over at least 200 small generated corpora.

LS-A02 Compare scores to the stated formula within 1e-10 absolute error on small fixtures. The top-k IDs must match full sorting, including exact score ties.

LS-A03 Test empty documents, empty corpus, repeated phrase terms, punctuation, mixed case and normalization-changing characters.

LS-A04 Update and delete documents with out-of-order revisions. Verify both results and corpus statistics; compact and repeat the same assertions.

LS-A05 Pause a reader, import and compact, then resume. Its generation is unchanged, and pinned segments remain available until release.

LS-A06 Terminate segment publication and corrupt selected postings. The prior manifest remains readable after interruption; corruption produces a clear failure rather than missing hits.

## Resource targets and milestones

Generate 20,000 documents totaling about 50 MiB. Target indexing within 120 seconds and a median below 500 ms for each of 50 fixed warm-cache queries, k=20. Report query distribution, corpus statistics, index size and process memory. Cap individual documents at 1 MiB and queries at 64 terms by default.

Milestones are analyzer and corpus oracle; positional segments; Boolean and phrase evaluation; ranking and top-k; revisions and snapshot statistics; compaction and fault recovery; workbench and evidence. The first slice builds one segment and answers a term query. Completion requires all LS checks, including score preservation after compaction.

The [shared original clauses](../../docs/source/requirements-extract.md) apply as well.
