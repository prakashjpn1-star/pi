# Fictional worked examples

These examples use fictional Indian settings or exact source fixtures. They are hand-derived inputs/expected semantics, not executed results or fabricated checksums.

| Example | Schema | Meaning |
| --- | --- | --- |
| [library-notes.json](library-notes.json) | [document-batch](../schemas/document-batch.schema.json) | Fictional notes retain the exact source phrase fixture. |
| [phrase-query.json](phrase-query.json) | [search](../schemas/search.schema.json) | Use a real selected generation ID at runtime; repeated terms need distinct adjacent positions. |
| [phrase-oracle.json](phrase-oracle.json) | [expected-hits](../schemas/expected-hits.schema.json) | Hand-calculated positions in the normalised body. |
| [delete-d1.json](delete-d1.json) | [document-batch](../schemas/document-batch.schema.json) | An older revision cannot resurrect the document. |

The runtime must enforce the [format contracts](../formats/README.md), independently verify results and preserve actual failures. Large generators, engine source and benchmark/checker reports remain implementation deliverables. Indian English does not change the engine’s declared character set, numeric rules or proof obligations.
