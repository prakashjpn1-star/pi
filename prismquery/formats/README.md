# Relational semantics plans and spill files

INTEGER cells use canonical signed decimal strings checked to Int64; TEXT is valid UTF-8 and NULL is JSON null. No implicit conversion exists. Expressions have TRUE/FALSE/UNKNOWN and filters accept TRUE only. Arithmetic/SUM overflow returns INTEGER_OVERFLOW. TEXT ordering compares UTF-8 bytes. Explicit NULL order overrides defaults (ascending LAST, descending FIRST).

Bag multiplicity is preserved. Unordered comparisons count duplicate rows; ordered comparisons respect the declared keys, without requiring arbitrary internal lineage ties to match another database. Global empty aggregates return one row (COUNT zero, others NULL); empty grouped input has no groups. LEFT JOIN forms one NULL-extended unmatched right row.

Plans record bound symbols, rewrite IDs, estimated cardinality/cost and executed operator counters. Spill runs/partitions are versioned typed records with lengths/checksums and run ownership. A skewed hot partition must reach a bounded fallback rather than endless repartition. Workspace budget and whole-process RSS are distinct.

Complete result manifests pin query, dataset revision, logical/physical plan, rows and actual counters. Failed spill/cancelled execution never publishes COMPLETE. SQLite references require explicit adaptations/tests for differing overflow or NULL-sort behaviour.
