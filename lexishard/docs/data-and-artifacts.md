# Data artifacts and lifecycle

A document has schema_version, doc_id, revision and body. doc_id is a stable ASCII identifier; revision is a strictly increasing positive integer. Updates replace the complete body. A repeated identical revision/body is idempotent; a repeated revision with different content returns REVISION_CONFLICT. Deletes carry a revision and create a tombstone. Older writes cannot resurrect a deleted document.

Analyzer version 1 applies Unicode NFKC, then casefold, then maximal runs of ASCII a-z and 0-9 as tokens. No stop words are removed. Other characters separate tokens. Positions count emitted tokens from zero. Highlight offsets refer to the normalized body, not the original source; the UI labels that view explicitly. Store analyzer version in every segment and reject mixed analyzer versions in a selected generation.

Postings contain term, doc_id, live revision, term frequency and increasing positions. A generation manifest identifies segments, visible document versions, tombstones, live document count N and total live token count. All query statistics come from the pinned generation. Empty documents count toward N and have length zero; average length is total tokens/N, with an explicit zero-length branch.

Use BM25 with k1=1.2 and b=0.75. For each distinct positive query term, idf=ln(1+(N-df+0.5)/(df+0.5)); its contribution is idf*tf*(k1+1)/(tf+k1*(1-b+b*length/average_length)). Empty corpora return no hits. No term contribution exists when average length is zero. Phrases constrain matching but add no bonus. Negative terms contribute no score. Sort by descending score, then ascending doc_id; return enough precision to reproduce ordering. Proposed CLI contracts are lexishard import, delete, search, explain, compact and verify.

```mermaid
erDiagram
    DOCUMENT_REVISION ||--o{ POSTING : tokenises
    SEGMENT ||--o{ POSTING : stores
    GENERATION ||--o{ SEGMENT : selects
    GENERATION ||--o{ TOMBSTONE : hides
    QUERY_PIN ||--|| GENERATION : fixes
    SEARCH_HIT ||--o{ SCORE_TERM : explains
```

Formats and [JSON Schemas](../schemas/README.md) define proposed structures. Metadata is canonical UTF-8 JSON; wide integers/rationals use decimal strings. Validation checks identity, version, references and semantic bounds before selection.

## Publication and retained state

Construct candidate files in a controlled staging directory, complete and verify manifest hashes/lengths, flush data and directory metadata where supported, then atomically select one complete generation. Readers pin selected immutable artifacts. Failed/cancelled jobs preserve the previous selection and expose their actual status.

Pin-aware cleanup follows selected manifests and active runs. Reports and counterexamples are separate from regenerable templates. A checksum proves byte identity, not semantic correctness or universal hardware durability.
