# Data artifacts and lifecycle

The dataset manifest declares schema_version, dataset_id, immutable revision and tables. Each table has a name, typed columns and rows. Types are signed 64-bit INTEGER, UTF-8 TEXT and NULL. JSON import uses decimal strings for integer cells. Reject unknown columns, duplicate aliases, invalid types and out-of-range values before selecting the dataset revision.

Expressions include typed literals, column references, integer addition and subtraction, comparisons, IS NULL, AND, OR and NOT. Arithmetic overflow returns INTEGER_OVERFLOW. NULL comparisons yield UNKNOWN; filters retain only TRUE. COUNT(*) counts rows, COUNT(column) excludes NULL, SUM/MIN/MAX ignore NULL and return NULL over an empty input. A global aggregate over no rows returns one row, including COUNT zero; grouping without rows returns no groups. GROUP BY treats NULL values as one group. A left join creates one NULL-extended right side when no match exists.

TEXT uses binary UTF-8 ordering. Explicit sort defaults to NULLS LAST ascending and NULLS FIRST descending; syntax also allows NULLS FIRST or LAST. Results have bag semantics unless ordered. Ties are resolved internally by deterministic source-row lineage, but this is not part of SQL equality. Compare unordered results as multisets, including duplicate counts. Non-aggregate projected columns must appear in GROUP BY. No implicit numeric/text conversion is allowed.

Proposed CLI contracts are prismquery import, validate, explain, run and inspect-result. A result records query text, dataset revision, logical plan, selected physical plan, operator counters, typed rows and COMPLETE, CANCELLED or FAILED status.

```mermaid
erDiagram
    DATASET_REVISION ||--o{ TABLE : contains
    TABLE ||--o{ COLUMN : types
    QUERY ||--|| LOGICAL_PLAN : binds
    LOGICAL_PLAN ||--o{ REWRITE : records
    PHYSICAL_PLAN ||--o{ OPERATOR_COUNTER : measures
    RUN ||--o{ SPILL_FILE : owns
    RESULT_MANIFEST ||--|| DATASET_REVISION : pins
```

Formats and [JSON Schemas](../schemas/README.md) define proposed structures. Metadata is canonical UTF-8 JSON; wide integers/rationals use decimal strings. Validation checks identity, version, references and semantic bounds before selection.

## Publication and retained state

Construct candidate files in a controlled staging directory, complete and verify manifest hashes/lengths, flush data and directory metadata where supported, then atomically select one complete generation. Readers pin selected immutable artifacts. Failed/cancelled jobs preserve the previous selection and expose their actual status.

Pin-aware cleanup follows selected manifests and active runs. Reports and counterexamples are separate from regenerable templates. A checksum proves byte identity, not semantic correctness or universal hardware durability.
