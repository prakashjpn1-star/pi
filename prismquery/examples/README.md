# Fictional worked examples

These examples use fictional Indian settings or exact source fixtures. They are hand-derived inputs/expected semantics, not executed results or fabricated checksums.

| Example | Schema | Meaning |
| --- | --- | --- |
| [stock-dataset.json](stock-dataset.json) | [dataset](../schemas/dataset.schema.json) | INTEGER cells are decimal strings; column types govern parsing, not string appearance. |
| [left-join-query.json](left-join-query.json) | [query](../schemas/query.schema.json) | A compatible test oracle is external SQLite; production uses engine operators. |
| [left-join-oracle.json](left-join-oracle.json) | [expected-rows](../schemas/expected-rows.schema.json) | Duplicate join matches and one NULL-extended row must survive. |
| [post-filter-oracle.json](post-filter-oracle.json) | [expected-rows](../schemas/expected-rows.schema.json) | Add WHERE b.value > 7 before ORDER BY. Dropping this post-join effect is unsound. |

The runtime must enforce the [format contracts](../formats/README.md), independently verify results and preserve actual failures. Large generators, engine source and benchmark/checker reports remain implementation deliverables. Indian English does not change the engine’s declared character set, numeric rules or proof obligations.
