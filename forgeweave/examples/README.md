# Fictional worked examples

These examples use fictional Indian settings or exact source fixtures. They are hand-derived inputs/expected semantics, not executed results or fabricated checksums.

| Example | Schema | Meaning |
| --- | --- | --- |
| [pune-workshop-build.json](pune-workshop-build.json) | [build](../schemas/build.schema.json) | Source files contain exactly A and B, without newline. Dependency output bindings are not source-file overwrite permissions. |
| [clean-oracle.json](clean-oracle.json) | [expected-build](../schemas/expected-build.schema.json) | Hand-derived clean result. |
| [unchanged-oracle.json](unchanged-oracle.json) | [expected-build](../schemas/expected-build.schema.json) | Requires previously verified cache entries. |
| [changed-input-oracle.json](changed-input-oracle.json) | [expected-build](../schemas/expected-build.schema.json) | b.txt changed to C, even if length/mtime did not. |

The runtime must enforce the [format contracts](../formats/README.md), independently verify results and preserve actual failures. Large generators, engine source and benchmark/checker reports remain implementation deliverables. Indian English does not change the engine’s declared character set, numeric rules or proof obligations.
