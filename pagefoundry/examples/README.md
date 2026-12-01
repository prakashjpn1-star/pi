# Fictional worked examples

These examples use fictional Indian settings or exact source fixtures. They are hand-derived inputs/expected semantics, not executed results or fabricated checksums.

| Example | Schema | Meaning |
| --- | --- | --- |
| [pune-workshop-report.json](pune-workshop-report.json) | [document](../schemas/document.schema.json) | Content height is 6,000 units. One note line plus separator is 1,000; paragraph three and its note move together. |
| [footnote-oracle.json](footnote-oracle.json) | [pagination-oracle](../schemas/pagination-oracle.schema.json) | Hand-derived under the proposed fixed-advance glyph metric and one-line fragments. |

The runtime must enforce the [format contracts](../formats/README.md), independently verify results and preserve actual failures. Large generators, engine source and benchmark/checker reports remain implementation deliverables. Indian English does not change the engine’s declared character set, numeric rules or proof obligations.
