# Schema catalog

Draft-2020-12 JSON Schemas define proposed version 1 shapes. Runtime semantic checks remain mandatory; JSON shape alone cannot prove a DAG, NULL semantics, live score, solver proof, exact geometry, page coverage, packet causality or valid SSA.

| Schema | Purpose |
| --- | --- |
| [artifact-manifest.schema.json](artifact-manifest.schema.json) | Complete immutable artifact manifest |
| [run-report.schema.json](run-report.schema.json) | Run provenance and honest execution outcome |
| [source.schema.json](source.schema.json) | Frozen CinderVM source input |
| [compile.schema.json](compile.schema.json) | Compile with exact source identity |
| [semantic-oracle.schema.json](semantic-oracle.schema.json) | Hand-derived observable result |
| [parallel-copy.schema.json](parallel-copy.schema.json) | SSA-destruction parallel-copy fixture |

Validate duplicate keys, exact integer/rational ranges, decoded/canonical bytes, referenced IDs and configured limits in the importer. Proposed array/string maxima are initial design defaults, not measured capacity. Unknown versions fail before selection. The [formats](../formats/README.md) define semantic and artifact rules.

Reports separate framework run status from domain status, for example COMPLETE plus UNSAT only after a valid completed proof, or LIMIT with a feasible incumbent. No template implies a runtime pass. Authority/control keys belong in protected headers/session context where relevant, never arbitrary file paths or URLs.
