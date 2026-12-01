# Fictional worked examples

These examples use fictional Indian settings or exact source fixtures. They are hand-derived inputs/expected semantics, not executed results or fabricated checksums.

| Example | Schema | Meaning |
| --- | --- | --- |
| [fictional-campus-link.json](fictional-campus-link.json) | [scenario](../schemas/scenario.schema.json) | Labels are fictional. This scenario creates no sockets or actual Pune-to-Mysuru traffic. |
| [packet-train-oracle.json](packet-train-oracle.json) | [timing-oracle](../schemas/timing-oracle.schema.json) | Idle forward link, 1 Mbit/s, 1 ms propagation; reverse ACKs use the separate reverse link. |

The runtime must enforce the [format contracts](../formats/README.md), independently verify results and preserve actual failures. Large generators, engine source and benchmark/checker reports remain implementation deliverables. Indian English does not change the engine’s declared character set, numeric rules or proof obligations.
