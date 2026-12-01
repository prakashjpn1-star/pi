# Analyzer postings ranking and generation files

Analyzer v1 applies Unicode NFKC then casefold then maximal ASCII [a-z0-9] runs. Token positions count emitted tokens; stored highlight offsets refer to normalised body. Empty documents are live with length zero. Reject mixed analyzer versions in one selection.

Segments contain sorted term/document/live-revision postings, tf and strictly increasing positions, with version/count/length/checksum headers. Manifests select visible revisions/tombstones and live N, total tokens and df. Compaction preserves those statistics and stale-write rejection.

Grammar precedence is NOT, AND (including implicit adjacency), OR. Complement is against all live IDs; at least one term under even NOT parity is required. Distinct such positive terms score; phrases constrain matching with no bonus. BM25 uses k1=1.2,b=0.75 and the source natural-log formula. Handle zero N/average length explicitly. Order is score descending then doc_id ascending.

Bounded top-k is exact; pruning needs a separately proved admissible bound. Readers pin one complete generation through ranking and explanation. Corrupted selected segments produce INDEX_CORRUPT rather than missing hits.
