# Fictional worked examples

These examples use fictional Indian settings or exact source fixtures. They are hand-derived inputs/expected semantics, not executed results or fabricated checksums.

| Example | Schema | Meaning |
| --- | --- | --- |
| [loop-programme.json](loop-programme.json) | [source](../schemas/source.schema.json) | let is a declared mutable local in CinderVM, not ForgeLilt’s immutable binding. |
| [loop-oracle.json](loop-oracle.json) | [semantic-oracle](../schemas/semantic-oracle.schema.json) | AST, O0 and optimised VM must agree. |
| [unused-trap.json](unused-trap.json) | [source](../schemas/source.schema.json) | The evaluated division cannot be discarded because x is unused. |
| [trap-oracle.json](trap-oracle.json) | [semantic-oracle](../schemas/semantic-oracle.schema.json) | Original division span is part of runtime comparison. |
| [copy-cycle.json](copy-cycle.json) | [parallel-copy](../schemas/parallel-copy.schema.json) | Save a temporary before overwriting r0; sequential naive copies are wrong. |

The runtime must enforce the [format contracts](../formats/README.md), independently verify results and preserve actual failures. Large generators, engine source and benchmark/checker reports remain implementation deliverables. Indian English does not change the engine’s declared character set, numeric rules or proof obligations.
